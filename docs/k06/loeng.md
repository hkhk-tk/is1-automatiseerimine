---
tags:
  - OpenTofu
  - Pilv
  - GitHub Actions
---

# Loeng: sama kood igas keskkonnas ja automaatne kontroll

4\. kohtumisel lõi OpenTofu virtuaalmasinad kooli Proxmoxis. Täna kasutad sama koodi ja sama töökäiku teises keskkonnas, AWS-i pilves. Näed, mis vahetub ja mis jääb samaks. Teises osas paned GitHubi koodi iga muudatuse järel ise kontrollima.

AWS ja GitHub on tänased näited. Sama mõte kehtib Azure'i, Google Cloudi, VMware'i ja GitLabi kohta.

??? abstract "Õpiväljundid"

    Pärast loengut ja praktikumi oskad:

    - selgitada, mida annab see, et sama kood töötab eri platvormidel, ja mis provideri vahetusel muutub;
    - selgitada, miks koodiga loodud taristut saab korrata ja jääkideta kustutada, aga käsitsi loodut mitte;
    - selgitada, miks masin peab olema pärast loomist kohe valmis, ilma et keegi sinna sisse logiks;
    - selgitada, kuidas automaatika saab õigused ilma püsiva võtmeta;
    - selgitada, miks koristus on pilves automaatika osa;
    - selgitada, mida annab automaatne kontroll iga muudatuse järel, ja nimetada töövoo osad.

## 1. Üks kood, mitu platvormi

**Mis see on.** OpenTofu ei tea ise midagi Proxmoxist ega AWS-ist. Platvormiga räägib **provider**, mis tõlgib koodi ressursid selle platvormi API päringuteks. 4. kohtumisel oli provider `bpg/proxmox`, täna on `hashicorp/aws`. Keel, töökäik `init → plan → apply → destroy` ja state jäävad samaks.

**Mis oli enne.** Igal platvormil oli oma tööriist: Proxmoxi veebiliides, VMware'i PowerCLI skriptid, AWS-i konsool. Iga tööriista jaoks oli vaja eraldi oskust ja iga platvormi seadistus oli eri kujul kirjas, kui üldse.

