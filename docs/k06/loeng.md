---
tags:
  - OpenTofu
  - Terragrunt
  - Kubernetes
  - AWS
  - CI/CD
---

# Loeng: automaatika, mis töötab ilma inimeseta

4\. kohtumisel lõi OpenTofu masinad Proxmoxis ja 5. kohtumisel hoidis Kubernetes rakendust töös. Mõlemal korral istus keegi terminali taga ja vaatas tulemust.

Ettevõttes käivitub automaatika ka siis, kui keegi ei vaata. Konveier töötab öösel, masin kaob nädalavahetusel, kaks inimest muudavad sama taristut korraga. Tänane küsimus on: mida peab automaatikale ette ütlema, et see töötaks ohutult ilma inimeseta?

??? abstract "Õpiväljundid"

    Pärast loengut ja praktikumi oskad:

    - selgitada, miks state peab olema ühes kohas ja lukuga;
    - kirjeldada, kuidas Terragrunt hoiab mitme keskkonna seaded ühes failis;
    - selgitada, kuidas konveier saab pilves õigused ilma püsiva võtmeta;
    - eristada CI-d ja CD-d ning nimetada GitHub Actionsi töövoo osad;
    - selgitada, miks kaks koopiat ei taga rikkekindlust ja mis seda tagab;
    - selgitada, miks koristus on automaatika osa.

## 1. State ühes kohas

Kaks inimest käivitavad sama koodiga `apply`. Kummalgi on oma arvutis fail `terraform.tfstate`. See fail on **state**: sinna kirjutab OpenTofu iga ressursi, mille ta lõi.

Enne muutmist võrdleb OpenTofu koodi ja state'i. Kui state'is ressurssi pole, loob OpenTofu selle. Kahe state'iga loob kumbki inimene samad ressursid uuesti või kustutab teise tehtu. Kui arvuti kaob, kaob ka teadmine, mis pilves olemas on.

<figure markdown="span">
  ![Vasakul inimesed A ja B, kummalgi oma state, mõlemad muudavad sama pilve. Paremal üks state S3 bucketis koos lukuga: A muudab, B ootab](assets/k06_l_state_yks.png)
  <figcaption>Joonis 6.1. Kaks state'i ja üks state S3-s (Talvik, 2026).</figcaption>
</figure>

Ettevõttes hoitakse state'i ühes kohas, näiteks AWS-i S3 bucketis. Bucket on krüpteeritud ja hoiab iga state'i versiooni eraldi, nii et katkise state'i asemel saab võtta eelmise.

`apply` ajal paneb OpenTofu state'ile **luku**. Kui teine inimene käivitab samal ajal `apply`, saab ta vea ja ootab. Alates OpenTofu 1.10-st on lukk S3-s endas ja eraldi andmebaasi pole vaja ([OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/)).

<figure markdown="span">
  ![Viis veergu: apply, teine apply, lukufail, state ja AWS. Apply loob lukufaili, loeb state'i, muudab ressursse, kirjutab uue state'i ja kustutab lukufaili. Teine apply saab vea, sest lukk on võetud](assets/k06_l_state.png)
  <figcaption>Joonis 6.2. Apply sammud, kui state ja lukk on S3-s (Talvik, 2026).</figcaption>
</figure>

Kui state viiakse kaustast S3-sse üle, on hetk, mil uus state on tühi. 1.12.2026 katses näitas `plan` sel hetkel `Plan: 6 to add`: masin, turvagrupp, kolm reeglit ja võti. `apply` oleks loonud kõik teist korda ja vanad ressursid oleksid jäänud ilma omanikuta maksma. Pärast vana state'i üleslaadimist ütles `plan` `No changes`.

??? info "Kus hoiavad state'i teised tööriistad"

    | Tööriist | Kus on state |
    |---|---|
    | OpenTofu ja Terraform | fail bucketis: S3, Google Cloud Storage, Azure Blob |
    | Pulumi | Pulumi teenuses või bucketis |
    | CloudFormation, Bicep | pilveteenus hoiab ise |
    | Crossplane | Kubernetese klastris |

    OpenTofu tekkis 2023. aastal, kui HashiCorp muutis Terraformi litsentsi. Kood on Terraformiga valdavalt ühilduv.

