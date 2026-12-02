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

Töövoog jääb samaks: kood, plaan, muudatus, kustutamine. Samaks jäävad keel, muutujad ja state. Muutub see, millest masin koosneb.

Proxmoxis on mall kindla numbriga. AWS-is on mall **AMI** (Amazon Machine Image) ja selle ID on igas regioonis ja pärast igat uuendust erinev, seepärast küsib kood selle AWS-ist. Mälu ja protsessori asemel valitakse **masina tüüp**, mis määrab mõlemad korraga.

Pilves lisandub kaks asja, mida Proxmoxis ei olnud. Igal ressursil on tunnihind. Masinal võib olla oma roll, millega see pääseb teistele teenustele ligi.

??? note "Tabel 6.1. Proxmox ja AWS OpenTofu koodis"

    | Mida kirjeldad | Proxmox | AWS |
    |---|---|---|
    | mall | malli number | AMI, loetakse AWS-ist |
    | protsessor ja mälu | eraldi väärtused | masina tüüp |
    | esimese käivituse seadistus | cloud-init | käivitusskript |
    | võrk ja tulemüür | sild, Proxmoxi tulemüür | VPC, alamvõrk, turvagrupp |
    | kelle õigustega OpenTofu töötab | API token | ajutised volitused |
    | masina õigused teistele teenustele | puuduvad | IAM-roll |