**Mis on praegu.** Provider on olemas peaaegu igale platvormile, millel on API: pilved, virtualiseerimine, DNS, tulemüürid ja ka GitHub ise. Need on [OpenTofu registris](https://search.opentofu.org/providers). Ühe oskusega saad hallata mitut keskkonda ja muudatust saab enne käivitamist üle vaadata.

**Kuhu see läheb.** Ettevõttes on tavaliselt oma serveriruum ja üks või mitu pilve korraga. Sama kood ja sama konveier haldavad neid kõiki ning platvormi vahetamine ei tähenda uue tööriista õppimist.

<figure markdown="span">
  ![Control'is on main.tf ja käsk tofu apply, mis saadab API kaudu AWS-i regiooni eu-north-1 security groupi ja EC2 masina; masina user_data paigaldab nginxi ja lehe Tere pilvest. Masin kulutab krediiti umbes 2 senti tunnis, kuni töötab; tofu destroy peatab kulu](assets/k06_aws_tofu.svg)
  <figcaption>Joonis 6.1. Sama töökäik mis 4. kohtumisel, ainult provider saadab päringud AWS-i (Talvik, 2026).</figcaption>
</figure>

Võrdle 4. kohtumise koodi tänasega:

| | 4. kohtumine, Proxmox | 6. kohtumine, AWS |
|---|---|---|
| provider | `bpg/proxmox` | `hashicorp/aws` |
| kuhu ühendub | `PROXMOX_VE_ENDPOINT` ja token | `region` ja sisselogimise profiil |
| mall | `data "proxmox_virtual_environment_vms"` | `data "aws_ssm_parameter"` (Ubuntu AMI) |
| masin | `resource "proxmox_virtual_environment_vm"` | `resource "aws_instance"` |
| masina esimene käivitus | cloud-init | `user_data`, mida käivitab sama cloud-init |
| töökäik | `init`, `plan`, `apply`, `destroy` | sama |

*Tabel 6.1. Mis provideri vahetusel muutub.*

**Ressurss** (`resource`) on asi, mille OpenTofu loob ja kustutab. **Andmeallikas** (`data`) loeb platvormilt olemasolevat infot, näiteks uusima Ubuntu malli numbri, ja midagi ei loo. Seepärast ei ole AMI number koodis kirjas: see vananeb ja on igas regioonis eri.

Ühes koodis võib olla mitu providerit korraga. Näiteks loob `hashicorp/aws` masina ja `hashicorp/local` kirjutab selle IP-aadressi Ansible'i inventory faili, nagu tegid 4. kohtumisel. Sama koodiga saab luua masina, panna DNS-kirje ja käivitada konteineri: iga osa jaoks on oma provider, töökäik on üks.

??? question "Leia viga: näide internetist"

    [Üks Terraformi õpetus](https://faun.pub/deploying-a-docker-image-to-an-ecs-cluster-using-terraform-8aa86e91eeaa) paneb Dockeri konteineri AWS-i konteineriteenusesse ECS. Koodis on kaks providerit:

    ```hcl
    provider "aws" {
      region  = "us-east-1"
      profile = "default"
    }
    provider "docker" {}

    resource "aws_subnet" "public_subnet_1" {
      availability_zone = "us-east-1a"
    }
    resource "aws_subnet" "public_subnet_2" {
      availability_zone = "us-east-1a"
    }
    resource "docker_image" "centos" {
      name = "centos:latest"
    }
    ```

    Koodis on vähemalt kolm viga. Leia need.

    ??? success "Vastus"

        - **Kaks alamvõrku on samas käideldavustsoonis** `us-east-1a`. Kahe alamvõrgu mõte on, et rakendus töötab ka ühe andmekeskuse rikke ajal. Selleks peavad need olema eri tsoonides.
        - **`centos:latest`**: silt `latest` muutub ajas ja CentOS Linuxi tugi on lõppenud. Kasuta kindlat versiooni, nagu 3. kohtumisel.
        - **`docker_image` laadib image'i sinu masinasse**, mitte AWS-i. ECS võtab image'i registry'st, näiteks AWS-i ECR-ist, nii et see ressurss ei aita konteinerit pilves käivitada.
        - **Regioon on Ameerikas** ja profiil on koodi kirjutatud. Profiili nimi kuulub keskkonnamuutujasse `AWS_PROFILE`, sest igaühel on see eri.

??? info "AWS-i mõisted, mida praktikum kasutab"

    | Mõiste | Mis see on | Vaste kooli laboris |
    |---|---|---|
    | regioon | andmekeskuste rühm ühes linnas, kursusel `eu-north-1` (Stockholm) | Proxmoxi klaster |
    | **EC2** | virtuaalmasinate teenus, üks masin on *instance* | Proxmoxi VM |
    | **AMI** | operatsioonisüsteemi mall | Proxmoxi mall |
    | instance type | masina suurus, näiteks `t3.micro` (2 vCPU, 1 GB) | CPU ja mälu seadistus |
    | **security group** | masina tulemüür, vaikimisi on kõik sissetulev keelatud | `ufw` masinas |
    | võtmepaar | avalik SSH-võti, mille AWS paneb masinasse | cloud-init `ssh_keys` |

    Regiooni ressursid on eraldi: Stockholmis loodud masinat Frankfurdi regioonis ei näe. Kõik teenused: [AWS-i ülevaade](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html).

??? question "Kontrolli ennast"

    Ettevõte kolib ühe rakenduse Proxmoxist AWS-i. Mida peab OpenTofu koodis muutma?

    - A. Kogu koodi, sest AWS-il on oma keel.
    - B. Provideri ja ressursside tüübid, töökäik jääb samaks.
    - C. Mitte midagi, OpenTofu leiab platvormi ise.

    ??? success "Vastus"

        B. Keel ja töökäik on samad, aga iga platvormi ressursil on oma nimi ja argumendid, sest platvormid on erinevad.

## 2. Kood mäletab, mida ta lõi

Masina saab luua ka AWS-i käsurea tööriistaga: `aws ec2 run-instances`. Käsk teeb ühe toimingu ega tea, mis kontol juba olemas on. Kui käivitad sama käsu teist korda, tekib teine masin. Masina ID pead ise üles kirjutama, sest ilma selleta ei saa masinat kustutada.

OpenTofu kirjeldab **soovitud olekut** ja hoiab state'is meeles, mida ta lõi. Teine `apply` võrdleb koodi state'i ja tegeliku olukorraga ning ütleb `No changes`. Kood on **idempotentne**: korduv käivitus ei muuda midagi, kui muuta pole vaja.

OpenTofu teab ka, mis millest sõltub. Masina koodis on viide `aws_security_group.web.id`, seega luuakse kõigepealt tulemüür ja siis masin. `destroy` kustutab vastupidises järjekorras. Käsitsi pead järjekorda ise teadma. Kui proovid kustutada tulemüüri, mida masin veel kasutab, vastab AWS veaga `DependencyViolation`.

| | Käsk (`aws` CLI) | Kood (OpenTofu) |
|---|---|---|
| teine käivitus | teeb teise masina | `No changes` |
| mis on loodud | pead ise meeles pidama | state'is kirjas |
| järjekord | pead ise teadma | viidetest |
| kustutamine | iga ressurss eraldi, õiges järjekorras | üks `destroy` |

*Tabel 6.2. Mida annab kood käskude ees.*

??? question "Kontrolli ennast"

    Käivitasid skripti, milles on `aws ec2 run-instances`, kaks korda. Mitu masinat töötab?

    - A. Üks, AWS tunneb sama käsu ära.
    - B. Kaks, iga käsk teeb uue masina.
    - C. Null, teine käsk kustutab esimese.

    ??? success "Vastus"

        B. Käsk ei võrdle midagi, see ainult teeb. Võrdlemine on OpenTofu töö.

## 3. Masin on kohe valmis

Kui masin on loodud, peab see kohe tööd tegema. Keegi ei logi sisse ega paigalda käsitsi pakette, sest siis oleks iga masin natuke erinev. 4. kohtumisel pani cloud-init masinasse kasutaja ja võtme. AWS-is annab sama võimaluse **`user_data`**: skript, mille masin käivitab esimesel käivitusel.

Praktikumis paigaldab `user_data` nginxi ja kirjutab lehe „Tere pilvest!“. Kui `apply` on lõppenud ja masin käivitunud, vastab leht ilma ühegi käsitsi sammuta.

`user_data` käivitub ainult esimesel käivitusel. Kui skripti muudad, ei tee töötav masin seda uuesti. Seepärast ütleb `user_data_replace_on_change = true`, et muudatuse korral tehakse uus masin. Masinat ei parandata, see asendatakse. Sama mõtet nägid 3. kohtumisel konteineritega ja 5. kohtumisel pod'idega.

## 4. Automaatika õigused ilma püsiva võtmeta

OpenTofu, skript või konveier vajab platvormil õigusi. Lihtsaim on anda neile **püsiv võti** (AWS-is *access key*): kaks pikka sõnet, mis kehtivad, kuni keegi need kustutab. Kui selline võti satub Giti, leiavad automaatsed otsijad selle minutitega ja kasutavad sinu kontot. Enamik pilve turvaintsidente algab lekkinud võtmest või liiga avatud tulemüürist.

Seepärast antakse automaatikale **ajutine sessioon**, mis aegub ise:

- Inimene logib käsureal sisse brauseri kaudu: `aws login` annab mõneks tunniks kehtiva sessiooni ([AWS CLI sisselogimine](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)).
- Masin või konveier saab õigused **rolli** kaudu. Rollil pole parooli ega võtit, kasutaja saab sellelt ajutised võtmed. GitHub Actions tõendab AWS-ile **OIDC**-ga, mis repositooriumist töö tuleb, ja saab rolli sessiooni.
- Sama roll lubab masinasse siseneda ilma SSH-võtme ja avatud pordita 22: AWS-i **Session Manager** avab terminali rolli õigustega.

Koodis ei ole ühtegi võtit. Provider otsib volitusi kindlas järjekorras ja kasutab esimesi, mis leiab ([AWS-i provideri autentimine](https://search.opentofu.org/provider/hashicorp/aws/latest#authentication-and-configuration)). Praktikumis ütleb muutuja `AWS_PROFILE`, et volitused tulevad `aws login` sessioonist.

??? note "Tabel 6.3. Kust AWS-i provider volitused võtab"

    | Järjekord | Kust | Turvaline? |
    |---|---|---|
    | 1 | `access_key` ja `secret_key` plokis `provider "aws"` | ei: võti on koodis ja läheb Giti |
    | 2 | keskkonnamuutujad `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | ainult siis, kui võtmed on ajutised |
    | 3 | profiil failis `~/.aws/config`, nimi muutujast `AWS_PROFILE` | jah, kui profiil annab ajutised võtmed |
    | 4 | masina või GitHub Actionsi roll | jah: ajutised võtmed uuenevad ise |

**Vähimate õiguste põhimõte:** igal kasutajal ja programmil on ainult need õigused, mida ta oma tööks vajab. Kursusel töötad rolliga, millel on peaaegu kõik õigused, sest õpid. Tootmises on konveieril ainult nende teenuste õigused, mida see kasutab ([IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)). Konto omaniku (*root*) kontoga igapäevast tööd ei tehta.

Ettevõttes on sageli mitu AWS-i kontot ja palju töötajaid. Siis logitakse sisse ettevõtte kontoga (**SSO**, AWS-is IAM Identity Center) ja lahkunud töötaja konto suletakse ühes kohas.

??? question "Leia viga"

    Arendaja tahab, et GitHub Actions saaks EC2 masinaid luua. Ta teeb oma kasutajale püsiva võtme ja kirjutab selle töövoofaili:

    ```yaml
    env:
      AWS_ACCESS_KEY_ID: AKIA...
      AWS_SECRET_ACCESS_KEY: wJalr...
    ```

    Mis on valesti ja kuidas peaks?

    ??? success "Vastus"

        Võti on Gitis ja kõik, kes repositooriumi näevad, saavad selle. Võti kehtib, kuni see kustutatakse, ja sellel on arendaja kõik õigused. Õige on teha roll ainult EC2 õigustega ja lubada GitHub Actionsil seda rolli kasutada OIDC kaudu. Siis saab töövoog iga käivituse jaoks ajutise sessiooni.

## 5. Koristus on automaatika osa

Kooli laboris unustatud masin võtab ainult mälu. Pilves maksad iga tunni eest, mil ressurss on olemas, ka siis, kui seda ei kasutata. Unustatud masin töötab nädalaid ja arve kasvab vaikselt.

Seepärast on koristus automaatika osa, mitte töö lõpus meelde tulev samm:

- **Sildid.** `default_tags` paneb igale ressursile sildi `Project = "labseis"`. Sildi järgi leiab skript või inimene kõik üles.
- **`destroy`.** Mida kood lõi, selle kood kustutab. Käsitsi loodut OpenTofu ei tea.
- **Kontroll.** Skript `cloud/aws-leftovers.sh` otsib kontolt kõike, mis maksab, ka seda, mida kood ei loonud.
- **Häire.** Eelarvehäire saadab e-kirja, kui kulu ületab piiri. Häire ei peata midagi, see ainult teatab.

??? note "Tabel 6.4. Mis maksab ja kui palju"

    | Ressurss | Umbes tunnis | Märkus |
    |---|---:|---|
    | t3.micro masin | 1,1 senti | maksab ka siis, kui seda ei kasutata |
    | avalik IPv4-aadress | 0,5 senti | iga aadress eraldi |
    | NAT gateway | 4,6 senti ja andmed | kõige sagedasem üllatus arvel |
    | EKS klaster | 10 senti | ainult juhtimise osa, masinad lisaks |

    Hinnad on Stockholmi regioonis. Täpse hinna annab [AWS Pricing Calculator](https://calculator.aws/). Kursusel kasutad Free plani krediiti: [AWS-i konto juhend](aws-konto.md).

??? question "Leia viga: näide internetist"

    [Üks OpenTofu sissejuhatus](https://medium.com/@prayag-sangode/opentofu-e21206cedab7) loob EC2 masina nii:

    ```bash
    export AWS_ACCESS_KEY_ID="<replace-me>"
    export AWS_SECRET_ACCESS_KEY="<replace-me>"
    ```

    ```hcl
    provider "aws" {
      region = "us-east-1"
    }

    resource "aws_instance" "my_instance" {
      ami           = "ami-0261755bbcb8c4a84"   # Ubuntu 20 AMI ID (us-east-1)
      instance_type = "t2.micro"
    }
    ```

    Kood töötab. Mida peaksid muutma, enne kui seda oma kontol kasutad?

    ??? success "Vastus"

        - **Püsivad võtmed** keskkonnamuutujates jäävad shelli ajalukku ja kehtivad, kuni need kustutatakse. Kasuta `aws login`-it ja profiili.
        - **AMI number on koodis kirjas.** See kehtib ainult ühes regioonis ja vananeb. Võta AMI andmeallikaga.
        - **Silte pole.** Ilma siltideta on masinat hiljem raske leida ja koristada.
        - **Regioon** on Ameerikas. Euroopa andmete jaoks vali Euroopa regioon.

## 6. Iga muudatus kontrollitakse ise

**Mis see on.** **Pidev integreerimine** (CI, continuous integration) tähendab, et iga muudatus Gitis kontrollitakse automaatselt kohe pärast push'i. Viga leitakse enne, kui keegi koodi käivitab, ja tulemust näeb kogu meeskond. Tänane näide on **GitHub Actions**: kontrolli kirjeldab **töövoofail** kaustas `.github/workflows/` ja GitHub käivitab selle oma masinas.

**Mis oli enne.** Kontrollid tegi oma server, kõige sagedamini Jenkins. Selle paigaldas ja hoidis töös administraator: uuendused, pluginad ja kettaruum. Paljudes meeskondades kontrolliti koodi ainult siis, kui keegi selle meelde tuletas.

**Mis on praegu.** CI on koodihoidla osa. GitHub Actions avati kõigile 2019. aastal ja GitLabis on sama asi GitLab CI. Serverit pole vaja hallata: iga töö saab uue puhta virtuaalmasina ja kaob pärast tööd. Tasuta paketis on igas kuus kindel arv minuteid. Oma masinas saab käivitada ka oma runneri.

**Kuhu see läheb.** Sama töövoog, mis koodi kontrollib, viib muudatuse ka serverisse või pilve (CD, pidev tarne). Pilve sisselogimiseks ei hoita püsivaid võtmeid, vaid kasutatakse OIDC-d nagu 4. osas. 7. kohtumisel teed konveieri, mis seadistab web01.

<figure markdown="span">
  ![Git push kausta k06-aws käivitab GitHubi runneris kolm tööd järjest: nali (Chuck Norris), tofu (fmt ja validate) ja teata, mis töötab alati. Teata saadab Discordi kas nalja või hoiatuse. needs: üks töö ootab teist, igaüks oma masinas](assets/k06_actions.svg)
  <figcaption>Joonis 6.2. Praktikumi töövoos on kolm tööd, `needs` paneb need järjest (Talvik, 2026).</figcaption>
</figure>

Töövoo osad:

- **Sündmus** (`on:`) ütleb, millal töövoog käivitub, näiteks `push`. Võti `paths` piirab käivitust: töövoog käivitub ainult siis, kui muutus kindel kaust.
- **Töö** (`jobs:`) käivitub oma masinas. Tööd käivituvad vaikimisi korraga. Võti `needs` paneb töö ootama, kuni eelmine on valmis.
- **Samm** (`steps:`) on üks käsk (`run:`) või valmis tegevus (`uses:`). Näiteks `actions/checkout` toob repositooriumi koodi runnerisse.
- **Runner** on masin, kus töö käivitub. GitHubi runneris on operatsioonisüsteem ja levinud tööriistad, sinu koodi seal pole enne, kui `checkout` selle toob.
- **Saladus** (secret) hoitakse repositooriumi seadetes ja töövoog loeb seda kujul `${{ secrets.NIMI }}`. Logis näitab GitHub saladuse asemel `***`.

CI ei ole ainult koodi kontroll. Sama töövoog võib ehitada Dockeri image'i ja panna selle registry'sse, mida tegid 3. kohtumisel käsitsi käskudega `docker build` ja `docker push`. Pilvedel on selleks oma teenused, näiteks [AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html) ja registry ECR. Teenus on teine, mõte sama: push käivitab töö, töö teeb sammud ja tulemus on kõigile näha.

OpenTofu koodi kontrollimiseks ei ole AWS-i vaja. `tofu fmt -check` kontrollib vormingut ja `tofu validate` süntaksit ning viiteid. Kumbki ei loo ega küsi AWS-ilt midagi, seega runner ei vaja AWS-i võtmeid.

??? question "Leia viga: terve konveier internetist"

    [Üks õpetus](https://dev.to/destinyobs/automating-cloud-deployments-aws-terraform-docker-and-cicd-3i1n) paneb kokku kõik, mida kursusel tegid. Terraform loob EC2 masina. GitHub Actions ehitab iga push'i järel Dockeri image'id, viib need Docker Hubi ja logib SSH-ga masinasse, kus käivitab uued konteinerid. Push muudab rakendust pilves ise, see on CI/CD.

    Õpetuses on need valikud:

    - tulemüür lubab pordid 22, 8000, 5173 ja 5432 kogu internetile (`0.0.0.0/0`);
    - kõik image'id on sildiga `latest`, ka `postgres:latest`;
    - andmebaasi parool on `docker run` käsureal;
    - deploy kustutab Postgresi konteineri, millel pole volume'it;
    - töövoo lõpus on `docker system prune -af` ja vigade peitmiseks `|| true`.

    Mis neist on ohtlik ja kuidas teeksid ise?

    ??? success "Vastus"

        - **Pordid:** andmebaas ei tohi internetist paista ja SSH ainult oma aadressilt, nagu praktikumis. Väljapoole avatakse ainult veebiport.
        - **`latest`:** iga deploy võib tuua uue versiooni, mida keegi pole testinud. Kasuta kindlat versiooni või commit'i räsi.
        - **Parool käsureal** jääb protsesside loendisse ja logidesse. Parool kuulub saladusse või faili, mida Gitis pole.
        - **Volume'ita andmebaas:** konteineri kustutamisel kaovad kõik andmed. 3. kohtumisel hoidis andmeid volume.
        - **`|| true`:** viga ei peata konveierit ja punane tulemus näeb välja roheline. Konveier peab vea korral peatuma.

??? question "Kontrolli ennast"

    Töövoos on tööd `tofu` ja `teata`. Töö `teata` saadab tulemuse Discordi ja sellel on `needs: tofu`. Mis juhtub, kui `tofu` kukub?

    - A. `teata` käivitub ja saadab teate, et kood on katki.
    - B. `teata` jääb vahele ja Discordi teadet ei tule.
    - C. GitHub käivitab `tofu` uuesti.

    ??? success "Vastus"

        B. Töö, millel on `needs`, käivitub vaikimisi ainult siis, kui eelmine õnnestus. Et teade tuleks ka vea korral, lisatakse tööle `if: always()`. Praktikumis teed nii.

??? info "Loe juurde"

    - [GitHub Actionsi mõisted](https://docs.github.com/en/actions/get-started/understand-github-actions): sündmus, töövoog, töö, samm ja runner.
    - [HashiCorpi õpetus: infrastruktuur AWS-is](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-create): sama töökäik ametlikust allikast, käsk `terraform` on meil `tofu`.
    - [OpenTofu AWS provider](https://search.opentofu.org/provider/hashicorp/aws/latest): kõik ressursid ja nende argumendid.
    - [AWS-i Terraformi provideri head tavad](https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/introduction.html): state S3-s, moodulid ja Terraformi õigused.
    - [Jagatud vastutuse mudel](https://aws.amazon.com/compliance/shared-responsibility-model/): mille eest vastutab pilveteenuse pakkuja ja mille eest klient.

??? abstract "Kokkuvõte"

    | Põhimõte | Mida see annab | Kus nägid täna |
    |---|---|---|
    | provider | sama kood ja töökäik igal platvormil | `bpg/proxmox` → `hashicorp/aws` |
    | soovitud olek ja state | kordamine ilma topeltita, kustutamine jääkideta | teine `apply` ütleb `No changes` |
    | sõltuvused viidetest | õige järjekord ilma meelespidamiseta | `DependencyViolation` käsitsi, `destroy` koodiga |
    | masin on kohe valmis | ühesugused masinad, keegi ei logi sisse | `user_data` paneb lehe üles |
    | ajutised õigused | leke ei anna igavest ligipääsu | `aws login`, roll, OIDC |
    | koristus | pilves ei jää midagi maksma | sildid, `destroy`, `aws-leftovers.sh` |
    | CI | viga leitakse enne käivitamist | `fmt` ja `validate` iga push'i järel |
