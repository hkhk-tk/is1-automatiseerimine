---
tags:
  - OpenTofu
  - Terragrunt
  - AWS
  - CI/CD
  - GitHub Actions
---

# Loeng: OpenTofu pilves ja CI/CD

4\. kohtumisel lõi OpenTofu Proxmoxi provider'iga masinad kooli laboris ja state oli control node'i kaustas. 5. kohtumisel hoidis Kubernetes Labori seisu rakendust töös. Täna jätkub OpenTofu teise provider'iga: sama Labori seis läheb AWS-i, state läheb ühisesse hoidlasse ja koodi kontrollib iga push'i järel GitHub Actions.

??? abstract "Õpiväljundid"

    Pärast loengut ja praktikumi oskad:

    - nimetada, mis OpenTofu koodis provider'i vahetusel muutub ja mis jääb samaks;
    - viia kohaliku state'i üle S3-sse nii, et ükski ressurss uuesti ei teki;
    - kirjeldada, kuidas Terragrunt hoiab mitme keskkonna state'i seaded ühes failis;
    - selgitada, kuidas masin, inimene ja konveier saavad AWS-is õigused ilma püsiva võtmeta;
    - eristada pidevat integratsiooni, pidevat tarnimist ja pidevat paigaldust;
    - lugeda GitHub Actionsi töövoogu, mis kontrollib OpenTofu koodi;
    - selgitada, miks kaks koopiat ei taga rikkekindlust ja miks koristus on automaatika osa.

## 1. Sama OpenTofu, teine provider

4\. kohtumisel nägid, et OpenTofu ei klõpsa veebiliideses, vaid kasutab API-t. **Provider** on OpenTofu osa, mis tunneb ühe süsteemi API-t. Proxmoxi provider teab, kuidas kloonida malli, AWS-i provider teab, kuidas luua EC2 masin.

Töövoog jääb samaks: `init`, `plan`, `apply`, `destroy`. Samaks jäävad ka keel, muutujad, `for_each` ja state. Muutuvad ressursside nimed ja see, millest masin koosneb.

=== "Proxmox, 4. kohtumine"

    ```hcl
    resource "proxmox_virtual_environment_vm" "web" {
      name      = "web01"
      node_name = "SR630V3-1"
      clone  { vm_id = 1116 }
      memory { dedicated = 2048 }
    }
    ```

=== "AWS, täna"

    ```hcl
    resource "aws_instance" "server" {
      ami                    = data.aws_ssm_parameter.ubuntu.value
      instance_type          = "t3.small"
      iam_instance_profile   = aws_iam_instance_profile.masin.name
      vpc_security_group_ids = [aws_security_group.klaster.id]
      user_data              = templatefile("${path.module}/server.sh", { ... })
    }
    ```

Proxmoxis kloonis OpenTofu malli 1116. AWS-is on mall **AMI** (Amazon Machine Image) ja selle ID loeb kood AWS-ist, sest iga regiooni ja iga uuenduse AMI ID on erinev. Mälu ja protsessori asemel valitakse **masina tüüp**, näiteks `t3.small` on 2 vCPU ja 2 GB mälu. Cloud-init'i andmed on AWS-is `user_data`.

??? note "Tabel 6.1. Proxmox ja AWS OpenTofu koodis"

    | Mida kirjeldad | Proxmox | AWS |
    |---|---|---|
    | mall | `clone { vm_id = 1116 }` | `ami`, ID loetakse `data`-plokiga |
    | protsessor ja mälu | `cpu`, `memory` | `instance_type = "t3.small"` |
    | esimese käivituse seadistus | cloud-init draiv | `user_data` |
    | võrk ja tulemüür | sild `vmbr0`, Proxmoxi tulemüür | VPC, alamvõrk, turvagrupp |
    | kelle õigustega OpenTofu töötab | API token | `aws login` või IAM-roll |
    | masina õigused teistele teenustele | puuduvad | IAM-roll masina küljes |

