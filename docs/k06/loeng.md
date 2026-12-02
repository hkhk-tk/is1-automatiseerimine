---
tags:
  - Terragrunt
  - OpenTofu
  - Kubernetes
  - AWS
  - CI/CD
---

# Loeng: automaatika, mis töötab ilma inimeseta

4\. kohtumisel lõi OpenTofu masinad Proxmoxis ja 5. kohtumisel hoidis Kubernetes rakenduse töös. Mõlemal korral istus keegi terminali taga ja vaatas tulemust. Ettevõttes käivitub automaatika ka siis, kui keegi ei vaata: konveier öösel, masin, mis kaob nädalavahetusel, töökaaslane, kes teeb samal ajal sama muudatust.

Tänase loengu küsimus on üks: **mida peab automaatikale ette ütlema, et see töötaks ilma inimeseta ohutult?** Iga osa vastab sellele ühe nurga alt. Näited tulevad praktikumist: Labori seis viiakse üle AWS-i Kubernetese klastrisse.

??? abstract "Õpiväljundid"

    Pärast loengut ja praktikumi oskad:

    - selgitada, miks state peab olema ühes kohas ja lukuga ning kuidas Terragrunt seda korraldab;
    - selgitada, kuidas automaatika saab pilves õigused ilma püsiva võtmeta;
    - eristada CI-d ja CD-d ning nimetada GitHub Actionsi töövoo osad;
    - selgitada, miks kaks koopiat ei taga rikkekindlust ja mis seda tagab;
    - selgitada, miks koristus on automaatika osa.

## 1. Taristu seis ühes kohas

OpenTofu teab, mida ta lõi, sest see on kirjas **state'is**. 4. kohtumisel oli state sinu kaustas. Üksi töötades on see piisav.

Kui sama koodiga töötab kaks inimest, on kummalgi oma state. Kumbki peab oma state'i õigeks ja `apply` võib luua ressursid kaks korda või kustutada teise inimese tehtu. Kui arvuti kaob, kaob ka teadmine, mis pilves olemas on.

Ettevõttes on state ühes kohas, näiteks S3-s. Bucket hoiab iga muudatust eraldi versioonina, nii et vigast state'i saab taastada. **Lukk** tähendab, et `apply` ajal ei saa keegi teine state'i muuta. Alates OpenTofu 1.10-st on lukk S3-s endas ja eraldi andmebaasi pole vaja ([OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/)).

<figure markdown="span">
  ![Jadajoonis viie veeruga: apply, teine apply, lukufail .tflock, terraform.tfstate ja AWS. Apply loob lukufaili, loeb state'i, muudab ressursse, kirjutab state'i uue versiooni ja kustutab lukufaili. Teine apply proovib samal ajal lukufaili luua ja saab vea Error acquiring the state lock](assets/k06_l_state.png)
  <figcaption>Joonis 6.1. Apply sammud, kui state ja lukk on S3-s (Talvik, 2026).</figcaption>
</figure>

Ilma lisatööriistata kirjutatakse `backend`-plokk igasse kausta eraldi ning bucketi nimi ja võti kopeeritakse käsitsi. Kui uues kaustas jääb `key` muutmata, kirjutavad kaks keskkonda sama state'i üle.