??? question "Kontrolli ennast"

    Inimene A teeb `apply`. Samal ajal käivitab inimene B `apply` sama koodiga. State on S3-s lukuga. Mis juhtub?

    A. Mõlemad muudatused tehakse ja viimane jääb kehtima.  
    B. B saab vea ja ootab, kuni lukk vabaneb.  
    C. OpenTofu liidab mõlemad muudatused kokku.

    ??? success "Vastus"

        B. Lukk lubab state'i korraga muuta ühel. Teine saab vea `Error acquiring the state lock`.

Praktikumis viid osas 5 oma masina state'i S3-sse.

## 2. Terragrunt: üks seadistus, mitu keskkonda

Kui keskkondi on mitu, näiteks staging ja tootmine, vajab iga keskkond oma state'i. Ilma lisatööriistata kirjutatakse igasse kausta oma `backend`-plokk ja bucketi nimi kopeeritakse käsitsi. Kui uues kaustas jääb `key` muutmata, kirjutavad kaks keskkonda sama state'i üle.

**Terragrunt** käivitab OpenTofut nii, et state'i seaded on ühes failis `root.hcl` ([Terragrunti dokumentatsioon](https://terragrunt.gruntwork.io/docs/)). Kõik kaustad kasutavad seda faili. `key` arvutatakse kausta nimest, nii et iga keskkond saab oma state'i.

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

Kood on **moodulites**. Moodul ei tea, millises keskkonnas teda kasutatakse. Kaust `live` ütleb, millist moodulit ja milliseid väärtusi keskkond kasutab:

```hcl title="k06-aws/live/klaster/terragrunt.hcl"
include "root" { path = find_in_parent_folders("root.hcl") }
terraform { source = "../../moodulid/klaster" }
inputs = { omanik = "<sinu-nimi>", image_tag = "k6" }
```

