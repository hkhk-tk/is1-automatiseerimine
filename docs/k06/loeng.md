---
tags:
  - OpenTofu
  - Terragrunt
  - AWS
  - CI/CD
  - GitHub Actions
---

# Loeng: OpenTofu pilves ja CI/CD

4\. kohtumisel lõi OpenTofu Proxmoxi provider'iga masinad kooli laboris ja state oli control node'i kaustas. 5. kohtumisel hoidis Kubernetes Labori seisu rakendust töös. Täna jätkub OpenTofu teise provider'iga: taristu on pilves, seda muudab mitu inimest ja konveier ning see peab töötama ka siis, kui keegi ei vaata.

??? abstract "Õpiväljundid"

    Pärast loengut ja praktikumi oskad:

    - selgitada, mis OpenTofu koodis provider'i vahetusel muutub ja mis jääb samaks;
    - põhjendada, miks meeskonnas on state ühises hoidlas ja lukuga;
    - selgitada, kuidas üks kood teenindab mitut keskkonda;
    - selgitada, miks automaatika saab õigused ajutiselt ja ainult vajalikus ulatuses;
    - eristada pidevat integratsiooni, pidevat tarnimist ja pidevat paigaldust;
    - selgitada, miks koopiate arv ei taga rikkekindlust;
    - põhjendada, miks koristus on automaatika osa.

## 1. Sama OpenTofu, teine provider

4\. kohtumisel nägid, et OpenTofu ei klõpsa veebiliideses, vaid kasutab API-t. **Provider** on OpenTofu osa, mis tunneb ühe süsteemi API-t. Proxmoxi provider teab, kuidas kloonida malli. AWS-i provider teab, kuidas luua EC2 masin.

Töövoog jääb samaks: `init`, `plan`, `apply`, `destroy`. Samaks jäävad keel, muutujad ja state. Muutub see, millest masin koosneb.

=== "Proxmox, 4. kohtumine"

    ```hcl
    resource "proxmox_virtual_environment_vm" "web" {
      clone  { vm_id = 1116 }
      memory { dedicated = 2048 }
    }
    ```

=== "AWS, täna"

    ```hcl
    resource "aws_instance" "web" {
      ami           = data.aws_ssm_parameter.ubuntu.value
      instance_type = "t3.small"
    }
    ```

Proxmoxis on mall kindla numbriga. AWS-is on mall **AMI** (Amazon Machine Image) ja selle ID on igas regioonis ja pärast igat uuendust erinev, seepärast loeb kood selle AWS-ist. Mälu ja protsessori asemel valitakse **masina tüüp**, mis määrab mõlemad korraga.

Pilves lisandub kaks asja, mida Proxmoxis ei olnud. Igal ressursil on tunnihind. Masinal võib olla oma roll, millega see pääseb teistele teenustele ligi.

??? note "Tabel 6.1. Proxmox ja AWS OpenTofu koodis"

    | Mida kirjeldad | Proxmox | AWS |
    |---|---|---|
    | mall | malli number | AMI, loetakse AWS-ist |
    | protsessor ja mälu | eraldi väärtused | masina tüüp |
    | esimese käivituse seadistus | cloud-init draiv | `user_data` |
    | võrk ja tulemüür | sild, Proxmoxi tulemüür | VPC, alamvõrk, turvagrupp |
    | kelle õigustega OpenTofu töötab | API token | ajutised volitused |
    | masina õigused teistele teenustele | puuduvad | IAM-roll |

