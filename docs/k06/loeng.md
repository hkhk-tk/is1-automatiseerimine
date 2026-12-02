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
    - selgitada, miks koopiate arv ei taga rikkekindlust.

## 1. Sama OpenTofu, teine provider

4\. kohtumisel nägid, et OpenTofu ei klõpsa veebiliideses, vaid kasutab API-t. **Provider** on OpenTofu osa, mis tunneb ühe süsteemi API-t. Proxmoxi provider teab, kuidas kloonida malli. AWS-i provider teab, kuidas luua EC2 masin.

Töövoog jääb samaks: kood, plaan, muudatus, kustutamine. Samaks jäävad keel, muutujad ja state. Muutub see, millest masin koosneb.

Proxmoxis on mall kindla numbriga. AWS-is on mall **AMI** (Amazon Machine Image) ja selle ID on igas regioonis ja pärast igat uuendust erinev, seepärast küsib kood selle AWS-ist. Mälu ja protsessori asemel valitakse **masina tüüp**, mis määrab mõlemad korraga.

Pilves on igal ressursil tunnihind, nii et mida kood lõi, selle kood ka kustutab.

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

4\. kohtumisel oli state control node'i kaustas. Meeskonnas hoitakse state'i ühises hoidlas, AWS-is S3 bucketis. Siis loevad kõik inimesed ja konveier sama state'i, see ei kao koos ühe arvutiga ja vanad versioonid jäävad alles.

Muutmise ajal on state **lukus**. Kui keegi teine proovib samal ajal muuta, saab ta vea ja ootab ([OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/)).

??? question "Kontrolli ennast"

    State on ühises hoidlas lukuga. Inimene A muudab taristut. Samal ajal proovib inimene B sama koodiga muuta. Mis juhtub?

    A. Mõlemad muudatused tehakse ja viimane jääb kehtima.  
    B. B saab vea ja ootab, kuni lukk vabaneb.  
    C. OpenTofu liidab mõlemad muudatused kokku.

    ??? success "Vastus"

        B. Lukk lubab state'i korraga muuta ühel.

## 3. Üks kood, mitu keskkonda

Ettevõttes on sama rakendus vähemalt kahes keskkonnas: staging muudatuste proovimiseks ja tootmine kasutajatele. Keskkonnad tehakse samast koodist, muidu ei näita staging'u proov midagi. Erinevad on ainult väärtused, näiteks masinate arv, ja igal keskkonnal on oma state.

Ilma lisatööriistata kopeeritakse state'i seaded igasse keskkonda käsitsi. **Terragrunt** hoiab need ühes failis ja arvutab iga keskkonna state'i asukoha ise ([Terragrunti dokumentatsioon](https://terragrunt.gruntwork.io/docs/)). Staging on meeskonna enda proovimiseks, teised kasutavad ainult tootmist ([keskkondade väärarusaam](https://cyberkravmaga.medium.com/the-prod-stag-dev-environments-misconception-e704fc0b6169)).

??? question "Kontrolli ennast"

    Lisad uue keskkonna. Mida pead muutma moodulis?

    A. Moodul kopeeritakse ja kohandatakse uue keskkonna jaoks.  
    B. Moodulit ei muudeta, uus keskkond annab ainult oma väärtused.  
    C. Moodulisse lisatakse uue keskkonna state'i asukoht.

    ??? success "Vastus"

        B. Moodul ei tea, millises keskkonnas teda kasutatakse. State'i asukoha arvutab Terragrunt.

## 4. Õigused ilma püsiva võtmeta

4\. kohtumisel oli Proxmoxi token keskkonnamuutujas, sest koodis oleks see jäänud Giti ajalukku. AWS-i püsiv võti on samasugune: kehtib igavesti ja annab omaniku kõik õigused.

Pilves töötatakse **ajutiste volitustega**, mis aeguvad mõne tunni pärast ise, ja igaüks saab ainult need õigused, mida tema töö vajab ([IAM-i soovitused](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)). Inimene saab need sisselogimisel, masin rollist ja konveier OIDC kaudu. Masinasse pääseb **Session Manageriga**, ilma SSH-võtme ja avatud pordita.

<figure markdown="span">
  ![Kolm veergu. Inimene logib sisse ja saab ajutised volitused, millega OpenTofu loob ressursid. GitHub Actionsi töö saab IAM-rollist tunniks volitused ja plaan loeb pilve. Haldaja jõuab Session Manageri kaudu EC2 masinasse ilma SSH-ta](assets/k06_t_aws_oigused.png)
  <figcaption>Joonis 6.1. Kust inimene, konveier ja haldus saavad õigused (Talvik, 2026). Ikoonid: AWS Architecture Icons, GitHub: Simple Icons.</figcaption>
</figure>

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
  <figcaption>Joonis 6.2. CI ja CD etapid ning tööriistad (Talvik, 2026). Logod: Simple Icons, kaubamärgid kuuluvad omanikele.</figcaption>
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
  <figcaption>Joonis 6.3. CI/CD töövoog harust tootmisse. Allikas: <a href="https://blog.bytebytego.com/p/a-crash-course-in-cicd">ByteByteGo, A Crash Course in CI/CD</a>.</figcaption>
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

5\. kohtumisel hoidis Deployment soovitud arvu pod'e töös. Pilves kaob masin ilma hoiatuseta: riistvara rike, hooldus või kustutamine. Kaks koopiat aitavad ainult siis, kui need on eri masinates või eri andmekeskustes ([AWS-i töökindluse soovitused](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/use-fault-isolation-to-protect-your-workload.html)). Kubernetes ei paiguta neid iseenesest laiali, seda tuleb öelda reegliga.

??? question "Kontrolli ennast"

    Deployment'il on 2 pod'i. Mõlemad on samas masinas. See masin kaob. Mis juhtub?

    A. Tootmine töötab edasi, sest pod'e on kaks.  
    B. Tootmine on maas, kuni Kubernetes pod'id teise masinasse tõstab.  
    C. Kubernetes ei tee midagi, sest Deployment on olemas.

    ??? success "Vastus"

        B. Kaks pod'i samas masinas kaovad koos.

??? abstract "Kokkuvõte"

    | 4. ja 5. kohtumisel | Täna pilves |
    |---|---|
    | Proxmoxi provider | AWS-i provider: AMI, masina tüüp, roll |
    | state control node'i kaustas | state ühises hoidlas, lukk, versioonid |
    | üks kaust | moodul ja keskkonnad |
    | API token keskkonnamuutujas | ajutised volitused, vähimad õigused, OIDC |
    | kontroll käsitsi | CI: iga push kontrollitakse |
    | readinessProbe | koopiad eri masinates, livenessProbe ainult rakendusele |