<figure markdown="span">
  ![root.hcl annab state'i seaded kaustadele live/alus, live/klaster ja live/klaster-prod. Need kasutavad mooduleid moodulid/alus ja moodulid/klaster](assets/k06_l_terragrunt.png)
  <figcaption>Joonis 6.3. Ühine fail, keskkonnad ja moodulid (Talvik, 2026).</figcaption>
</figure>

Uus keskkond on üks uus kaust `live` all ja kood jääb samaks. Käsk `terragrunt run --all apply` käivitab kõik kaustad õiges järjekorras.

??? question "Kontrolli ennast"

    Lisad kausta `live/klaster-prod`. Kuhu läheb selle state?

    A. Samasse faili, kus on `live/klaster` state.  
    B. Eraldi faili `klaster-prod/terraform.tfstate` samas bucketis.  
    C. Kohalikku kausta, sest `root.hcl` seda ei näe.

    ??? success "Vastus"

        B. `key` arvutatakse kausta nimest, nii et iga kaust saab oma state'i.

State on nüüd ühes kohas ja kõik keskkonnad kasutavad seda. Kes sellele ja AWS-i kontole ligi pääseb, saab muuta kõike.

Praktikumis teed osas 5 failid `root.hcl` ja `live/klaster/terragrunt.hcl`.

## 3. Ligipääs ilma püsiva võtmeta

Konveier peab saama AWS-is masinaid vaadata ja luua. Lihtsaim viis on anda talle **püsiv võti**: kaks pikka sõnet, mis kehtivad, kuni keegi need kustutab. Kui selline võti satub Giti, leiavad automaatsed skannerid selle kiiresti. Võtmega saab teha kõike, mida võtme omanik.

Teine viis on **ajutised volitused**, mis kehtivad mõne tunni ja aeguvad ise. Inimene saab need brauseris sisse logides: käsk `aws login` loob sessiooni ja kettale ei jää ühtegi võtit ([AWS CLI sisselogimise juhend](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)). 1.12.2026 katses olid pärast sisselogimist kaustas `~/.aws/` failid `config` ja `login`, faili `credentials` ei olnud.

Konveier saab ajutised volitused **OIDC** kaudu. GitHub annab tööle tõendi, kus on kirjas repositoorium ja haru. AWS kontrollib tõendit ja annab tunniks rolli volitused ([GitHubi OIDC AWS-iga](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)).

<figure markdown="span">
  ![Vasakul GitHub: push käivitab runneris töö, mis saab tõendi oma repositooriumi ja haru kohta. Paremal AWS-i konto: STS kontrollib OIDC provideri kaudu tõendi allkirja ja rolli k06-ci tingimust ning annab tunniks ajutised volitused. Nendega loeb tofu plan ressursse](assets/k06_l_oidc.png)
  <figcaption>Joonis 6.4. Kuidas konveier saab AWS-is ajutised volitused ilma võtmeta (Talvik, 2026).</figcaption>
</figure>

Roll lubab ainult seda, mida tööks vaja ([IAM-i soovitused](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)). Praktikumi roll ainult loeb, sest konveier teeb `plan`-i ja `apply`-d ei tee. Seepärast lubab tingimus rolli kasutada repositooriumi igalt harult:

```hcl title="k06-aws/moodulid/alus/main.tf"
Condition = {
  StringLike = { "token.actions.githubusercontent.com:sub" = "repo:${var.github_repo}:*" }
}
```

Rolli, mis teeb `apply`-d, tohib kasutada ainult harult `main`: `repo:<org>/<repo>:ref:refs/heads/main`.

Sama põhimõte kehtib masinate halduse kohta. Klastri masinatel ei ole SSH-võtit ega avatud porti 22. **Session Manager** avab terminali rolli õigustega ja iga sessioon jääb AWS-i logisse ([Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)). Rakenduse paroole ei ole koodis ega state'is, sest serveri käivitusskript loob need klastris käsuga `openssl rand`.

??? question "Kontrolli ennast"

    Arendaja kirjutab oma AWS-i võtme töövoofaili, et GitHub Actions saaks masinaid luua:

    ```yaml
    env:
      AWS_ACCESS_KEY_ID: AKIA...
      AWS_SECRET_ACCESS_KEY: wJalr...
    ```

    Mis on kõige suurem oht?

    A. Võti aegub tunni pärast ja töö kukub läbi.  
    B. Võti on Gitis, kehtib igavesti ja sellel on arendaja kõik õigused.  
    C. GitHub Actions ei loe keskkonnamuutujaid.

    ??? success "Vastus"

        B. Võti jääb Giti ajalukku ka pärast kustutamist. Õige on roll ainult vajalike õigustega, mida tohib kasutada ainult see repositoorium OIDC kaudu.

Konveier saab nüüd ise taristut muuta. Enne seda peab keegi kontrollima, et muudatus on õige.

Praktikumis logid osas 2 sisse käsuga `aws login` ja haldad osas 7 klastrit SSM-tunneli kaudu.

## 4. Iga muudatus kontrollitakse

Inimene muudab koodi ja unustab tühiku või sulu. Ilma kontrollita jõuab viga pilve ja selgub alles siis, kui midagi on katki.

**CI** (continuous integration, pidev integreerimine) tähendab, et iga push käivitab kohe kontrolli: vorming, süntaks, testid, image'i ehitus. **CD** (continuous delivery, pidev tarne) tähendab, et kontrollitud muudatus viiakse testkeskkonda ja inimese kinnitusel tootmisse. Täna teed CI, 7. kohtumisel CD.

<figure markdown="span">
  ![Push, test, ehitus ja skänn on CI ehk K6 GitHub Actions. Staging ja tootmine nupuvajutusega on CD ehk K7 GitLab CI. Viga peatub esimeses punases sammus](assets/k06_l_cicd.png)
  <figcaption>Joonis 6.5. CI kontrollib, CD viib serverisse (Talvik, 2026).</figcaption>
</figure>

Enne CI-d kontrollis koodi inimene, kui meelde tuli, või Jenkins ettevõtte oma serveris. Praegu on CI koodihoidla osa: GitHub Actions avati kõigile 2019. aastal, GitLabis on GitLab CI. Kursusel töötab GitHub Actions juba praegu: tag'i peale käivitab see testid ja Classroom 50 arvutab nende põhjal tulemuse.

GitHub Actionsi **töövoog** on fail kaustas `.github/workflows/` ([GitHub Actionsi mõisted](https://docs.github.com/en/actions/get-started/understand-github-actions)). **Sündmus** (`on: push`) käivitab töövoo. **Töö** (`jobs`) käivitub GitHubi masinas ehk **runneris**. **Sammud** (`steps`) on käsud järjest.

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

`fmt` kontrollib vormingut ja `validate` süntaksit. Kumbki ei vaja AWS-i, sest need ei küsi pilvest midagi. `plan` vajab pilves lugemisõigust ja saab selle osas 3 kirjeldatud OIDC rolliga.

??? info "Kaks tarnemudelit: push ja pull"

    Push-mudelis saadab konveier muudatuse klastrisse või pilve. Konveier vajab selleks volitusi.

    Pull-mudelis jälgib klastris töötav agent Giti ja toob muudatused ise. Konveieril klastri volitusi ei ole. Kubernetese puhul on levinumad Argo CD ja Flux.

    | | Push | Pull |
    |---|---|---|
    | Kes muudatuse teeb | konveier | klastris töötav agent |
    | Kus on klastri volitused | konveieri juures | klastris |
    | Tööriistad | GitHub Actions, GitLab CI, Jenkins | Argo CD, Flux |

??? question "Kontrolli ennast"

    [Üks õpetus](https://dev.to/destinyobs/automating-cloud-deployments-aws-terraform-docker-and-cicd-3i1n) lõpetab töövoo käsuga, mille lõpus on `|| true`. Mis juhtub, kui see käsk ebaõnnestub?

    A. Töövoog läheb punaseks ja peatub.  
    B. Töövoog jääb roheliseks, kuigi käsk ebaõnnestus.  
    C. GitHub käivitab sammu uuesti.

    ??? success "Vastus"

        B. `|| true` peidab vea. Konveier peab vea korral peatuma, muidu ei tea keegi, et midagi kukkus.

Kontroll näeb koodi, aga töötavat süsteemi ei näe. Kood võib olla õige ja masin kaob ikkagi.

Praktikumis teed osas 9 töövoo ja meelega vigase vormingu, mis läheb punaseks.

## 5. Masin kaob

5\. kohtumisel nägid, et Kubernetes hoiab soovitud arvu koopiaid töös. Kubernetes nimetab klastri masinat **sõlmeks** (node) ja rakenduse koopiat **pod'iks**. Siin on tekstis masin ja koopia.

Masin kaob ilma hoiatuseta: riistvara rike, hooldus või kustutamine. Katses pani Kubernetes tootmise mõlemad `app01` koopiad samasse masinasse. Kui see masin kaob, on tootmine maas, kuni Kubernetes koopiad mujale tõstab. Vaikimisi ootab ta umbes 5 minutit.

<figure markdown="span">
  ![Vasakul kolm masinat, mõlemad app01 masinas 1, masin 1 kaob ja tootmine on maas. Paremal topologySpreadConstraints: app01 masinates 1 ja 2, masin 1 kaob ja tootmine vastab](assets/k06_l_rike.png)
  <figcaption>Joonis 6.6. Kaks koopiat aitavad ainult eri masinates (Talvik, 2026).</figcaption>
</figure>

Koopiad peavad olema eri masinates. Seda ütleb Kubernetesele reegel `topologySpreadConstraints`:

```yaml title="k06-aws/moodulid/klaster/labseis.yaml.tftpl"
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    labelSelector: {matchLabels: {app: app01}}
```

Teine reegel, `tolerationSeconds: 30`, tõstab koopiad rikkis masinast mujale 30 sekundiga.

Kolmas osa on **valmiduse kontroll** (readiness). Koopia saab päringuid alles siis, kui aadress `/health` vastab. Koormusjaotur küsib sama aadressi ja ei saada päringuid masinale, mis ei vasta.

Parandatud koodiga kustutati katses masin, kus oli üks `app01` koopia. Tootmist kontrolliti iga 10 sekundi järel ja see vastas 30 kontrollist 27 korda. Kolm kontrolli ebaõnnestusid, kuni koormusjaotur lõpetas rikkis masinale päringute saatmise.

**Elusoleku kontroll** (liveness) kontrollib ainult seda, kas protsess töötab. Katses oli liveness alguses seotud aadressiga `/health`, mis kontrollib ka RabbitMQ-d. Kui RabbitMQ kadus, taaskäivitas Kubernetes rakendust uuesti ja uuesti, kuigi rakendus ise töötas. Üks puuduv teenus viis maha kogu rakenduse.

??? question "Kontrolli ennast"

    Deployment'il on 2 koopiat. Mõlemad on samas masinas. See masin kaob. Mis juhtub?

    A. Tootmine töötab edasi, sest koopiaid on kaks.  
    B. Tootmine on maas, kuni Kubernetes koopiad teise masinasse tõstab.  
    C. Kubernetes ei tee midagi, sest Deployment on olemas.

    ??? success "Vastus"

        B. Kaks koopiat samas masinas kaovad koos. Reegel `topologySpreadConstraints` paneb need eri masinatesse.

Iga koopia ja masin maksab. Pilves maksab ka see, mis jäi kogemata alles.

Praktikumis kustutad osas 8 masina, kus on tootmise koopiad, leiad Headlampist põhjuse ja parandad koodi.

## 6. Mis alles jääb

Kooli laboris võtab unustatud masin ainult mälu. Pilves maksab iga ressurss iga tunni eest, ka siis, kui seda keegi ei kasuta.

??? note "Tabel 6.1. Mis maksab Stockholmis umbes tunnis"

    | Ressurss | Hind | Märkus |
    |---|---:|---|
    | t3.small masin | ~2,2 senti | klastris on neli |
    | avalik IPv4-aadress | 0,5 senti | iga masin eraldi |
    | koormusjaotur | ~2,5 senti | lisaks liikluse tasu |
    | NAT gateway | ~4,6 senti | täna seda pole |
    | **klaster kokku** | **~13 senti** | ööpäevas umbes 3,2 eurot |

    Täpse hinna annab [AWS Pricing Calculator](https://calculator.aws/).

Seepärast on koristus automaatika osa. Mida kood lõi, selle kood kustutab: `terragrunt run --all destroy` kustutab kõik kaustad vastupidises järjekorras.

Käsitsi loodud ressursse OpenTofu ei tea, sest neid pole state'is. Need leiab skript, mis vaatab üle kogu konto. 1.12.2026 katses lõppes koristusskript reaga `tasulisi jääke pole`. Alles jäi ainult state'i bucket, sest selles on järgmise korra state.

Iga ressurss saab koodist sildid. Nende järgi leiab, kelle ressurss see on ja kas seda tohib käsitsi muuta:

```hcl title="k06-aws/moodulid/klaster/main.tf"
default_tags {
  tags = {
    Project   = "labseis"
    Owner     = var.omanik
    ManagedBy = "terragrunt"
  }
}
```

??? question "Kontrolli ennast"

    Testi ajal loodi konsoolis käsitsi NAT gateway. Pärast tööd käivitati `terragrunt run --all destroy` ja see lõppes veata. Mis jäi alles?

    A. Mitte midagi, `destroy` kustutab kõik.  
    B. NAT gateway ja selle IP-aadress, sest neid pole state'is.  
    C. Ainult state'i bucket.

    ??? success "Vastus"

        B. OpenTofu kustutab ainult seda, mis on state'is. NAT gateway maksab umbes 4,6 senti tunnis ehk ligi 33 eurot kuus. Selle leiab koristusskript ja sellel puudub silt `ManagedBy`.

Praktikumis kustutad osas 10 kõik ja paned koristusskripti tulemuse logisse.

??? abstract "Kokkuvõte"

    | Mis läheb valesti ilma inimeseta | Mis seda ära hoiab | Praktikumis |
    |---|---|---|
    | kaks inimest teevad korraga `apply` | state S3-s, lukk, versioonid | osa 5 |
    | keskkondade seaded kopeeritakse käsitsi | Terragrunt, `root.hcl`, moodulid | osa 5 |
    | lekkinud võti annab igavese ligipääsu | `aws login`, roll, OIDC, SSM | osad 2, 7 |
    | vigane muudatus jõuab pilve | CI: iga push kontrollitakse | osa 9 |
    | masin kaob koos tootmisega | koopiad eri masinates, readiness | osa 8 |
    | unustatud ressurss maksab | `destroy`, sildid, koristusskript | osa 10 |