AWS-is on igal ressursil hind ja Free plan lubab ainult osa masinatüüpe. EC2 masina osad, IAM ja Session Manager on lähemalt Pilveteenuste kursuse [EC2 loengus](https://hkhk-pilv.github.io/pilveteenused/k01/loeng-ec2/).

??? question "Kontrolli ennast"

    Proxmoxi koodis oli `memory { dedicated = 2048 }`. Mis vastab sellele AWS-is?

    A. `user_data`  
    B. `instance_type`  
    C. `ami`

    ??? success "Vastus"

        B. AWS-is ei valita mälu eraldi. Masina tüüp määrab protsessori ja mälu korraga.

Praktikumis lood osas 4 AWS-i provider'iga ühe masina.

## 2. State ühises hoidlas

4\. kohtumisel nägid, miks state Giti ei lähe: selles on saladused lihttekstina ja kahe haru state'i ei saa kokku liita. Seal oli ka lause, et meeskonnas hoitakse state'i ühises hoidlas koos lukuga. Täna see tehakse.

Ühine hoidla ehk **remote backend** on AWS-is S3 bucket. Bucket on krüpteeritud ja hoiab iga state'i versiooni eraldi, nii et katkise state'i asemel saab võtta eelmise.

`apply` alguses kirjutab OpenTofu bucketisse lukufaili. Kui teine inimene käivitab samal ajal `apply`, näeb tema OpenTofu lukufaili ja lõpetab veaga. Alates OpenTofu 1.10-st on lukk S3-s endas ja eraldi andmebaasi pole vaja ([OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/)).

<figure markdown="span">
  ![Viis veergu: apply, teine apply, lukufail, state ja AWS. Apply loob lukufaili, loeb state'i, muudab ressursse, kirjutab uue state'i ja kustutab lukufaili. Teine apply saab vea, sest lukk on võetud](assets/k06_l_state.png)
  <figcaption>Joonis 6.1. Apply sammud, kui state ja lukk on S3-s (Talvik, 2026).</figcaption>
</figure>

Ülekandmisel kordub see, mida nägid 4. kohtumisel uues kaustas: uus state on tühi ja plaan tahab kõik uuesti luua. 1.12.2026 katses näitas `plan` pärast backendi vahetust `Plan: 6 to add`: masin, turvagrupp, kolm reeglit ja võti. Proxmoxis oleks `apply` ebaõnnestunud `vm_id` konflikti tõttu. AWS-is konflikti ei ole ja `apply` oleks loonud teise komplekti, mis maksab samuti.

Seepärast laaditakse vana state enne esimest `apply`-d üles käsuga `state push`. Pärast seda ütles `plan` `No changes`.

??? question "Kontrolli ennast"

    State on S3-s lukuga. Inimene A teeb `apply`. Samal ajal käivitab inimene B `apply` sama koodiga. Mis juhtub?

    A. Mõlemad muudatused tehakse ja viimane jääb kehtima.  
    B. B saab vea ja ootab, kuni lukk vabaneb.  
    C. OpenTofu liidab mõlemad muudatused kokku.

    ??? success "Vastus"

        B. Lukk lubab state'i korraga muuta ühel. Teine saab vea `Error acquiring the state lock`.

Praktikumis viid osas 5 oma masina state'i S3-sse.

## 3. Terragrunt: üks seadistus, mitu keskkonda

Klastril on kaks keskkonda, staging ja tootmine, ning eraldi alus konveieri rolliga. Iga osa vajab oma state'i. Ilma lisatööriistata kirjutatakse igasse kausta oma `backend`-plokk ja bucketi nimi kopeeritakse käsitsi. Kui uues kaustas jääb `key` muutmata, kirjutavad kaks keskkonda sama state'i üle.

**Terragrunt** käivitab OpenTofut nii, et state'i seaded on ühes failis `root.hcl` ([Terragrunti dokumentatsioon](https://terragrunt.gruntwork.io/docs/)). `key` arvutatakse kausta nimest, nii et iga kaust saab oma state'i.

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

4\. kohtumisel tegi `for_each` ühest plokist viis masinat. Terragrunt teeb sama keskkondadega: kood on **moodulis** ja kaust `live` ütleb, millist moodulit ja milliseid väärtusi keskkond kasutab.

```hcl title="k06-aws/live/klaster/terragrunt.hcl"
include "root" { path = find_in_parent_folders("root.hcl") }
terraform { source = "../../moodulid/klaster" }
inputs = { omanik = "<sinu-nimi>", image_tag = "k6" }
```

<figure markdown="span">
  ![root.hcl annab state'i seaded kaustadele live/alus, live/klaster ja live/klaster-prod. Need kasutavad mooduleid moodulid/alus ja moodulid/klaster](assets/k06_l_terragrunt.png)
  <figcaption>Joonis 6.2. Ühine fail, keskkonnad ja moodulid (Talvik, 2026).</figcaption>
</figure>

Käsk `terragrunt run --all apply` käivitab kõik kaustad. Kaust `live/klaster` ootab, kuni `live/alus` on valmis, sest see on kirjas ploki `dependencies` all.

??? question "Kontrolli ennast"

    Lisad kausta `live/klaster-prod`. Kuhu läheb selle state?

    A. Samasse faili, kus on `live/klaster` state.  
    B. Eraldi faili `klaster-prod/terraform.tfstate` samas bucketis.  
    C. Kohalikku kausta, sest `root.hcl` seda ei näe.

    ??? success "Vastus"

        B. `key` arvutatakse kausta nimest, nii et iga kaust saab oma state'i.

Praktikumis teed osas 5 failid `root.hcl` ja `live/klaster/terragrunt.hcl`.

## 4. Õigused ilma püsiva võtmeta

4\. kohtumisel oli Proxmoxi token keskkonnamuutujas, sest koodis oleks see jäänud Giti ajalukku. Token kehtis, kuni keegi selle kustutas. AWS-i püsiv võti on samasugune: kaks pikka sõnet, mis kehtivad igavesti ja annavad omaniku kõik õigused. Kui võti satub Giti, leiavad automaatsed skannerid selle kiiresti.

AWS-is saavad õigused kolm osapoolt ja ükski neist ei vaja püsivat võtit.

**Inimene** logib sisse käsuga `aws login` ja saab **ajutised volitused**, mis aeguvad mõne tunni pärast ([AWS CLI sisselogimise juhend](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)). 1.12.2026 katses olid pärast sisselogimist kaustas `~/.aws/` failid `config` ja `login`, faili `credentials` ei olnud.

**Masin** saab õigused **IAM-rollist**, mis on masina küljes. Klastri masinatel on roll poliitikaga `AmazonSSMManagedInstanceCore`. Selle kaudu avab **Session Manager** masinasse terminali ilma SSH-võtme ja avatud pordita ning iga sessioon jääb AWS-i logisse ([Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)).

**Konveier** saab ajutised volitused **OIDC** kaudu. GitHub annab tööle tõendi, kus on kirjas repositoorium ja haru. AWS kontrollib tõendit ja annab tunniks rolli volitused ([GitHubi OIDC AWS-iga](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)).

<figure markdown="span">
  ![Vasakul GitHub: push käivitab runneris töö, mis saab tõendi oma repositooriumi ja haru kohta. Paremal AWS-i konto: STS kontrollib OIDC provideri kaudu tõendi allkirja ja rolli k06-ci tingimust ning annab tunniks ajutised volitused. Nendega loeb tofu plan ressursse](assets/k06_l_oidc.png)
  <figcaption>Joonis 6.3. Kuidas konveier saab AWS-is ajutised volitused ilma võtmeta (Talvik, 2026).</figcaption>
</figure>

Roll lubab ainult seda, mida tööks vaja ([IAM-i soovitused](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)). Praktikumi konveieri roll ainult loeb, sest konveier teeb `plan`-i. Seepärast tohib rolli kasutada repositooriumi igalt harult:

```hcl title="k06-aws/moodulid/alus/main.tf"
Condition = {
  StringLike = { "token.actions.githubusercontent.com:sub" = "repo:${var.github_repo}:*" }
}
```

Rolli, mis teeb `apply`-d, tohib kasutada ainult harult `main`: `repo:<org>/<repo>:ref:refs/heads/main`.

Rakenduse paroole ei ole koodis ega state'is, sest serveri käivitusskript loob need klastris käsuga `openssl rand`.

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

Praktikumis logid osas 2 sisse käsuga `aws login` ja haldad osas 7 klastrit SSM-tunneli kaudu.

## 5. CI ja CD

Kui mitu inimest muudab sama koodi, tuleb nende muudatused kokku panna. Seda nimetatakse **integratsiooniks**. Kui muudatusi kogutakse nädalaid ja pannakse kokku korraga, võib viga olla ükskõik millises neist.

**Pidev integratsioon** (continuous integration, CI) tähendab, et iga muudatus ehitatakse ja kontrollitakse kohe pärast seda, kui see repositooriumisse jõuab. Kontroll käib alati sama käsuga ja puhtas keskkonnas, mitte arendaja arvutis ([Martin Fowler, Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)). Viga, mis leitakse kümne minuti pärast, puudutab ühte commit'i.

CI tulemus on **artefakt**: fail, mille ehitus tootis, Labori seisus image. **Pidev tarnimine** (continuous delivery) tähendab, et iga kontrollitud artefakt on valmis tootmisse minema ja otsuse teeb inimene. **Pidev paigaldus** (continuous deployment) jätab inimese otsuse ära. Mõlemat lühendatakse CD-ks. Kõiki automaatseid samme koos nimetatakse **konveieriks** (pipeline).

<figure markdown="span">
  ![CI ja CD ahel: commit, ehitus ja test Maveniga ning turvaskänn Trivyga, artefakt (WAR, image), paigaldus; all eelmiste kohtumiste tööriistad OpenTofu, Ansible ja Docker, mida paigaldus kasutab](../ci/assets/k05_ci_cd_ahel.svg)
  <figcaption>Joonis 6.4. CI toodab artefakti, CD paneb selle tööle (Talvik, 2026).</figcaption>
</figure>

Labori seisu image'id ehitab juba praegu konveier: GitHub Actions ehitab iga commit'i järel kolm image'it ja paneb need registrisse `ghcr.io/hkhk-tk/labori-seis-*`. Täna lisandub teine konveier, mis kontrollib OpenTofu koodi. 4. kohtumisel käivitasid `tofu fmt` ja `tofu validate` käsitsi. Nüüd käivituvad need iga push'i järel ise. CD on 7. kohtumise teema.

GitHub Actionsi **töövoog** on YAML-fail kaustas `.github/workflows/` ([GitHub Actionsi mõisted](https://docs.github.com/en/actions/get-started/understand-github-actions)). **Sündmus** (`on:`) ütleb, millal töövoog käivitub. **Töö** (`jobs:`) on sammude jada, mis töötab ühes masinas. **Runner** (`runs-on:`) on see masin, `ubuntu-latest` tähendab GitHubi uut virtuaalmasinat. **Samm** on kas käsk (`run:`) või valmis action (`uses:`).

??? note "Tabel 6.2. Ansible'i playbook ja GitHub Actionsi töövoog"

    | Ansible | GitHub Actions | Mida tähendab |
    |---|---|---|
    | playbook `site.yml` | töövoog `.github/workflows/k06-ci.yml` | YAML-fail, mis kirjeldab tööd |
    | käsk `ansible-playbook` | sündmus `on: push` | mis töö käivitab |
    | play | töö (`jobs.tofu`) | sammude rühm |
    | `hosts: web` | `runs-on: ubuntu-latest` | kus töö töötab |
    | moodul | action (`opentofu/setup-opentofu`) | valmis kirjutatud tegevus |
    | `shell:` | `run:` | suvaline käsk |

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

`fmt -check` ei muuda faile, vaid lõpetab veaga, kui vorming on vale. `init -backend=false` laadib alla provider'i ega puuduta state'i, nii et AWS-i volitusi pole vaja. `plan` vajaks pilves lugemisõigust ja saaks selle osas 4 kirjeldatud OIDC rolliga.

Tag'i, Maveni, turvaskänni, registry ja paigalduse kohta on pikem [GitHub Actionsi loeng](../ci/loeng.md) lisaülesannete all.

??? question "Kontrolli ennast"

    [Üks õpetus](https://dev.to/destinyobs/automating-cloud-deployments-aws-terraform-docker-and-cicd-3i1n) lõpetab töövoo käsuga, mille lõpus on `|| true`. Mis juhtub, kui see käsk ebaõnnestub?

    A. Töövoog läheb punaseks ja peatub.  
    B. Töövoog jääb roheliseks, kuigi käsk ebaõnnestus.  
    C. GitHub käivitab sammu uuesti.

    ??? success "Vastus"

        B. `|| true` peidab vea. Konveier peab vea korral peatuma, muidu ei tea keegi, et midagi kukkus.

Praktikumis teed osas 9 töövoo ja meelega vigase vormingu, mis läheb punaseks.

## 6. Masin kaob

5\. kohtumisel hoidis Deployment soovitud arvu pod'e töös ja readinessProbe ei saatnud päringuid pod'ile, mis polnud valmis. Pilves kaob masin ilma hoiatuseta: riistvara rike, hooldus või kustutamine.

Katses pani Kubernetes tootmise mõlemad `app01` pod'id samasse masinasse. Kui see masin kaob, on tootmine maas, kuni Kubernetes pod'id mujale tõstab. Vaikimisi ootab ta umbes 5 minutit.

<figure markdown="span">
  ![Vasakul kolm masinat, mõlemad app01 masinas 1, masin 1 kaob ja tootmine on maas. Paremal topologySpreadConstraints: app01 masinates 1 ja 2, masin 1 kaob ja tootmine vastab](assets/k06_l_rike.png)
  <figcaption>Joonis 6.5. Kaks koopiat aitavad ainult eri masinates (Talvik, 2026).</figcaption>
</figure>

Reegel `topologySpreadConstraints` paneb pod'id eri masinatesse:

```yaml title="k06-aws/moodulid/klaster/labseis.yaml.tftpl"
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    labelSelector: {matchLabels: {app: app01}}
```

Reegel `tolerationSeconds: 30` lühendab ooteaega: rikkis masinast tõstetakse pod'id mujale 30 sekundiga.

Service'i ees on AWS-i koormusjaotur. See küsib sama aadressi `/health` nagu readinessProbe ega saada päringuid masinale, mis ei vasta. Parandatud koodiga kustutati katses masin, kus oli üks `app01` pod. Tootmist kontrolliti iga 10 sekundi järel ja see vastas 30 kontrollist 27 korda. Kolm kontrolli ebaõnnestusid, kuni koormusjaotur lõpetas rikkis masinale päringute saatmise.

5\. kohtumise loengus oli üks lause ka livenessProbe kohta: kui see kontroll ebaõnnestub, käivitab kubelet konteineri uuesti. Katses oli livenessProbe alguses seotud aadressiga `/health`, mis kontrollib ka RabbitMQ-d. Kui RabbitMQ kadus, taaskäivitas Kubernetes rakendust uuesti ja uuesti, kuigi rakendus ise töötas. Seepärast kontrollib livenessProbe ainult seda, kas protsess vastab, ja `/health` jääb readinessProbe'ile.

??? question "Kontrolli ennast"

    Deployment'il on 2 pod'i. Mõlemad on samas masinas. See masin kaob. Mis juhtub?

    A. Tootmine töötab edasi, sest pod'e on kaks.  
    B. Tootmine on maas, kuni Kubernetes pod'id teise masinasse tõstab.  
    C. Kubernetes ei tee midagi, sest Deployment on olemas.

    ??? success "Vastus"

        B. Kaks pod'i samas masinas kaovad koos. Reegel `topologySpreadConstraints` paneb need eri masinatesse.

Praktikumis kustutad osas 8 masina, kus on tootmise pod'id, leiad Headlampist põhjuse ja parandad koodi.

## 7. Mis alles jääb

4\. kohtumisel kustutas `tofu destroy` kõik, mis oli kausta state'is, ning sildid `owner` ja `expires` aitasid leida masinaid, mida keegi ei tunne. Proxmoxis võttis unustatud masin ainult mälu. Pilves maksab iga ressurss iga tunni eest.

??? note "Tabel 6.3. Mis maksab Stockholmis umbes tunnis"

    | Ressurss | Hind | Märkus |
    |---|---:|---|
    | t3.small masin | ~2,2 senti | klastris on neli |
    | avalik IPv4-aadress | 0,5 senti | iga masin eraldi |
    | koormusjaotur | ~2,5 senti | lisaks liikluse tasu |
    | NAT gateway | ~4,6 senti | täna seda pole |
    | **klaster kokku** | **~13 senti** | ööpäevas umbes 3,2 eurot |

    Täpse hinna annab [AWS Pricing Calculator](https://calculator.aws/).

`terragrunt run --all destroy` kustutab kõik kaustad vastupidises järjekorras: kõigepealt klastri, siis aluse. Käsitsi loodud ressursse OpenTofu ei tea, sest neid pole state'is. Need leiab skript, mis vaatab üle kogu konto. 1.12.2026 katses lõppes koristusskript reaga `tasulisi jääke pole`. Alles jäi ainult state'i bucket, sest selles on järgmise korra state.

AWS-i provider paneb sildid kõigile ressurssidele korraga:

```hcl title="k06-aws/moodulid/klaster/main.tf"
provider "aws" {
  region = "eu-north-1"
  default_tags {
    tags = {
      Project   = "labseis"
      Owner     = var.omanik
      ManagedBy = "terragrunt"
    }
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

    | 4. ja 5. kohtumisel | Täna pilves |
    |---|---|
    | Proxmoxi provider, mall, `memory` | AWS-i provider, AMI, `instance_type`, `user_data` |
    | state control node'i kaustas | state S3-s, lukk, versioonid, Terragrunt |
    | Proxmoxi token keskkonnamuutujas | `aws login`, IAM-roll, OIDC, SSM ilma SSH-ta |
    | `fmt` ja `validate` käsitsi | CI: GitHub Actions kontrollib iga push'i |
    | readinessProbe ühes klastris | pod'id eri masinates, koormusjaotur, õige livenessProbe |
    | `destroy`, sildid `owner` ja `expires` | `run --all destroy`, `default_tags`, koristusskript |