EC2 masina osad, IAM ja Session Manager on lähemalt Pilveteenuste kursuse [EC2 loengus](https://hkhk-pilv.github.io/pilveteenused/k01/loeng-ec2/).

??? question "Kontrolli ennast"

    Proxmoxi koodis oli mälu eraldi väärtus. Mis vastab sellele AWS-is?

    A. `user_data`  
    B. masina tüüp  
    C. AMI

    ??? success "Vastus"

        B. AWS-is ei valita mälu eraldi. Masina tüüp määrab protsessori ja mälu korraga.

## 2. State ühises hoidlas

4\. kohtumisel nägid, miks state Giti ei lähe: selles on saladused lihttekstina ja kahe haru state'i ei saa kokku liita. Seal oli ka lause, et meeskonnas hoitakse state'i ühises hoidlas koos lukuga.

Ühine hoidla ehk **remote backend** lahendab kolm probleemi. Kõik inimesed ja konveier loevad sama state'i. State ei kao koos ühe arvutiga. Hoidla säilitab vanad versioonid, nii et katkise state'i asemel saab võtta eelmise. AWS-is on selline hoidla S3 bucket.

**Lukk** lahendab neljanda probleemi: kaks samaaegset muudatust. Enne muutmist võtab OpenTofu luku. Kui keegi teine proovib samal ajal muuta, saab ta vea ja ootab. Alates OpenTofu 1.10-st on lukk S3-s endas ja eraldi andmebaasi pole vaja ([OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/)).

<figure markdown="span">
  ![Viis veergu: apply, teine apply, lukufail, state ja AWS. Apply loob lukufaili, loeb state'i, muudab ressursse, kirjutab uue state'i ja kustutab lukufaili. Teine apply saab vea, sest lukk on võetud](assets/k06_l_state.png)
  <figcaption>Joonis 6.1. Apply sammud, kui state ja lukk on ühises hoidlas (Talvik, 2026).</figcaption>
</figure>

Hoidla vahetamisel kordub see, mida nägid 4. kohtumisel uues kaustas: uus state on tühi ja plaan tahab kõik uuesti luua. Proxmoxis takistas seda `vm_id` konflikt. AWS-is konflikti ei ole ja teine komplekt ressursse maksab samuti. Seepärast viiakse vana state üle enne esimest `apply`-d.

??? question "Kontrolli ennast"

    State on ühises hoidlas lukuga. Inimene A teeb `apply`. Samal ajal käivitab inimene B `apply` sama koodiga. Mis juhtub?

    A. Mõlemad muudatused tehakse ja viimane jääb kehtima.  
    B. B saab vea ja ootab, kuni lukk vabaneb.  
    C. OpenTofu liidab mõlemad muudatused kokku.

    ??? success "Vastus"

        B. Lukk lubab state'i korraga muuta ühel.

## 3. Üks kood, mitu keskkonda

Ettevõttes on sama rakendus mitmes keskkonnas: staging muudatuste proovimiseks ja tootmine kasutajatele. Keskkonnad peavad olema ühesugused, muidu ei näita staging'u proov midagi. Erinevad on ainult väärtused, näiteks masinate arv.

4\. kohtumisel tegi `for_each` ühest plokist viis masinat. Sama põhimõte kehtib keskkondade kohta: kood on ühes kohas **moodulina** ja iga keskkond annab sellele oma väärtused. Igal keskkonnal on oma state, et ühe keskkonna muudatus ei puudutaks teist.

Ilma lisatööriistata kopeeritakse state'i seaded igasse keskkonda käsitsi. Kui ühes koopias jääb state'i asukoht muutmata, kirjutavad kaks keskkonda sama state'i üle. **Terragrunt** hoiab state'i seaded ühes failis ja arvutab iga keskkonna state'i asukoha kausta nimest ([Terragrunti dokumentatsioon](https://terragrunt.gruntwork.io/docs/)).

<figure markdown="span">
  ![root.hcl annab state'i seaded kaustadele live/alus, live/klaster ja live/klaster-prod. Kaustades on väärtused, kood on moodulites moodulid/alus ja moodulid/klaster](assets/k06_l_terragrunt.png)
  <figcaption>Joonis 6.2. Ühine seadistus, keskkonnad ja moodulid (Talvik, 2026).</figcaption>
</figure>

??? question "Kontrolli ennast"

    Lisad uue keskkonna `klaster-prod`. Mida pead muutma moodulis?

    A. Moodul kopeeritakse ja kohandatakse uue keskkonna jaoks.  
    B. Moodulit ei muudeta, uus keskkond annab ainult oma väärtused.  
    C. Moodulisse lisatakse uue keskkonna state'i asukoht.

    ??? success "Vastus"

        B. Moodul ei tea, millises keskkonnas teda kasutatakse. State'i asukoha arvutab Terragrunt.

## 4. Õigused ilma püsiva võtmeta

4\. kohtumisel oli Proxmoxi token keskkonnamuutujas, sest koodis oleks see jäänud Giti ajalukku. Token kehtis, kuni keegi selle kustutas. AWS-i püsiv võti on samasugune: kehtib igavesti ja annab omaniku kõik õigused. Kui võti satub Giti, leiavad automaatsed skannerid selle kiiresti.

Turvalisem põhimõte on **ajutised volitused**: õigused antakse tööks ja need aeguvad mõne tunni pärast ise. Varastatud ajutisest volitusest on kasu ainult lühikest aega.

Teine põhimõte on **vähimad õigused**: igaüks saab ainult need õigused, mida tema töö vajab ([IAM-i soovitused](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)). Konveier, mis ainult kontrollib, saab lugemisõiguse. Konveier, mis muudab tootmist, töötab ainult harust `main`.

AWS-is saavad ajutised volitused kolm osapoolt:

- **inimene** logib sisse brauseri kaudu käsuga `aws login`;
- **masin** saab need IAM-rollist, mis on masina küljes;
- **konveier** saab need OIDC kaudu: GitHub tõendab, millisest repositooriumist ja harust töö tuleb.

<figure markdown="span">
  ![GitHub Actionsi töö saadab tõendi AWS STS-ile, STS kontrollib rolli k06-ci tingimust ja annab tunniks ajutised volitused. Repositooriumis ega seadetes ei ole ühtegi võtit](assets/k06_l_oidc.png)
  <figcaption>Joonis 6.3. Kuidas konveier saab ajutised volitused ilma võtmeta (Talvik, 2026).</figcaption>
</figure>

Sama põhimõte kehtib masinate halduse kohta. SSH-võtme ja avatud pordi asemel avab **Session Manager** terminali rolli õigustega ja iga sessioon jääb logisse ([Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)). Azure'is ja Google Cloudis on samad põhimõtted teiste nimedega.

??? question "Kontrolli ennast"

    Arendaja kirjutab oma AWS-i püsiva võtme töövoofaili, et konveier saaks masinaid luua. Mis on kõige suurem oht?

    A. Võti aegub tunni pärast ja töö kukub läbi.  
    B. Võti on Gitis, kehtib igavesti ja sellel on arendaja kõik õigused.  
    C. Konveier ei loe keskkonnamuutujaid.

    ??? success "Vastus"

        B. Võti jääb Giti ajalukku ka pärast kustutamist. Õige on roll ainult vajalike õigustega, mida tohib kasutada ainult see repositoorium.

## 5. CI ja CD

Kui mitu inimest muudab sama koodi, tuleb nende muudatused kokku panna. Seda nimetatakse **integratsiooniks**. Kui muudatusi kogutakse nädalaid ja pannakse kokku korraga, võib viga olla ükskõik millises neist.

**Pidev integratsioon** (continuous integration, CI) tähendab, et iga muudatus ehitatakse ja kontrollitakse kohe pärast seda, kui see repositooriumisse jõuab. Kontroll käib alati samamoodi ja puhtas keskkonnas, mitte arendaja arvutis ([Martin Fowler, Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)). Viga, mis leitakse kümne minuti pärast, puudutab ühte commit'i.

CI tulemus on **artefakt**: fail, mille ehitus tootis, näiteks image. **Pidev tarnimine** (continuous delivery) tähendab, et iga kontrollitud artefakt on valmis tootmisse minema ja otsuse teeb inimene. **Pidev paigaldus** (continuous deployment) jätab inimese otsuse ära. Mõlemat lühendatakse CD-ks. Kõiki automaatseid samme koos nimetatakse **konveieriks** (pipeline).

<figure markdown="span">
  ![CI ja CD ahel: commit, ehitus ja test Maveniga ning turvaskänn Trivyga, artefakt (WAR, image), paigaldus; all eelmiste kohtumiste tööriistad OpenTofu, Ansible ja Docker, mida paigaldus kasutab](../ci/assets/k05_ci_cd_ahel.svg)
  <figcaption>Joonis 6.4. CI toodab artefakti, CD paneb selle tööle (Talvik, 2026).</figcaption>
</figure>

Taristu kood läbib sama ahela. 4. kohtumisel käivitasid vormingu ja süntaksi kontrolli käsitsi. CI käivitab need iga push'i järel ja peatab konveieri esimese vea juures. Konveier, mis vea korral jätkab, on ohtlikum kui konveier puudumine, sest roheline tulemus valetab.

GitHubis teeb seda **GitHub Actions**. Töövoog on YAML-fail repositooriumis, nii et ka konveier on kood. Kui oled kirjutanud Ansible'i playbook'i, on ülesehitus tuttav.

??? note "Tabel 6.2. Ansible'i playbook ja GitHub Actionsi töövoog"

    | Ansible | GitHub Actions | Mida tähendab |
    |---|---|---|
    | playbook | töövoog `.github/workflows/*.yml` | YAML-fail, mis kirjeldab tööd |
    | käsk `ansible-playbook` | sündmus `on: push` | mis töö käivitab |
    | play | töö (`jobs`) | sammude rühm |
    | `hosts: web` | runner (`runs-on`) | kus töö töötab |
    | moodul | action (`uses`) | valmis kirjutatud tegevus |
    | `shell:` | `run:` | suvaline käsk |

Konveier ise vajab õigusi: registrisse, pilve, tootmisserverisse. Seepärast kehtib konveierile sama mis osas 4: ajutised volitused ja vähimad õigused. GitHub Actionsi pikem loeng on [lisaülesannete all](../ci/loeng.md). CD on 7. kohtumise teema.

??? question "Kontrolli ennast"

    Pank nõuab, et iga tootmismuudatuse kinnitab inimene. Kumb sobib?

    A. Pidev tarnimine.  
    B. Pidev paigaldus.  
    C. Kumbki, sest CI kontrollib nagunii.

    ??? success "Vastus"

        A. Pidevas tarnimises on artefakt valmis, aga tootmisse viimise otsustab inimene.

## 6. Masin kaob

5\. kohtumisel hoidis Deployment soovitud arvu pod'e töös ja readinessProbe ei saatnud päringuid pod'ile, mis polnud valmis. Pilves kaob masin ilma hoiatuseta: riistvara rike, hooldus või kustutamine.

**Tõrkevaldkond** on osa süsteemist, mis läheb korraga rikki: masin, andmekeskus, regioon. **Rikkekindlus** tähendab, et ühe tõrkevaldkonna kadumisel teenus töötab edasi. Koopiate arv seda ei taga: kaks koopiat samas masinas kaovad koos.

<figure markdown="span">
  ![Vasakul ilma reeglita: mõlemad app01 masinas 1, masin 1 kaob ja tootmine on maas. Paremal topologySpreadConstraints: app01 masinates 1 ja 2, masin 1 kaob ja masin 2 vastab](assets/k06_l_rike.png)
  <figcaption>Joonis 6.5. Kaks koopiat aitavad ainult eri masinates (Talvik, 2026).</figcaption>
</figure>

Kubernetes ei paiguta koopiaid iseenesest eri masinatesse. Seda tuleb öelda reegliga, mis jagab pod'id masinate vahel. Pilve koormusjaotur kontrollib samuti, kas masin vastab, ega saada päringuid masinale, mis ei vasta.

Ka kontroll võib teha kahju. 5. kohtumisel oli lause livenessProbe kohta: kui see ebaõnnestub, käivitatakse konteiner uuesti. Kui livenessProbe kontrollib ka teisi teenuseid, käivitab Kubernetes terve rakenduse uuesti iga kord, kui mõni neist kaob. Seepärast kontrollib livenessProbe ainult rakendust ennast ja sõltuvusi kontrollib readinessProbe.

??? question "Kontrolli ennast"

    Deployment'il on 2 pod'i. Mõlemad on samas masinas. See masin kaob. Mis juhtub?

    A. Tootmine töötab edasi, sest pod'e on kaks.  
    B. Tootmine on maas, kuni Kubernetes pod'id teise masinasse tõstab.  
    C. Kubernetes ei tee midagi, sest Deployment on olemas.

    ??? success "Vastus"

        B. Kaks pod'i samas masinas kaovad koos.

## 7. Mis alles jääb

4\. kohtumisel kustutas `tofu destroy` kõik, mis oli state'is, ning sildid `owner` ja `expires` aitasid leida masinaid, mida keegi ei tunne. Proxmoxis võttis unustatud masin ainult mälu. Pilves maksab iga ressurss iga tunni eest, ka siis, kui seda keegi ei kasuta.

Seepärast on koristus automaatika osa. Mida kood lõi, selle kood kustutab. Käsitsi loodud ressursse OpenTofu ei tea, sest neid pole state'is. Need leiab ainult kontroll, mis vaatab üle kogu konto.

Sildid näitavad, kelle ressurss see on ja kas seda hallatakse koodiga. AWS-i provider lisab sildid kõigile ressurssidele korraga, nii et ükski ei jää ilma.

??? note "Tabel 6.3. Mis maksab Stockholmis umbes tunnis"

    | Ressurss | Hind | Märkus |
    |---|---:|---|
    | t3.small masin | ~2,2 senti | klastris on neli |
    | avalik IPv4-aadress | 0,5 senti | iga masin eraldi |
    | koormusjaotur | ~2,5 senti | lisaks liikluse tasu |
    | NAT gateway | ~4,6 senti | täna seda pole |
    | **klaster kokku** | **~13 senti** | ööpäevas umbes 3,2 eurot |

    Täpse hinna annab [AWS Pricing Calculator](https://calculator.aws/).

??? question "Kontrolli ennast"

    Testi ajal loodi konsoolis käsitsi NAT gateway. Pärast tööd tehti `destroy` ja see lõppes veata. Mis jäi alles?

    A. Mitte midagi, `destroy` kustutab kõik.  
    B. NAT gateway, sest seda pole state'is.  
    C. Ainult state'i hoidla.

    ??? success "Vastus"

        B. OpenTofu kustutab ainult seda, mis on state'is. NAT gateway maksab umbes 33 eurot kuus.

??? abstract "Kokkuvõte"

    | 4. ja 5. kohtumisel | Täna pilves |
    |---|---|
    | Proxmoxi provider | AWS-i provider: AMI, masina tüüp, roll |
    | state control node'i kaustas | state ühises hoidlas, lukk, versioonid |
    | `for_each` ühes kaustas | moodul ja keskkonnad, Terragrunt |
    | API token keskkonnamuutujas | ajutised volitused, vähimad õigused, OIDC |
    | kontroll käsitsi | CI: iga push kontrollitakse |
    | readinessProbe | koopiad eri masinates, livenessProbe ainult rakendusele |
    | `destroy`, sildid | koristus kogu kontol, sildid igal ressursil |