**Terragrunt** on tööriist OpenTofu ümber ([Terragrunti dokumentatsioon](https://terragrunt.gruntwork.io/docs/)). Üks fail `root.hcl` ütleb, kus on state, ja kõik kaustad kasutavad seda. Kood on **moodulites**, mis ei tea, kus neid kasutatakse. Kaust `live` ütleb, millise mooduliga ja milliste väärtustega konkreetne keskkond töötab. Uus keskkond on üks uus fail.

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

Projekt algab tavaliselt ühest kaustast ja kohalikust state'ist. Kui see kasvab, viiakse state üle ühte kohta. Ülekandmisel on üks ohtlik hetk: uus state on tühi.

1.12.2026 tehtud katses viidi Terragrunti üle üks masin koos turvagrupi, kolme reegli ja võtmega. Tühja state'iga näitas `plan` `Plan: 6 to add`, sest tühja state'i järgi ei ole midagi olemas. `apply` oleks loonud kõik teist korda ja vanad ressursid oleksid jäänud ilma omanikuta maksma. Pärast vana state'i üleslaadimist ütles `plan` `No changes`.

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

    Mida peab enne tegema, et see töötaks? Mis juhtub, kui teine keskkond kasutab sama koodi?

    ??? success "Vastus"

        Bucket ja DynamoDB tabel tuleb enne käsitsi luua. Need jäävad koodist välja ja hiljem ei tea keegi, kes need lõi. OpenTofu 1.10-st alates saab luku panna S3-sse endasse (`use_lockfile = true`) ja lisatabelit pole vaja. Nimed ja regioon on koodi kirjutatud: teine keskkond kopeerib ploki ja peab meeles pidama, et `key` muuta, muidu kirjutab see sama state'i üle. Terragrunti `root.hcl` arvutab bucketi nime konto numbrist ja `key` kausta nimest.

**Kompromiss:** state on nüüd kriitiline. Kes sellele ja kontole ligi pääseb, saab muuta kõike.

**Praktikumis:** osa 5, nõuded 1 ja 2. Viid osa 4 masina Terragrunti üle, näed tühja state'i hoiatust ja lukku.

## 2. Ligipääs ilma võtmeta

Eelmine osa jättis lahtiseks, kes state'ile ja kontole ligi pääseb. Automaatika, mis muudab taristut, vajab õigusi. Lihtsaim on anda talle **püsiv võti**: kaks pikka sõnet, mis kehtivad, kuni keegi need kustutab. Kui selline võti satub Giti, leiavad automaatsed skannerid selle kiiresti ja kasutavad sinu kontot.

Valik on **ajutised volitused**, mis kehtivad mõne tunni ja aeguvad ise. Inimene saab need brauseris sisse logides: `aws login` loob sessiooni ([AWS CLI sisselogimise juhend](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)).

Masin saab ajutised volitused **rollist**. Konveier tõendab **OIDC**-ga, et töö tuleb just sellest repositooriumist, ja saab rolli ajutised volitused ([GitHubi OIDC AWS-iga](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)). Koodis ega seadetes pole midagi, mida varastada. Roll lubab ainult seda, mida tööks vaja ([IAM-i soovitused](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)).

<figure markdown="span">
  ![Vasakul GitHub: push käivitab runneris töö, mis saab tõendi oma repositooriumi ja haru kohta. Paremal AWS-i konto: STS kontrollib OIDC provideri kaudu tõendi allkirja ja rolli k06-ci tingimust ning annab tunniks ajutised volitused. Nendega loeb tofu plan ressursse](assets/k06_l_oidc.png)
  <figcaption>Joonis 6.3. Kuidas konveier saab AWS-is ajutised volitused ilma võtmeta (Talvik, 2026).</figcaption>
</figure>

```hcl title="k06-aws/moodulid/alus/main.tf"
Condition = {
  StringLike = { "token.actions.githubusercontent.com:sub" = "repo:${var.github_repo}:*" }
}
```

Tingimuse lõpus olev `*` lubab rolli kasutada igalt harult ja pull request'ilt. Siin on see teadlik valik, sest roll ainult loeb (`ReadOnlyAccess`) ja `plan` peab töötama ka pull request'is. Roll, mis teeb `apply`, kitsendatakse haruni `main`: `repo:<org>/<repo>:ref:refs/heads/main`.

Sama mõte kehtib halduse kohta. Klastri masinatel pole SSH-võtit ega avatud porti 22. **Session Manager** avab terminali rolli õigustega ja iga sessioon jääb AWS-i logisse ([Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)). Rakenduse paroole ei ole koodis ega state'is: serveri käivitusskript loob need klastris käsuga `openssl rand`.

1.12.2026 tehtud katses olid pärast `aws login`-it kaustas `~/.aws/` failid `config` ja `login`. Faili `credentials` ei olnud: püsivat võtit kettal pole.

??? question "Leia viga"

    Arendaja tahab, et GitHub Actions saaks masinaid luua. Ta kirjutab oma võtme töövoofaili:

    ```yaml
    env:
      AWS_ACCESS_KEY_ID: AKIA...
      AWS_SECRET_ACCESS_KEY: wJalr...
    ```

    ??? success "Vastus"

        Võti on Gitis ja seda näeb igaüks, kellel on repositooriumile ligipääs. Võti kehtib, kuni see kustutatakse, ja sellel on arendaja kõik õigused. Õige on roll ainult vajalike õigustega, mida tohib kasutada ainult see repositoorium OIDC kaudu.

**Kompromiss:** automaatika muudab nüüd taristut ilma inimeseta. Kes kontrollib, et muudatus on õige?

**Praktikumis:** osad 2 ja 7, nõuded 5 ja 6. Logid sisse `aws login`-iga, haldad klastrit SSM-tunneli kaudu ja Headlampis on ainult vaatamisõigus.

## 3. Iga muudatus kontrollitakse

Muudatust kontrollib masin, enne kui see jõuab pilve. **CI** (continuous integration, pidev integreerimine) tähendab, et iga push käivitab kohe kontrolli: vorming, süntaks, testid, image'i ehitus. **CD** (continuous delivery, pidev tarne) tähendab, et kontrollitud muudatus viiakse ise testkeskkonda ja inimese kinnitusel tootmisse. Täna teed CI, 7. kohtumisel CD.

<figure markdown="span">
  ![Push, test, ehitus ja skänn on CI ehk K6 GitHub Actions. Staging ja tootmine nupuvajutusega on CD ehk K7 GitLab CI. Viga peatub esimeses punases sammus](assets/k06_l_cicd.png)
  <figcaption>Joonis 6.4. CI kontrollib, CD viib serverisse (Talvik, 2026).</figcaption>
</figure>

Enne CI-d kontrollis koodi inimene, kui meelde tuli, või Jenkins ettevõtte oma serveris. Praegu on CI koodihoidla osa: GitHub Actions avati kõigile 2019. aastal, GitLabis on sama GitLab CI. Sa oled GitHub Actionsit juba näinud: kui teed tag'i `k05`, käivitab GitHub Actions testid ja Classroom 50 arvutab nende põhjal tulemuse.

GitHub Actionsi töövoog on fail kaustas `.github/workflows/` ([GitHub Actionsi mõisted](https://docs.github.com/en/actions/get-started/understand-github-actions)). **Sündmus** (`on: push`) käivitab töövoo. **Töö** (`jobs`) käivitub GitHubi masinas ehk **runneris**.

**Sammud** (`steps`) on käsud järjest.

```yaml title=".github/workflows/k06-ci.yml"
on:
  push:
    paths: ["k06-aws/**"]
jobs:
  tofu:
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

`fmt` ja `validate` ei vaja AWS-i: need kontrollivad koodi, aga ei küsi pilvest midagi. `init -backend=false` laadib alla ainult providerid ega puuduta state'i. `plan` vajab pilves lugemisõigust: selle annab osas 2 kirjeldatud OIDC roll, praktikumis on see lisaülesanne.

??? question "Leia viga: terve konveier internetist"

    [Üks õpetus](https://dev.to/destinyobs/automating-cloud-deployments-aws-terraform-docker-and-cicd-3i1n) ehitab push'i peale image'id, viib need Docker Hubi ja logib SSH-ga masinasse, kus käivitab uued konteinerid. Õpetuses on tulemüüris pordid 22, 8000, 5173 ja 5432 avatud kogu internetile, kõik image'id on sildiga `latest`, andmebaasi parool on `docker run` käsureal ja töövoo lõpus on `|| true`. Mis neist on ohtlik?

    ??? success "Vastus"

        Andmebaas on internetist kättesaadav ja SSH on kõigile lahti. `latest` võib iga kord tuua teise versiooni ja keegi ei tea, mis töötab. Parool käsureal jääb protsesside loendisse. `|| true` peidab vead: konveier on roheline ka siis, kui midagi kukkus. Konveier peab vea korral peatuma.

**Kompromiss:** kontroll näeb koodi, mitte töötavat süsteemi. Mis saab, kui masin kaob pärast `apply`-d?

**Praktikumis:** osa 9, nõue 7. Teed töövoo, mis kontrollib mooduleid, ja meelega vigase vormingu, mis läheb punaseks.

## 4. Masin kaob

Masin kaob ja töökohal juhtub see ilma hoiatuseta: riistvara rike, hooldus, kustutamine. Kubernetes nimetab klastri masinat **sõlmeks** (node) ja rakenduse koopiat **pod'iks**. Edaspidi on tekstis masin ja koopia.

Kubernetes hoiab soovitud arvu koopiaid töös, aga ei tea iseenesest, et koopiad peaksid olema eri masinates. Katses pani Kubernetes tootmise mõlemad `app01` koopiad samasse masinasse. Kui see masin kaob, on tootmine maas, kuni Kubernetes koopiad mujale tõstab. Vaikimisi ootab ta umbes 5 minutit.

<figure markdown="span">
  ![Vasakul kolm masinat, mõlemad app01 masinas 1, masin 1 kaob ja tootmine on maas. Paremal topologySpreadConstraints: app01 masinates 1 ja 2, masin 1 kaob ja katses vastas tootmine 30 kontrollist 27 korda](assets/k06_l_rike.png)
  <figcaption>Joonis 6.5. Kaks koopiat aitavad ainult eri masinates (Talvik, 2026).</figcaption>
</figure>

Rikkekindlus koosneb neljast osast:

- **Koopiad eri masinates.** `topologySpreadConstraints` jagab koopiad masinate vahel.
- **Kiire ümberpaigutamine.** `tolerationSeconds: 30` tõstab koopiad rikkis masinast 30 sekundiga mujale.
- **Valmiduse kontroll** (readiness). Koopia saab liiklust alles siis, kui `/health` vastab. Koormusjaotur küsib sama aadressi ja ei saada päringuid masinale, mis ei vasta.
- **Elusoleku kontroll** (liveness) kontrollib ainult seda, kas protsess elab.

Valmiduse ja elusoleku kontrolli segamini ajamine on ohtlik. Katses oli liveness esialgu seotud `/health`-iga, mis kontrollib ka RabbitMQ-d. Kui RabbitMQ kadus, taaskäivitas Kubernetes rakendust uuesti ja uuesti, kuigi rakendus ise töötas. Automaatika tegi täpselt seda, mida kästi, ja üks puuduv sõltuvus viis maha kogu rakenduse.

```yaml title="k06-aws/moodulid/klaster/labseis.yaml.tftpl"
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    labelSelector: {matchLabels: {app: app01}}
```

Parandatud koodiga kustutati katses masin, kus oli üks `app01` koopia. Tootmist kontrolliti iga 10 sekundi järel ja see vastas 30 kontrollist 27 korda. Kolm kontrolli ebaõnnestusid, kuni koormusjaotur lõpetas rikkis masinale päringute saatmise.

??? question "Leia viga: näide internetist"

    [Üks õpetus](https://medium.com/@ahosanhabib.974/aws-infrastructure-with-terraform-and-kubernetes-sample-deployment-with-layer-7-lb-cf92f42db2ca) loob Terraformiga neli EC2 masinat. Siis logib autor igasse masinasse, lülitab välja SELinuxi ja tulemüüri, paigaldab Kubernetese käsitsi ja kopeerib `kubeadm join` käsu tokeniga masinast masinasse. Mis juhtub, kui üks masin kaob?

    ??? success "Vastus"

        Uus masin tuleb seadistada samamoodi käsitsi, umbes 40 käsku. Keegi ei mäleta täpset järjekorda ja uus masin tuleb eelmisest erinev. Tulemüüri ja SELinuxi väljalülitamine on turvaauk. Koodiga loodud klastris paigaldab `user_data` Kubernetese ise ja uus masin liitub klastriga ise: `apply` teeb kadunud masina uuesti.

**Kompromiss:** iga koopia ja masin maksab. Kes jälgib, mis pilve alles jääb?

**Praktikumis:** osa 8, nõue 4. Kustutad masina, kus on tootmise koopiad, leiad Headlampi sündmustest põhjuse, parandad koodi ja kordad katset.

## 5. Mis alles jääb

Pilves jääb alles kõik, mida keegi ei kustutanud, ja see maksab iga tunni eest. Kooli laboris võtab unustatud masin ainult mälu. Pilves kasvab arve vaikselt.

??? note "Tabel 6.1. Mis maksab Stockholmis umbes tunnis"

    | Ressurss | Hind | Märkus |
    |---|---:|---|
    | t3.small masin | ~2,2 senti | klastris on neli |
    | avalik IPv4-aadress | 0,5 senti | iga masin eraldi |
    | koormusjaotur | ~2,5 senti | lisaks liikluse tasu |
    | NAT gateway | ~4,6 senti | kõige sagedasem üllatus arvel, täna seda pole |
    | **klaster kokku** | **~13 senti** | neli masinat, neli IPv4-aadressi, koormusjaotur |

    Täpse hinna annab [AWS Pricing Calculator](https://calculator.aws/).

Koristus on seepärast automaatika osa:

- **Sildid.** Iga ressurss saab koodist sildid `Project`, `Owner` ja `ManagedBy`. Nende järgi leiab, kelle ressurss see on ja kas seda tohib käsitsi muuta.
- **`destroy`.** Mida kood lõi, selle kood kustutab. `terragrunt run --all destroy` kustutab kõik kaustad vastupidises järjekorras.
- **Kontroll.** Skript `aws-leftovers.sh` vaatab üle kogu konto, sest käsitsi loodud asju OpenTofu ei tea.
- **Eelarvehäire** saadab e-kirja, kui kulu ületab piiri. See ei peata midagi, ainult teatab.

```hcl title="k06-aws/moodulid/klaster/main.tf"
default_tags {
  tags = {
    Project   = "labseis"
    Owner     = var.omanik
    ManagedBy = "terragrunt"
  }
}
```

??? question "Leia viga: olukord"

    Testi ajal lõi töökaaslane konsoolis käsitsi NAT gateway, et privaatvõrgu masinad pääseksid internetti. Pärast tööd käivitas ta `terragrunt run --all destroy` ja see lõppes veata. Mis jäi alles ja kuidas see välja tuleb?

    ??? success "Vastus"

        Alles jäid NAT gateway ja selle avalik IP-aadress. OpenTofu kustutab ainult seda, mis on state'is, ja käsitsi loodut seal ei ole. NAT gateway maksab umbes 4,6 senti tunnis ehk ligi 33 eurot kuus. Selle leiab koristusskript, sest see vaatab kogu kontot, ja ressursil puudub silt `ManagedBy`.

1.12.2026 tehtud katses lõppes koristusskript reaga `tasulisi jääke pole`. Alles jäi ainult state'i bucket, mille skript märkis teabena, sest selles on järgmise korra state.

**Kompromiss:** kustutatud klaster tuleb järgmisel korral uuesti luua. Katses kulus selleks 2 minutit 37 sekundit, nii et klastrit ei ole mõtet tundide vahel alles hoida.

**Praktikumis:** osa 10, nõue 8. `run --all destroy` ja koristusskripti tulemus logisse.

??? abstract "Kokkuvõte"

    | Mis läheb valesti ilma inimeseta | Mis seda ära hoiab | Praktikumis |
    |---|---|---|
    | state on kellegi arvutis, kaks inimest teevad korraga `apply` | Terragrunt, state S3-s, lukk, versioonid | osa 5 |
    | lekkinud võti annab igavese ligipääsu | `aws login`, roll, OIDC, SSM ilma avatud portideta | osad 2, 7 |
    | vigane muudatus jõuab pilve | CI: iga push kontrollitakse | osa 9 |
    | masin kaob koos tootmisega | koopiad eri masinates, readiness, koormusjaotur | osa 8 |
    | unustatud ressurss maksab | sildid, `destroy`, kontrollskript | osa 10 |

    Inimene otsustab, mis peab olema. Masin teeb, kontrollib ja koristab.