EC2 masina osad, IAM ja Session Manager on lähemalt Pilveteenuste kursuse [EC2 loengus](https://hkhk-pilv.github.io/pilveteenused/k01/loeng-ec2/).

??? question "Kontrolli ennast"

    Proxmoxi koodis oli mälu eraldi väärtus. Mis vastab sellele AWS-is?

    A. käivitusskript  
    B. masina tüüp  
    C. AMI

    ??? success "Vastus"

        B. AWS-is ei valita mälu eraldi. Masina tüüp määrab protsessori ja mälu korraga.

## 2. State ühises hoidlas

4\. kohtumisel nägid, miks state Giti ei lähe: selles on saladused lihttekstina ja kahe haru state'i ei saa kokku liita. Seal oli ka lause, et meeskonnas hoitakse state'i ühises hoidlas koos lukuga.

Ühine hoidla ehk **remote backend** lahendab kolm probleemi. Kõik inimesed ja konveier loevad sama state'i. State ei kao koos ühe arvutiga. Hoidla säilitab vanad versioonid, nii et katkise state'i asemel saab võtta eelmise. AWS-is on selline hoidla S3 bucket.

**Lukk** lahendab neljanda probleemi: kaks samaaegset muudatust. Enne muutmist võtab OpenTofu luku. Kui keegi teine proovib samal ajal muuta, saab ta vea ja ootab. Alates OpenTofu 1.10-st on lukk S3-s endas ja eraldi andmebaasi pole vaja ([OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/)).

<figure markdown="span">
  ![Inimene A, inimene B ja konveier kasutavad ühte ühist state'i lukuga. A muudab, teised ootavad. State kirjeldab taristut](assets/k06_t_state.png)
  <figcaption>Joonis 6.1. Kõik loevad sama state'i, korraga muudab üks (Talvik, 2026).</figcaption>
</figure>

Hoidla vahetamisel kordub see, mida nägid 4. kohtumisel uues kaustas: uus state on tühi ja plaan tahab kõik uuesti luua. Proxmoxis takistas seda VM-i numbri konflikt. AWS-is konflikti ei ole ja teine komplekt ressursse maksab samuti. Seepärast viiakse vana state üle enne esimest muudatust.

State'is on saladused, näiteks paroolid ja võtmed, mida ressursid kasutavad. S3 krüpteerib faili hoidlas, aga igaüks, kellel on bucketi lugemisõigus, näeb sisu. Alates versioonist 1.7 oskab OpenTofu state'i ise krüpteerida enne salvestamist ([state'i krüpteerimine](https://opentofu.org/docs/language/state/encryption/)). Siis on kõige tähtsam võti: ilma selleta ei saa state'i enam lugeda ega taastada.

??? question "Kontrolli ennast"

    State on ühises hoidlas lukuga. Inimene A muudab taristut. Samal ajal proovib inimene B sama koodiga muuta. Mis juhtub?

    A. Mõlemad muudatused tehakse ja viimane jääb kehtima.  
    B. B saab vea ja ootab, kuni lukk vabaneb.  
    C. OpenTofu liidab mõlemad muudatused kokku.

    ??? success "Vastus"

        B. Lukk lubab state'i korraga muuta ühel.

## 3. Üks kood, mitu keskkonda

Ettevõttes on sama rakendus mitmes keskkonnas: staging muudatuste proovimiseks ja tootmine kasutajatele. Keskkonnad peavad olema ühesugused, muidu ei näita staging'u proov midagi. Erinevad on ainult väärtused, näiteks masinate arv.

Twelve-Factor App nimetab kolm vahet, mis teevad keskkonnad erinevaks: aeg, inimesed ja tööriistad ([dev/prod parity](https://12factor.net/dev-prod-parity)). Ajavahe tekib, kui muudatus jõuab tootmisse nädalaid hiljem. Inimeste vahe tekib, kui arendaja kirjutab ja keegi teine paigaldab. Tööriistade vahe tekib, kui staging töötab teistsuguse andmebaasi või operatsioonisüsteemiga. CI/CD vähendab kahte esimest, ühine taristu kood kolmandat.

Arendus ja staging on meeskonna enda proovimiseks. Teised meeskonnad ja kasutajad kasutavad ainult tootmist, sest ainult see on stabiilne. Kui kaks meeskonda testivad teineteise arenduskeskkonna vastu, muutuvad korraga kaks asja ja vea põhjust ei leia keegi ([cyberkravmaga, keskkondade väärarusaam](https://cyberkravmaga.medium.com/the-prod-stag-dev-environments-misconception-e704fc0b6169)). Ettevõttes on keskkonnad sageli eraldi pilvekontodel, et arenduse viga ei ulatuks tootmiseni.

4\. kohtumisel tegi üks plokk viis masinat. Sama põhimõte kehtib keskkondade kohta: kood on ühes kohas **moodulina** ja iga keskkond annab sellele oma väärtused. Igal keskkonnal on oma state, et ühe keskkonna muudatus ei puudutaks teist.

Ilma lisatööriistata kopeeritakse state'i seaded igasse keskkonda käsitsi. Kui ühes koopias jääb state'i asukoht muutmata, kirjutavad kaks keskkonda sama state'i üle. **Terragrunt** hoiab state'i seaded ühes failis ja arvutab iga keskkonna state'i asukoha kausta nimest ([Terragrunti dokumentatsioon](https://terragrunt.gruntwork.io/docs/)).

<figure markdown="span">
  ![Üks kood, millest tehakse kolm keskkonda: arendus ühe masinaga, staging kahega ja tootmine neljaga. Igal keskkonnal on oma state](assets/k06_t_keskkonnad.png)
  <figcaption>Joonis 6.2. Üks kood, mitu keskkonda, igaühel oma state (Talvik, 2026).</figcaption>
</figure>

??? question "Kontrolli ennast"

    Lisad uue keskkonna. Mida pead muutma moodulis?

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

- **inimene** logib sisse brauseri kaudu;
- **masin** saab need IAM-rollist, mis on masina küljes;
- **konveier** saab need OIDC kaudu: GitHub tõendab, millisest repositooriumist ja harust töö tuleb.

<figure markdown="span">
  ![Kolm veergu. Inimene logib sisse ja saab ajutised volitused, millega OpenTofu loob ressursid. GitHub Actionsi töö saab IAM-rollist tunniks volitused ja plaan loeb pilve. Haldaja jõuab Session Manageri kaudu EC2 masinasse ilma SSH-ta](assets/k06_t_aws_oigused.png)
  <figcaption>Joonis 6.3. Kust inimene, konveier ja haldus saavad õigused (Talvik, 2026). Ikoonid: AWS Architecture Icons, GitHub: Simple Icons.</figcaption>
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

Kui mitu inimest muudab sama koodi, tuleb nende muudatused kokku panna. Seda nimetatakse **integratsiooniks**. Kui muudatusi kogutakse nädalaid ja pannakse kokku korraga, tekib palju konflikte ja viga võib olla ükskõik millises neist. Mida harvem integreeritakse, seda raskem on leida, milline muudatus asja katki tegi.

<figure markdown="span">
  ![Neli kaarti: lähtekood (Git, GitHub, GitLab), ehitus ja test (GitHub Actions, Maven, Trivy), väljalase (Docker, ghcr.io) ja paigaldus (OpenTofu, Kubernetes, Argo CD). Kolm esimest on pidev integratsioon arenduses, viimane pidev tarne tootmisse](assets/k06_t_cicd_kaardid.png)
  <figcaption>Joonis 6.4. CI ja CD etapid ning tööriistad (Talvik, 2026). Logod: Simple Icons, kaubamärgid kuuluvad omanikele.</figcaption>
</figure>

### Pidev integratsioon

**Pidev integratsioon** (continuous integration, CI) tähendab, et iga muudatus ehitatakse ja kontrollitakse kohe pärast seda, kui see repositooriumisse jõuab. Viga, mis leitakse kümne minuti pärast, puudutab ühte commit'i. Sama viga kuu aja pärast on uurimistöö.

Martin Fowler kirjeldab CI-d tavade kogumina ([Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)). Olulisemad neist:

- kogu kood, ka taristu kood ja konveier, on ühes repositooriumis;
- ehitus käib ühe käsuga ja kontrollib ennast ise testidega;
- iga inimene integreerib oma töö vähemalt kord päevas;
- iga muudatus ehitatakse puhtas masinas, mitte arendaja arvutis;
- ehitus on kiire, umbes kümme minutit, et tulemust jõutaks oodata;
- katkine ehitus parandatakse kohe, enne uut tööd;
- tulemus on kõigile näha.

Viimane tava on olulisem, kui tundub. Kontroll, mille tulemust keegi ei vaata, ei kontrolli midagi.

CI eeldab lühikesi harusid. **Trunk-based development** tähendab, et haru tehakse `main`-ist ja liidetakse tagasi päeva jooksul ([trunkbaseddevelopment.com](https://trunkbaseddevelopment.com/)). Kui haru elab kaks nädalat, kontrollib konveier küll iga push'i, aga integreeritakse ikka harva ja suurte tükkidena. Siis on tegemist automaatse testimisega, mitte pideva integratsiooniga.

Haru `main` peab olema alati roheline, sest selle peale ehitab kogu meeskond. GitHubis hoiab seda **haru kaitse** (branch protection): liitmine on keelatud, kuni konveier on roheline ja keegi on muudatuse üle vaadanud ([kaitstud harud](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)). Nii ei sõltu roheline `main` sellest, kas keegi märkas punast tulemust.

<figure markdown="span">
  ![ByteByteGo joonis: arendaja töötab harus, push saadab koodi Jenkinsile, CI leiab vea, parandus, CI roheline, ülevaatus, liitmine main'i, CI main'is, image registrisse ja paigaldus Kubernetese klastrisse](assets/k06_bytebytego_cicd.png)
  <figcaption>Joonis 6.5. CI/CD töövoog harust tootmisse. Allikas: <a href="https://blog.bytebytego.com/p/a-crash-course-in-cicd">ByteByteGo, A Crash Course in CI/CD</a>.</figcaption>
</figure>

### Pidev tarnimine ja paigaldus

CI tulemus on **artefakt**: fail, mille ehitus tootis, näiteks image. **Pidev tarnimine** (continuous delivery) tähendab, et iga kontrollitud artefakt on valmis tootmisse minema ja otsuse teeb inimene. **Pidev paigaldus** (continuous deployment) jätab inimese otsuse ära: iga kontrollitud muudatus jõuab ise tootmisse. Mõlemat lühendatakse CD-ks.

Jez Humble ja David Farley kirjeldasid 2010. aastal raamatus *Continuous Delivery* **konveierit** (deployment pipeline): automaatsed sammud commit'ist tootmiseni ([Martin Fowler raamatust](https://martinfowler.com/books/continuousDelivery.html)). Üks põhireegel on, et artefakt ehitatakse üks kord ([peatükk raamatust](https://www.informit.com/articles/article.aspx?p=1621865&seqNum=3)). Sama image läbib testid, staging'u ja tootmise. Kui igas etapis ehitada uuesti, ei ole tootmises see, mida testiti.

Konveier koosneb etappidest ja iga etapp on värav: muudatus liigub edasi ainult siis, kui etapp õnnestus.

1. **Allikas.** Push või liitmine käivitab konveieri. Kirja jääb, milline commit ja kes selle tegi.
2. **Ehitus.** Kood pakitakse artefaktiks. Sama commit annab alati sama artefakti.
3. **Test.** Kiired testid enne, aeglased pärast, et enamik vigu selguks minutitega.
4. **Turvaskänn.** Haavatavad sõltuvused, image'i haavatavused ja koodi sattunud saladused.
5. **Artefakt.** Kontrollitud artefakt läheb registrisse muutumatu versiooniga.
6. **Paigaldus ja kontroll.** Artefakt läheb staging'usse ja siis tootmisse. Paigaldus on valmis alles siis, kui kontroll näitab, et teenus töötab.

**Paigaldus** ja **väljalase** ei ole sama asi. Paigaldus tähendab, et uus kood töötab serveris. Väljalase tähendab, et kasutaja näeb uut funktsiooni. **Funktsioonilüliti** (feature flag) eraldab need: kood paigaldatakse väljalülitatud funktsiooniga ja lülitatakse sisse hiljem, ilma uue paigalduseta ([Martin Fowler, Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)).

??? info "Kuidas uus versioon tootmisse viiakse"

    5\. kohtumisel nägid **rolling update**'i: Kubernetes vahetab pod'id järk-järgult välja ja vana ning uus versioon töötavad mõnda aega koos. Kaks levinud viisi lisaks:

    - **Blue/green.** Kõrvuti on kaks ühesugust keskkonda. Uus versioon paigaldatakse ootel keskkonda, kontrollitakse ja siis suunatakse kogu liiklus sinna. Tagasivõtt on liikluse tagasisuunamine ([Martin Fowler, Blue Green Deployment](https://martinfowler.com/bliki/BlueGreenDeployment.html)).
    - **Canary.** Uus versioon saab alguses väikese osa liiklusest. Kui vigade arv ja vastuseaeg on korras, saab see järk-järgult rohkem. Kui ei ole, saab rikkest osa ainult väike osa kasutajatest ([Martin Fowler, Canary Release](https://martinfowler.com/bliki/CanaryRelease.html)).

    Paigaldusviisid on 7. kohtumise teema.

<figure markdown="span">
  ![CI ja CD ahel: commit, ehitus ja test Maveniga ning turvaskänn Trivyga, artefakt (WAR, image), paigaldus; all eelmiste kohtumiste tööriistad OpenTofu, Ansible ja Docker, mida paigaldus kasutab](../ci/assets/k05_ci_cd_ahel.svg)
  <figcaption>Joonis 6.6. CI toodab artefakti, CD paneb selle tööle (Talvik, 2026).</figcaption>
</figure>

Labori seisu image'id ehitab juba praegu konveier. GitHub Actions ehitab iga commit'i järel kolm image'it ja paneb need registrisse commit'i räsiga sildiga. Klaster kasutab neid image'eid, mitte ei ehita ise.

### Testid ja tagasiside kiirus

CI väärtus on kiire tagasiside, seega on testide kiirus sama tähtis kui nende olemasolu. **Testpüramiid** soovitab palju väikeseid ja kiireid ühiktestid, vähem teenuste koostööd kontrollivaid teste ja väga vähe aeglaseid otsast lõpuni teste, mis käivad läbi kasutaja tee ([Martin Fowler, Test Pyramid](https://www.martinfowler.com/bliki/TestPyramid.html)). Kui püramiid on tagurpidi ja enamik teste on aeglased, ootab arendaja tulemust pool tundi ja hakkab muudatusi kokku koguma. Siis kaob CI mõte.

Taristu koodil on oma kiire kontroll. Vorming ja süntaks võtavad sekundeid. **Staatiline analüüs** loeb koodi ja leiab ohtlikud seaded enne, kui midagi on loodud: avatud pordid, krüpteerimata kettad, puuduvad sildid. Selleks on näiteks Checkov ja Trivy ([Trivy taristu koodi kontroll](https://trivy.dev/docs/dev/guide/scanner/misconfiguration/)). Kumbki ei vaja pilve volitusi, sest loeb ainult faile.

2.12.2026 käivitati Checkov praktikumi lahenduse peal. 75 kontrolli läks läbi ja 33 ebaõnnestus. Osa leide olid tegelikud puudused, näiteks krüpteerimata kettad ja metaandmete teenuse vana versioon. Osa olid teadlikud valikud, näiteks HTTPS-i puudumine laboris, kus pole domeeni. Skänner leiab, aga otsustab inimene, ja vahelejäetud kontrolli põhjus kirjutatakse koodi juurde.

### Taristu kood konveieris

Taristu kood läbib sama ahela, aga artefakt on plaan. 4. kohtumisel lugesid plaani enne muutmist ise. Meeskonnas teeb konveier igale pull request'ile plaani ja teine inimene vaatab muudatuse ja plaani koos üle. Muudatus tehakse alles pärast liitmist põhiharusse ([HashiCorpi õpetus](https://developer.hashicorp.com/terraform/tutorials/automation/github-actions)).

Sellel järjekorral on turvalisuse põhjus. Konveier, mis teeb plaani, vajab ainult lugemisõigust ja töötab igas harus. Konveier, mis muudab taristut, vajab muutmisõigust ja töötab ainult põhiharus, kuhu jõuab ainult üle vaadatud kood ([Cloud Posse, apply pärast liitmist](https://cloudposse.com/blog/apply-after-merge)). See on osa 4 vähimate õiguste põhimõte konveieri kohta.

Plaan vananeb. Kui pull request ootab päeva, võib keegi vahepeal taristut muuta ja liitmise ajal ei ole plaan enam õige. Seepärast tehakse muutmise ajal plaan uuesti.

### Konveier on kood

GitHubis teeb seda **GitHub Actions**. Töövoog on YAML-fail repositooriumis, nii et konveieri muudatus läbib sama ülevaatuse nagu iga teine kood. 
Konveier peab vea korral peatuma. Konveier ise on samuti tootmissüsteem: kui CI-server või register on maas, ei jõua tootmisse ükski muudatus ega parandus. Seepärast hoitakse konveieri tööriistu sama hoolikalt kui rakendust, mida need paigaldavad. Konveier, mis vea järel jätkab, on ohtlikum kui konveieri puudumine, sest roheline tulemus valetab. GitHub Actionsi pikem loeng on [lisaülesannete all](../ci/loeng.md). GitLab CI ja tootmisse paigaldus on 7. kohtumise teema.

### Konveieri turvalisus

Konveieril on volitused registrisse, pilve ja tootmisse. Seepärast on konveier ise ründe sihtmärk. OWASP koostas CI/CD kümme suurimat riski ([OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)).

??? note "Tabel 6.2. OWASP CI/CD kümme riski"

    | Kood | Risk |
    |---|---|
    | CICD-SEC-1 | muudatus jõuab tootmisse ilma ülevaatuse ja kinnituseta |
    | CICD-SEC-2 | liiga laiad või unustatud kasutajad ja õigused |
    | CICD-SEC-3 | pahatahtlik või võltsitud sõltuvus |
    | CICD-SEC-4 | ründaja muudab konveieri faili ja konveier käivitab tema koodi |
    | CICD-SEC-5 | konveieri sammul on rohkem õigusi kui vaja |
    | CICD-SEC-6 | saladused koodis, logides või liiga kaua kehtivad |
    | CICD-SEC-7 | ebaturvaliselt seadistatud CI-server või runner |
    | CICD-SEC-8 | kontrollimata kolmanda osapoole teenused ja laiendused |
    | CICD-SEC-9 | artefakti päritolu ja terviklust ei kontrollita |
    | CICD-SEC-10 | puudub logi, kes mida konveieris tegi |

Osa 4 põhimõtted, ajutised volitused ja vähimad õigused, katavad riskid 2, 5 ja 6. Haru kaitse katab riski 1.

Riskist 3 ja 8 on värske näide. 19. märtsil 2026 avaldas ründaja varastatud volitustega Trivy pahatahtliku versiooni ja suunas 76 Trivy GitHub Actionsi tag'i 77-st koodile, mis varastas konveierist volitusi ([Trivy turvateade](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)). Tag'iga `@v1` viidatud action laadis alla pahatahtliku koodi. Kaitstud olid konveierid, mis viitasid action'ile commit'i räsiga, sest räsi ei saa ümber suunata. Seepärast soovitatakse kolmanda osapoole action'id kinnitada räsiga.

Riski 9 jaoks on raamistik **SLSA**. See nõuab, et iga artefakti juures oleks kirje, kes, millest ja millise konveieriga selle ehitas ([SLSA tasemed](https://slsa.dev/spec/v1.1/levels)).

### Kuidas tulemust mõõta

Google'i uurimisrühm DORA mõõdab tarne kiirust ja stabiilsust viie näitajaga ([DORA näitajad](https://dora.dev/guides/dora-metrics-four-keys/)):

- muudatuse teekonna aeg commit'ist tootmiseni;
- paigalduste sagedus;
- taastumise aeg ebaõnnestunud paigaldusest;
- paigalduste osa, mis vajab kohe parandust;
- plaanimata paigalduste osa, mis tulevad tootmise intsidendist.

DORA uuringute järeldus on, et kiirus ja stabiilsus ei ole vastandid. Parimad meeskonnad on head mõlemas: nad paigaldavad sageli ja neil on vähem rikkeid. CI ja CD on selle tööriist: väike muudatus on lihtne kontrollida ja lihtne tagasi võtta.

??? question "Kontrolli ennast"

    1. Pank nõuab, et iga tootmismuudatuse kinnitab inimene. Kas sobib pidev tarnimine või pidev paigaldus?
    2. Konveier ehitab image'i uuesti enne staging'ut ja uuesti enne tootmist. Mis on selle oht?
    3. Miks tehakse taristu koodis plaan pull request'is, aga muudatus alles pärast liitmist?

    ??? success "Vastus"

        1. Pidev tarnimine: artefakt on valmis, tootmisse viimise otsustab inimene.
        2. Tootmises ei ole sama image, mida testiti. Vahepeal võib muutuda sõltuvus või baasimage.
        3. Muutmine vajab laiemaid õigusi. Pärast liitmist on kood üle vaadatud ja muutmisõigus võib olla ainult harul `main`.

## 6. Masin kaob

5\. kohtumisel hoidis Deployment soovitud arvu pod'e töös ja readinessProbe ei saatnud päringuid pod'ile, mis polnud valmis. Pilves kaob masin ilma hoiatuseta: riistvara rike, hooldus või kustutamine.

**Tõrkevaldkond** on osa süsteemist, mis läheb korraga rikki: masin, andmekeskus, regioon. **Rikkekindlus** tähendab, et ühe tõrkevaldkonna kadumisel teenus töötab edasi. Koopiate arv seda ei taga: kaks koopiat samas masinas kaovad koos.

AWS-i Well-Architected raamistik nimetab seda **tõrkepiiriks** (fault isolation boundary): piir, millest väljaspool rike süsteemi ei mõjuta ([töökindluse soovitused](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/use-fault-isolation-to-protect-your-workload.html)). Soovitus on paigutada töö mitmesse kohta ja automatiseerida taastumine seal, kus ühte kohta ei saa vältida. Masin on väikseim piir. Suuremad on andmekeskus ehk käideldavustsoon ja regioon.

<figure markdown="span">
  ![Regioonis on kaks tsooni, kummaski kaks masinat. Koopiad on eri tsoonide masinates](assets/k06_t_torkepiir.png)
  <figcaption>Joonis 6.7. Tõrkepiirid: masin, tsoon, regioon (Talvik, 2026).</figcaption>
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

4\. kohtumisel kustutas OpenTofu kõik, mis oli state'is, ning sildid aitasid leida masinaid, mida keegi ei tunne. Proxmoxis võttis unustatud masin ainult mälu. Pilves maksab iga ressurss iga tunni eest, ka siis, kui seda keegi ei kasuta.

Seepärast on koristus automaatika osa. Mida kood lõi, selle kood kustutab. Käsitsi loodud ressursse OpenTofu ei tea, sest neid pole state'is. Need leiab ainult kontroll, mis vaatab üle kogu konto.

<figure markdown="span">
  ![Kaks rida: loomine, kasutus, kustutamine ja kulu lõpeb; loomine, kasutus, unustatud ja maksab edasi](assets/k06_t_elutsykkel.png)
  <figcaption>Joonis 6.8. Ressursi elutsükkel ja kulu (Talvik, 2026).</figcaption>
</figure>

Pilvekulu ei ole ainult raamatupidamise mure. **FinOps** on tööviis, kus inseneridel, finantsil ja ärijuhtidel on kulu eest ühine vastutus ja igaüks näeb oma ressursside kulu ([FinOps Foundation](https://www.finops.org/introduction/what-is-finops/)). Selleks peab iga ressurss ütlema, kelle oma see on.

Sildid näitavad, kelle ressurss see on ja kas seda hallatakse koodiga. Siltide järgi jaotab AWS ka kulu projektide ja meeskondade vahel ([siltide soovitused](https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/tagging-best-practices.html)). AWS-i provider lisab sildid kõigile ressurssidele korraga, nii et ükski ei jää ilma.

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

    Testi ajal loodi konsoolis käsitsi NAT gateway. Pärast tööd kustutati kõik koodiga ja see lõppes veata. Mis jäi alles?

    A. Mitte midagi, kood kustutab kõik.  
    B. NAT gateway, sest seda pole state'is.  
    C. Ainult state'i hoidla.

    ??? success "Vastus"

        B. OpenTofu kustutab ainult seda, mis on state'is. NAT gateway maksab umbes 33 eurot kuus.

??? abstract "Kokkuvõte"

    | 4. ja 5. kohtumisel | Täna pilves |
    |---|---|
    | Proxmoxi provider | AWS-i provider: AMI, masina tüüp, roll |
    | state control node'i kaustas | state ühises hoidlas, lukk, versioonid |
    | üks kaust | moodul ja keskkonnad |
    | API token keskkonnamuutujas | ajutised volitused, vähimad õigused, OIDC |
    | kontroll käsitsi | CI: iga push kontrollitakse |
    | readinessProbe | koopiad eri masinates, livenessProbe ainult rakendusele |
    | kustutamine koodiga | koristus kogu kontol, sildid igal ressursil |
