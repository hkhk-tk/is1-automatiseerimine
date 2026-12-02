---
tags:
  - OpenTofu
  - Terragrunt
  - Kubernetes
  - AWS
  - CI/CD
---

# Loeng: automaatika, mis töötab ilma inimeseta

4\. kohtumisel lõi OpenTofu masinad Proxmoxis ja 5. kohtumisel hoidis Kubernetes rakenduse töös. Mõlemal korral istus keegi terminali taga ja vaatas tulemust. Töökohal käivitub automaatika ka siis, kui keegi ei vaata: konveier öösel, masin, mis kaob nädalavahetusel, töökaaslane, kes teeb samal ajal sama muudatust.

Loengu küsimus on üks: **mida peab automaatikale ette ütlema, et see töötaks ilma inimeseta ohutult?** Iga osa vastab sellele ühe nurga alt. Osa algab üldise mõistega, näitab, millised tööriistad seda ettevõtetes teevad, ja lõpeb kompromissiga, mis viib järgmise osani. Praktikumi labor on näide ühest valikust, mitte loengu teema: selle sammud on praktikumi lehel.

??? abstract "Õpiväljundid"

    Pärast loengut ja praktikumi oskad:

    - selgitada, miks taristu seis peab olema ühes kohas ja lukuga ning mille poolest erinevad peamised taristukoodi tööriistad;
    - selgitada, kuidas automaatika saab pilves õigused ilma püsiva võtmeta ja kus see põhimõte veel kehtib;
    - eristada CI-d ja CD-d, push- ja pull-mudelit ning nimetada GitHub Actionsi töövoo osad;
    - selgitada, miks kaks koopiat ei taga rikkekindlust ja mis seda tagab;
    - selgitada, miks koristus on automaatika osa.

## 1. Taristu seis ühes kohas

**Mõiste.** Käsuline automaatika ütleb süsteemile, mida teha: loo masin, ava port. Deklaratiivne automaatika ütleb, mis peab olema, ja süsteem arvutab sammud ise. Selleks peab süsteem teadma, mis on praegu olemas. See teadmine on **state**: kirjutatud ülevaade ressurssidest, mille tööriist lõi.

Kui tegelik taristu erineb state'ist, on tegemist **triiviga** (drift). Triivi tekitab näiteks käsitsi tehtud muudatus konsoolis. Deklaratiivne tööriist leiab triivi ja viib süsteemi tagasi soovitud olekusse, aga ainult siis, kui state on õige ja kättesaadav.

**Probleem.** 4. kohtumisel oli state ühe inimese kaustas ja sellest piisas. Kui sama koodiga töötab kaks inimest, on kummalgi oma state ja kumbki peab seda õigeks. Siis võib `apply` luua ressursid kaks korda või kustutada teise inimese tehtu. Kui arvuti kaob, kaob ka teadmine, mis pilves olemas on.

**Lahendus.** Ettevõttes on state ühes kohas, näiteks S3, Google Cloud Storage'i või Azure Blob Storage'i bucketis, mis on krüpteeritud ja versioonidega, nii et vigase state'i saab taastada. **Lukk** tähendab, et `apply` ajal ei saa keegi teine state'i muuta. S3 puhul on lukk alates OpenTofu versioonist 1.10 S3-s endas ja eraldi andmebaasi pole vaja ([OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/)).

<figure markdown="span">
  ![Jadajoonis viie veeruga: apply, teine apply, lukufail .tflock, terraform.tfstate ja AWS. Apply loob lukufaili, loeb state'i, muudab ressursse, kirjutab state'i uue versiooni ja kustutab lukufaili. Teine apply saab samal ajal vea Error acquiring the state lock](assets/k06_l_state.png)
  <figcaption>Joonis 6.1. Apply sammud, kui state ja lukk on S3-s (Talvik, 2026).</figcaption>
</figure>

**Tööriistad.** Taristukoodi tööriistu on mitu ja need lahendavad state'i erinevalt. Peamised neist:

??? note "Tabel 6.1. Taristukoodi tööriistad ja state'i asukoht."

    | Tööriist | Kuidas kirjeldatakse | Kus on state |
    |---|---|---|
    | OpenTofu ja Terraform | HCL, deklaratiivne keel | fail kaugsalves (S3, GCS, Azure Blob) |
    | Pulumi | üldotstarbeline keel (TypeScript, Python, Go) | Pulumi teenus või kaugsalv |
    | Crossplane | Kubernetese ressursid | Kubernetese klaster ise, pidev sünkroonimine |
    | CloudFormation, Bicep | ühe pilve oma formaat | pilveteenus ise |

OpenTofu tekkis siis, kui HashiCorp muutis Terraformi litsentsi ja kogukond tegi viimasest avatud versioonist hargi. Keel ja töökäik on ühtsed, nii et kood on valdavalt ühilduv. Ülejäänud tööriistad teevad tööd teisiti: CloudFormation ja Bicep töötavad ainult ühes pilves, Pulumi lubab programmeerimiskeelt, Crossplane hoiab taristut Kubernetese ressurssidena. Taristu loomine on eraldi töö rakenduse ehitusest ja tarnest, millest räägib osa 3.

**Terragrunt** on kest OpenTofu ümber ([Terragrunti dokumentatsioon](https://terragrunt.gruntwork.io/docs/)). Enne seda kopeeriti sama backend-plokk igasse kausta ja iga koopia oli võimalus eksida. Praegu on seade ühes failis `root.hcl` ja moodulid, mis ei tea, kus neid kasutatakse, on eraldi `live` kaustast, mis ütleb, millise keskkonnaga on tegemist. Nii saab mitu keskkonda, näiteks arendus ja tootmine, kasutada sama koodi erinevate väärtustega.

```hcl title="k06-aws/root.hcl"
remote_state {
  backend = "s3"
  config = {
    bucket       = "k06-state-${get_aws_account_id()}"
    key          = "${path_relative_to_include()}/terraform.tfstate"
    region       = "eu-north-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

`key` arvutatakse kausta nimest, nii et iga keskkond saab oma state'i. Keskkonna fail ütleb ainult, millist moodulit ja milliseid väärtusi kasutada:

```hcl title="k06-aws/live/klaster/terragrunt.hcl"
include "root" { path = find_in_parent_folders("root.hcl") }
terraform { source = "../../moodulid/klaster" }
inputs = { omanik = "<sinu-nimi>", image_tag = "k6" }
```

<figure markdown="span">
  ![root.hcl annab state'i seaded kaustadele live/alus, live/klaster ja live/klaster-prod. Need kasutavad mooduleid moodulid/alus ja moodulid/klaster. run --all apply teeb kõigepealt aluse, siis klastri](assets/k06_l_terragrunt.png)
  <figcaption>Joonis 6.2. Ühine fail, keskkonnad ja moodulid (Talvik, 2026).</figcaption>
</figure>

**Näide praktikumist.** Osa 4 masin ja selle state viiakse üle S3 backendile. Ülekandmisel on üks ohtlik hetk: uus state on tühi. 1.12.2026 tehtud katses näitas `plan` sel hetkel `Plan: 6 to add`: üks masin, turvagrupp, kolm reeglit ja võti, sest tühja state'i järgi ei ole midagi olemas. `apply` oleks loonud kõik teist korda ja vanad ressursid oleksid jäänud ilma omanikuta maksma. Pärast vana state'i üleslaadimist ütles `plan` `No changes`.

??? question "Leia viga: näide internetist"

    [Üks EKS-i õpetus](https://mahira-technology.medium.com/orchestrating-the-cloud-a-comprehensive-guide-to-creating-an-aws-eks-cluster-with-terraform-b54b44c6b4f3) hoiab state'i nii:

    ```hcl
    backend "s3" {
      bucket         = "Your S3 Bucket Name"
      key            = "eks_cluster/terraform.tfstate"
      region         = "us-east-1"
      dynamodb_table = "Your DYNAMO-DB Table Name"
    }
    ```

    Sama õpetuse klastris on rida `role_arn = aws_iam_role.iam-role-eks-cluster.arn`, aga roll on koodis defineeritud nimega `eks-cluster-role`. Mida märkad state'i seadetes ja mida viites?

    ??? success "Vastus"

        State'i seadetes on lukk eraldi DynamoDB tabelis, mille peab enne ise looma. Uuemates versioonides saab luku panna S3 sisse (`use_lockfile = true`) ja lisatabelit pole vaja. Bucketi nimi on koodi kirjutatud, Terragrunti `root.hcl` arvutab selle konto numbrist. Viites on teine viga: ressurss `iam-role-eks-cluster` koodis puudub, `tofu validate` annab vea ja kood ei ole kunagi töötanud.

**Kompromiss.** State on nüüd kriitiline. Kes sellele ja kontole ligi pääseb, saab muuta kõike. Kes siis üldse ligi pääseb?

**Küsimus saalile.** Kus on teie töökohal state ja kes saab selle lukustada?

**Praktikumis.** Osa 5, nõuded 1 ja 2.


## 2. Ligipääs ilma võtmeta

**Mõiste.** Automaatika, mis muudab taristut, on kasutaja nagu iga teinegi ja vajab identiteeti. Põhiküsimus on, kuidas see identiteet tõestab end ilma, et keegi peaks saladust hoidma. **Püsiv võti** on kaks pikka sõna, mis kehtivad, kuni keegi need kustutab. **Ajutised volitused** kehtivad mõne tunni ja aeguvad ise. **Vähimate õiguste põhimõte** ütleb, et igal kasutajal ja programmil on ainult need õigused, mida ta tööks vajab ([IAM-i soovitused](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)).

**Probleem.** Kui püsiv võti satub Giti, leiavad automaatsed skannerid selle kiiresti ja kasutavad kontot. Võti kehtib, kuni keegi selle ära vahetab, ja sellel on tavaliselt kõik õigused.

**Lahendus.** Põhimõte on **identiteedi föderatsioon**: töö tõendab end volitatud allikast tulevaks ja saab selle eest ajutised volitused. GitHub Actions teeb seda **OIDC**-ga: konveier tõendab AWS-ile, et töö tuleb just sellest repositooriumist ja harust, ja saab rolli ajutised volitused ([GitHubi OIDC AWS-iga](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)). Sama põhimõte kehtib Azure'is ja Google Cloudis ning GitLab CI-s. Inimesele on sama asi `aws login`, mis loob brauseri kaudu ajutise sessiooni ([AWS CLI sisselogimise juhend](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)).

<figure markdown="span">
  ![Vasakul GitHub: push käivitab runneris töö, mis saab tõendi oma repositooriumi ja haru kohta. Paremal AWS-i konto: STS kontrollib OIDC provideri kaudu tõendi allkirja ja rolli k06-ci tingimust ning annab tunniks ajutised volitused. Nendega loeb tofu plan ressursse](assets/k06_l_oidc.png)
  <figcaption>Joonis 6.3. Kuidas konveier saab AWS-is ajutised volitused ilma võtmeta (Talvik, 2026).</figcaption>
</figure>

**Tööriistad.** Püsivaid saladusi ei saa alati vältida, näiteks andmebaasi parool või kolmanda osapoole API võti. Neid hoitakse saladuste haldurites, nagu HashiCorp Vault või pilve oma teenus, mitte koodis. Halduseks asendab Session Manager SSH-võtmed: terminal avatakse rolli õigustega, avatud porti ei ole ja iga sessioon jääb logisse ([Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)).

Roll peab olema nii kitsas kui võimalik. Praktikumi roll ainult loeb (`ReadOnlyAccess`), sest konveier teeb `plan`-i, mitte `apply`-d. Seetõttu lubab tingimus rolli kasutada repositooriumi igalt harult ja pull request'ilt:

```hcl title="k06-aws/moodulid/alus/main.tf"
Condition = {
  StringLike = { "token.actions.githubusercontent.com:sub" = "repo:${var.github_repo}:*" }
}
```

Roll, mis teeb `apply`-d, kitsendatakse haruni `main`: `repo:<org>/<repo>:ref:refs/heads/main`.

**Näide praktikumist.** Sisselogimine käib `aws login`-iga, klastrit hallatakse SSM-tunneli kaudu ja Headlampis on ainult vaatamisõigus. Rakenduse paroole ei ole koodis ega state'is: serveri käivitusskript loob need klastris käsuga `openssl rand`. **Katse.** 1.12.2026 olid pärast `aws login`-it kaustas `~/.aws/` failid `config` ja `login`, faili `credentials` ei olnud.

??? question "Leia viga"

    Arendaja tahab, et GitHub Actions saaks masinaid luua. Ta kirjutab oma võtme töövoofaili:

    ```yaml
    env:
      AWS_ACCESS_KEY_ID: AKIA...
      AWS_SECRET_ACCESS_KEY: wJalr...
    ```

    ??? success "Vastus"

        Võti on Gitis ja seda näeb igaüks, kellel on repositooriumile ligipääs. Võti kehtib, kuni see kustutatakse, ja sellel on arendaja kõik õigused. Õige on roll ainult vajalike õigustega, mida tohib kasutada ainult see repositoorium OIDC kaudu.

**Kompromiss.** Automaatika muudab nüüd taristut ilma inimeseta. Kes kontrollib, et muudatus on õige?

**Küsimus saalile.** Mitu püsivat võtit on teie organisatsioonis kasutusel ja kes need viimati uuendas?

**Praktikumis.** Osad 2 ja 7, nõuded 5 ja 6.


## 3. Iga muudatus kontrollitakse

**Mõiste.** **CI** (continuous integration, pidev integreerimine) tähendab, et iga push käivitab kohe kontrolli: vorming, süntaks, testid, image'i ehitus. **CD** (continuous delivery, pidev tarne) tähendab, et kontrollitud muudatus viiakse ise testkeskkonda ja inimese kinnitusel tootmisse.

**Probleem.** Vigane muudatus jõuab pilve, sest keegi ei vaadanud seda üle. Enne CI-d kontrollis koodi inimene, kui meelde tuli, või Jenkins ettevõtte oma serveris.

**Lahendus.** Muudatust kontrollib masin enne, kui see pilve jõuab. Töövoog on koodihoidla osa ja kõik näevad tulemust.

<figure markdown="span">
  ![Push, test, ehitus ja skänn on CI ehk K6 GitHub Actions. Staging ja tootmine nupuvajutusega on CD ehk K7 GitLab CI. Viga peatub esimeses punases sammus](assets/k06_l_cicd.png)
  <figcaption>Joonis 6.4. CI kontrollib, CD viib serverisse (Talvik, 2026).</figcaption>
</figure>

**Tööriistad.** GitHub Actions ja GitLab CI/CD sobivad loomulikult oma platvormiga, Jenkins annab rohkem kontrolli oma serveri üle. GitHub Actions avati kõigile 2019. aastal. Kursusel kasutatakse seda juba: kui teha tag `k05`, käivitab GitHub Actions testid ja Classroom 50 arvutab nende põhjal tulemuse.

**Push ja pull.** Tarne võib käia kahel viisil. **Push-mudelis** konveier saadab muudatuse klastrisse või pilve, ja seetõttu hoiab konveier volitusi selle jaoks (OIDC vähendab seda riski). **Pull-mudelis** ehk GitOpsis jälgib klastris töötav agent Giti ja toob muudatused ise, nii et konveieril klastri volitusi ei ole. Kubernetese puhul kasutab Argo CD-d ligi 60% CNCF uuringu vastajate hallatavatest klastritest ([CNCF 2025. aasta uuring](https://www.cncf.io/announcements/2025/07/24/cncf-end-user-survey-finds-argo-cd-as-majority-adopted-gitops-solution-for-kubernetes/)); teine levinud valik on Flux.

??? note "Tabel 6.2. Kaks tarnemudelit."

    | | Push | Pull (GitOps) |
    |---|---|---|
    | Kes muudatuse teeb | konveier | klastris töötav agent |
    | Kus on klastri volitused | konveieri juures | klastris |
    | Tüüpilised tööriistad | GitHub Actions, GitLab CI, Jenkins koos OpenTofuga | Argo CD, Flux |

**GitHub Actionsi töövoo osad** ([GitHub Actionsi mõisted](https://docs.github.com/en/actions/get-started/understand-github-actions)): töövoog on fail kaustas `.github/workflows/`. **Sündmus** (`on: push`) käivitab töövoo. **Töö** (`jobs`) käivitub GitHubi masinas ehk **runneris**. **Sammud** (`steps`) on käsud järjest. Kui töid on mitu, paneb `needs` töö ootama eelmist. Allolevas näites on üks töö.

```yaml title=".github/workflows/k06-ci.yml"
on:
  push:
    paths: ["k06-aws/**"]
jobs:
  kontroll:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: opentofu/setup-opentofu@v1
      - run: tofu fmt -check -recursive k06-aws/moodulid
      - run: |
          for m in k06-aws/moodulid/*/; do
            tofu -chdir=$m init -backend=false -input=false
            tofu -chdir=$m validate
          done
```

`fmt` ja `validate` ei vaja AWS-i: need kontrollivad koodi, aga ei küsi pilvest midagi. `plan` vajab lugemisõigust, ja selle annaks OIDC roll.

**Näide praktikumis.** Töövoog kontrollib mooduleid ja meelega vigane vorming läheb punaseks.

??? question "Leia viga: terve konveier internetist"

    [Üks õpetus](https://dev.to/destinyobs/automating-cloud-deployments-aws-terraform-docker-and-cicd-3i1n) ehitab push'i peale image'id, viib need Docker Hubi ja logib SSH-ga masinasse, kus käivitab uued konteinerid. Õpetuses on tulemüüris pordid 22, 8000, 5173 ja 5432 avatud kogu internetile, kõik image'id on sildiga `latest`, andmebaasi parool on `docker run` käsureal ja töövoo lõpus on `|| true`. Mis neist on ohtlik?

    ??? success "Vastus"

        Andmebaas on internetist kättesaadav ja SSH on kõigile lahti. `latest` võib iga kord tuua teise versiooni ja keegi ei tea, mis töötab. Parool käsureal jääb protsesside loendisse. `|| true` peidab vead: konveier on roheline ka siis, kui midagi kukkus. Konveier peab vea korral peatuma.

**Kompromiss.** Kontroll näeb koodi, mitte töötavat süsteemi. Mis saab, kui masin kaob pärast `apply`-d?

**Küsimus saalile.** Mis juhtub teie töös, kui push'i ei kontrolli keegi?

**Praktikumis.** Osa 9, nõue 7.


## 4. Masin kaob

**Mõiste.** **Tõrkevaldkond** on osa süsteemist, mis läheb korraga rikki: masin, andmekeskuse tsoon, regioon. **Rikkekindlus** tähendab, et üks tõrkevaldkond võib kaduda ja teenus jääb tööle. Koopiate arv ei taga seda: kaks koopiat samas tõrkevaldkonnas kaovad koos.

**Probleem.** Masin kaob ilma hoiatuseta: riistvara rike, hooldus või kustutamine. Kubernetes nimetab klastri masinat *sõlmeks* (node) ja rakenduse koopiat *pod'iks*. Edaspidi on tekstis masin ja koopia. Kubernetes hoiab soovitud arvu koopiaid töös, aga ei tea iseenesest, et koopiad peaksid olema eri masinates. Kui masin kaob, on teenus maas, kuni Kubernetes koopiad mujale tõstab, ja vaikimisi ootab ta umbes 5 minutit.

<figure markdown="span">
  ![Vasakul kolm masinat, mõlemad app01 masinas 1, masin 1 kaob ja tootmine on maas. Paremal topologySpreadConstraints: app01 masinates 1 ja 2, masin 1 kaob](assets/k06_l_rike.png)
  <figcaption>Joonis 6.5. Kaks koopiat aitavad ainult eri masinates (Talvik, 2026).</figcaption>
</figure>

**Lahendus.** Rikkekindlus koosneb kolmest osast:

- **Koopiad eri tõrkevaldkondades.** Kubernetese `topologySpreadConstraints` jagab koopiad masinate vahel. Sama põhimõte kehtib tsoonide puhul, mida pilveteenused pakuvad.
- **Kiire ümberpaigutamine.** `tolerationSeconds: 30` tõstab koopiad rikkis masinast 30 sekundiga mujale.
- **Valmiduse kontroll** (readiness). Koopia saab liiklust alles siis, kui `/health` vastab. Koormusjaotur küsib sama aadressi ja ei saada päringuid masinale, mis ei vasta.

**Tööriistad.** Sama probleemi lahendavad ka teised tööriistad: AWS-i automaatskaleerimise grupp (Auto Scaling Group) asendab masina, mis ei läbi tervisekontrolli, ja koormusjaotur kontrollib sihtmärkide tervist. Kubernetes teeb sama koopiate tasemel.

```yaml title="k06-aws/moodulid/klaster/labseis.yaml.tftpl"
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    labelSelector: {matchLabels: {app: app01}}
```

**Hoiatav lugu: elusoleku kontroll.** Elusoleku kontroll (liveness) peab kontrollima ainult seda, kas protsess elab. Katses oli liveness esialgu seotud aadressiga `/health`, mis kontrollib ka RabbitMQ-d. Kui RabbitMQ kadus, taaskäivitas Kubernetes rakendust uuesti ja uuesti, kuigi rakendus ise töötas. Üks puuduv sõltuvus viis maha kogu rakenduse. Ilma inimeseta ei märka seda keegi, kuni kasutaja kaebab.

**Näide praktikumist.** Katses pani Kubernetes tootmise mõlemad `app01` koopiad samasse masinasse. Parandatud koodiga kustutati masin, kus oli üks `app01` koopia. Tootmist kontrolliti iga 10 sekundi järel ja see vastas 30 kontrollist 27 korda. Kolm kontrolli ebaõnnestusid, kuni koormusjaotur lõpetas rikkis masinale päringute saatmise.

??? question "Leia viga: näide internetist"

    [Üks õpetus](https://medium.com/@ahosanhabib.974/aws-infrastructure-with-terraform-and-kubernetes-sample-deployment-with-layer-7-lb-cf92f42db2ca) loob Terraformiga neli EC2 masinat. Siis logib autor igasse masinasse, lülitab välja SELinuxi ja tulemüüri, paigaldab Kubernetese käsitsi ja kopeerib `kubeadm join` käsu tokeniga masinast masinasse. Mis juhtub, kui üks masin kaob?

    ??? success "Vastus"

        Uus masin tuleb seadistada samamoodi käsitsi, umbes 40 käsku. Keegi ei mäleta täpset järjekorda ja uus masin tuleb eelmisest erinev. Tulemüüri ja SELinuxi väljalülitamine on turvaauk. Koodiga loodud klastris paigaldab `user_data` Kubernetese ise ja uus masin liitub klastriga ise: `apply` teeb kadunud masina uuesti.

**Kompromiss.** Iga koopia ja masin maksab. Kes jälgib, mis pilve alles jääb?

**Küsimus saalile.** Millal kontrolliti viimati, et teie teenus talub ühe masina kadu?

**Praktikumis.** Osa 8, nõue 4.


## 5. Mis alles jääb

**Mõiste.** Pilves tasutakse iga tunni eest, mil ressurss on olemas, ka siis, kui seda ei kasutata. **Koristus** tähendab, et iga ressursi elutsükkel lõpeb ettenähtud kustutamisega ja selleks on omanik teada.

**Probleem.** Pilves jääb alles kõik, mida keegi ei kustutanud, ja arve kasvab vaikselt. Kooli laboris võtab unustatud masin ainult mälu.

??? note "Tabel 6.3. Mis maksab Stockholmis umbes tunnis"

    | Ressurss | Hind | Märkus |
    |---|---:|---|
    | t3.small masin | ~2,2 senti | klastris on neli |
    | avalik IPv4-aadress | 0,5 senti | iga masin eraldi |
    | koormusjaotur | ~2,5 senti | lisaks liikluse tasu |
    | NAT gateway | ~4,6 senti | kõige sagedasem üllatus arvel, täna seda pole |

    Täpse hinna annab [AWS Pricing Calculator](https://calculator.aws/).

Neljamasinaline klaster nelja IPv4-aadressi ja koormusjaoturiga maksab umbes 13,3 senti tunnis (4 × (2,2 + 0,5) + 2,5) ehk umbes 3,2 eurot ööpäevas, ka siis, kui seda keegi ei kasuta.

**Lahendus.** Koristus on automaatika osa:

- **Sildid.** Iga ressurss saab koodist sildid `Project`, `Owner` ja `ManagedBy`. Nende järgi leiab, kelle ressurss see on ja kas seda tohib käsitsi muuta.
- **`destroy`.** Mida kood lõi, selle kood kustutab. `terragrunt run --all destroy` kustutab kõik kaustad vastupidises järjekorras.
- **Kontroll.** Skript, nagu `aws-leftovers.sh`, vaatab üle kogu konto, sest käsitsi loodud asju OpenTofu ei tea.
- **Eelarvehäire** saadab e-kirja, kui kulu ületab piiri. See ei peata midagi, ainult teatab.

**Tööriistad.** Suuremates organisatsioonides kasutatakse kulu jälgimiseks pilveteenuse enda eelarveid ja silditel põhinevat kulude jaotust. Koristamiseks on olemas avatud lähtekoodiga tööriistad, näiteks Cloud Custodian ja cloud-nuke, mis kustutavad reeglite alusel ressursse, mille silt puudub või on aegunud.

```hcl title="k06-aws/moodulid/klaster/main.tf"
default_tags {
  tags = {
    Project   = "labseis"
    Owner     = var.omanik
    ManagedBy = "terragrunt"
  }
}
```

**Näide praktikumist.** `run --all destroy` ja koristusskripti tulemus logisse. **Katse.** 1.12.2026 lõppes koristusskript reaga `tasulisi jääke pole`. Alles jäi ainult state'i bucket, mille skript märkis teabena.

??? question "Leia viga: näide internetist"

    [Üks ECS-i õpetus](https://faun.pub/deploying-a-docker-image-to-an-ecs-cluster-using-terraform-8aa86e91eeaa) loob kaks alamvõrku nii, et mõlemal on `availability_zone = "us-east-1a"` ja ressurssidel on ainult nimesildid. Aasta hiljem leiab keegi need ressursid kontolt. Kes on omanik ja kas neid tohib kustutada?

    ??? success "Vastus"

        Silt `Owner` ja silt `Project` puuduvad, seega ei ütle ressurss ise, kelle see on, ja kustutamine on aimamine. Ka `destroy` ei aita, kui state on kadunud. Sama õpetuse teised vead on eraldi teema: kaks alamvõrku samas tsoonis ei kaitse andmekeskuse rikke eest ja `centos:latest` muutub ajas, CentOS Linuxi tugi on lõppenud.

**Kompromiss.** Koristus on automaatne ainult siis, kui sildid on õiged. Silt, mis puudub või valetab, teeb ressursi nähtamatuks. Kes otsustab, mis tohib kustutatud saada?

**Küsimus saalile.** Kes teie organisatsioonis saab kustutada ressursi, mille omanikku ei tea?

**Praktikumis.** Osa 10, nõue 8.

??? abstract "Kokkuvõte"

    | Mis läheb valesti ilma inimeseta | Põhimõte | Tööriistad | Praktikumis |
    |---|---|---|---|
    | state on kellegi arvutis, kaks inimest teevad korraga `apply` | state ühes kohas, lukk, versioonid | OpenTofu, Pulumi, Crossplane, Terragrunt | osa 5 |
    | lekkinud võti annab igavese ligipääsu | ajutised volitused, identiteedi föderatsioon | OIDC, IAM roll, Vault, SSM | osad 2, 7 |
    | vigane muudatus jõuab pilve | CI enne tarnet, push või pull | GitHub Actions, GitLab CI, Jenkins, Argo CD, Flux | osa 9 |
    | masin kaob koos tootmisega | koopiad eri tõrkevaldkondades, tervisekontroll | Kubernetes, Auto Scaling Group, koormusjaotur | osa 8 |
    | unustatud ressurss maksab | sildid, elutsükkel, omanik | `destroy`, Cloud Custodian, eelarvehäire | osa 10 |

    Inimene otsustab, mis peab olema. Masin teeb, kontrollib ja koristab.
