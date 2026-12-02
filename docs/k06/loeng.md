---
tags:
  - OpenTofu
  - Terragrunt
  - AWS
  - CI/CD
  - GitHub Actions
---

# Loeng: OpenTofu pilves ja CI/CD

4\. kohtumisel lõi OpenTofu masinad kooli laboris ja 5. kohtumisel hoidis Kubernetes rakendust töös. Kumbagi muudatust ei kontrollinud keegi peale selle tegija. Täna liigub OpenTofu pilve ja tekib küsimus: kes ütleb, et muudatus on piisavalt hea, et see tootmisse jõuaks, kui keegi ei vaata?

Läbi kogu loengu on näiteks üks muudatus: keegi muudab tulemüüri reeglit ja andmebaasi port 5432 avaneb kogu internetile.

??? abstract "Õpiväljundid"

    Pärast loengut ja praktikumi oskad:

    - selgitada, mis OpenTofu koodis pilve minnes muutub ja mis jääb samaks;
    - selgitada, mida pidev integratsioon kontrollib ja mida mitte;
    - eristada pidevat tarnimist ja pidevat paigaldust ning push- ja pull-mudelit;
    - võrrelda viise, kuidas uus versioon tootmisse viiakse ja tagasi võetakse;
    - nimetada konveieri peamised turvariskid ja nende vastumeetmed;
    - selgitada, mis teeb konveieri kiireks ja usaldusväärseks.

## 1. OpenTofu pilves

**Provider** on OpenTofu osa, mis tunneb ühe süsteemi API-t. Proxmoxi asemel kasutab kood AWS-i providerit, aga keel, töövoog ja state jäävad samaks. Mall on AWS-is **AMI** ja mälu ning protsessori asemel valitakse **masina tüüp**. Igal ressursil on tunnihind, nii et mida kood lõi, selle kood ka kustutab.

Meeskonnas on state **ühises hoidlas**, AWS-is S3 bucketis, ja muutmise ajal **lukus**, et kaks inimest ei muudaks korraga ([OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/)). Sama kood teenib mitut keskkonda, näiteks staging'ut ja tootmist, ning **Terragrunt** hoiab nende state'i seaded ühes failis ([Terragrunt](https://terragrunt.gruntwork.io/docs/)).

Pilves ei hoita püsivaid võtmeid. Inimene, masin ja konveier saavad **ajutised volitused**, mis aeguvad ise, ja igaüks saab ainult need õigused, mida tema töö vajab ([IAM-i soovitused](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)).

<figure markdown="span">
  ![Kolm veergu. Inimene logib sisse ja saab ajutised volitused, millega OpenTofu loob ressursid. GitHub Actionsi töö saab IAM-rollist tunniks volitused ja plaan loeb pilve. Haldaja jõuab Session Manageri kaudu EC2 masinasse ilma SSH-ta](assets/k06_t_aws_oigused.png)
  <figcaption>Joonis 6.1. Kust inimene, konveier ja haldus saavad õigused (Talvik, 2026). Ikoonid: AWS Architecture Icons, GitHub: Simple Icons.</figcaption>
</figure>

EC2, IAM ja Session Manager on lähemalt Pilveteenuste kursuse [EC2 loengus](https://hkhk-pilv.github.io/pilveteenused/k01/loeng-ec2/).

Taristu on nüüd kood. Avatud port 5432 on samuti üks rida koodis. Kes selle rea enne tootmist läbi vaatab?

## 2. Töötab minu arvutis

Ilma konveierita ehitab arendaja muudatuse oma arvutis, kopeerib selle serverisse ja loodab, et töötab. Arendaja arvutis on teised versioonid, teised seaded ja unustatud failid. Kui midagi läheb katki, ei tea keegi, milline muudatus seda tegi.

**Pidev integratsioon** (continuous integration, CI) tähendab, et iga muudatus ehitatakse ja kontrollitakse kohe pärast seda, kui see repositooriumisse jõuab, alati samas puhtas keskkonnas ([Martin Fowler, Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)). Viga, mis leitakse kümne minuti pärast, puudutab ühte commit'i. Sama viga kuu aja pärast on uurimistöö.

CI eeldab lühikesi harusid, mis liidetakse tagasi päeva jooksul ([trunk-based development](https://trunkbaseddevelopment.com/)). Põhiharu peab olema alati roheline. Seda hoiab **haru kaitse**: liitmine on keelatud, kuni kontroll on roheline ja teine inimene on muudatuse üle vaadanud ([kaitstud harud](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)).

<figure markdown="span">
  ![Neli kaarti: lähtekood (Git, GitHub, GitLab), ehitus ja test (GitHub Actions, Maven, Trivy), väljalase (Docker, ghcr.io) ja paigaldus (OpenTofu, Kubernetes, Argo CD). Kolm esimest on pidev integratsioon arenduses, viimane pidev tarne tootmisse](assets/k06_t_cicd_kaardid.png)
  <figcaption>Joonis 6.2. CI ja CD etapid ning tööriistad (Talvik, 2026). Logod: Simple Icons, kaubamärgid kuuluvad omanikele.</figcaption>
</figure>

Avatud pordiga muudatus läbib nüüd konveieri. Mida konveier selle juures tegelikult kontrollib?

## 3. Mida roheline tähendab

CI kontrollib seda, mis on kirja pandud: vormingut, süntaksit, teste, turvaskänni ja image'i ehitust. Roheline tähendab, et need kontrollid õnnestusid. See ei tähenda, et muudatus on õige. Kui keegi pole kirjutanud kontrolli avatud pordi kohta, läbib port 5432 konveieri roheliselt.

Kontrollid peavad olema kiired, sest aeglast tulemust ei oota keegi. **Testpüramiid** soovitab palju väikeseid ja kiireid teste ning vähe aeglaseid otsast lõpuni teste ([Martin Fowler, Test Pyramid](https://www.martinfowler.com/bliki/TestPyramid.html)).

Taristu koodil on oma kontroll. **Staatiline analüüs** loeb koodi ja leiab ohtlikud seaded enne, kui midagi luuakse: avatud pordid, krüpteerimata kettad, puuduvad sildid. Selleks on tööriistad nagu Checkov ja Trivy ([Trivy taristu koodi kontroll](https://trivy.dev/docs/dev/guide/scanner/misconfiguration/)). Port 5432 avatuna kogu internetile on üks esimesi leide, mida need annavad. Skänner leiab, aga otsustab inimene.

Taristu muudatuse puhul teeb konveier pull request'ile **plaani** ja teine inimene loeb muudatuse ja plaani koos. Muudatus tehakse alles pärast liitmist ([HashiCorpi õpetus](https://developer.hashicorp.com/terraform/tutorials/automation/github-actions)).

??? question "Leia viga"

    [Üks õpetus](https://dev.to/destinyobs/automating-cloud-deployments-aws-terraform-docker-and-cicd-3i1n) lõpetab töövoo käsuga, mille lõpus on `|| true`. Mis juhtub, kui see käsk ebaõnnestub?

    ??? success "Vastus"

        Töövoog jääb roheliseks, kuigi käsk ebaõnnestus. `|| true` peidab vea. Roheline tulemus valetab ja keegi ei tea, et midagi kukkus.

Muudatus on kontrollitud. Kuidas see serverisse jõuab?

## 4. Tarne ja paigaldus

CI tulemus on **artefakt**, näiteks image. **Pidev tarnimine** (continuous delivery) tähendab, et iga kontrollitud artefakt on valmis tootmisse minema ja otsuse teeb inimene. **Pidev paigaldus** (continuous deployment) jätab inimese otsuse ära: iga roheline muudatus jõuab ise tootmisse ([Atlassian, CI vs CD](https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment)). Pank, kus iga tootmismuudatuse peab keegi kinnitama, valib pideva tarnimise.

Artefakt ehitatakse üks kord ja sama artefakt läbib testid, staging'u ja tootmise ([Humble ja Farley, Continuous Delivery](https://www.informit.com/articles/article.aspx?p=1621865&seqNum=3)). Kui igas etapis ehitada uuesti, ei ole tootmises see, mida testiti.

<figure markdown="span">
  ![ByteByteGo joonis: arendaja töötab harus, push saadab koodi Jenkinsile, CI leiab vea, parandus, CI roheline, ülevaatus, liitmine main'i, CI main'is, image registrisse ja paigaldus Kubernetese klastrisse](assets/k06_bytebytego_cicd.png)
  <figcaption>Joonis 6.3. CI/CD töövoog harust tootmisse. Allikas: <a href="https://blog.bytebytego.com/p/a-crash-course-in-cicd">ByteByteGo, A Crash Course in CI/CD</a>.</figcaption>
</figure>

Tarne võib käia kahel viisil. **Push-mudelis** saadab konveier muudatuse klastrisse või pilve ja hoiab selleks volitusi. **Pull-mudelis** ehk **GitOpsis** jälgib klastris töötav agent Giti ja toob muudatused ise. Soovitud olek on Gitis versioonidena ja agent võrdleb seda pidevalt tegelikuga ([OpenGitOps põhimõtted](https://opengitops.dev/)). Konveier ei vaja siis klastri volitusi.

??? note "Tabel 6.1. CI/CD tööriistad"

    | Tööriist | Mudel | Kus töötab | Mille poolest eristub |
    |---|---|---|---|
    | GitHub Actions | push | GitHubi pilv või oma runner | töövoog on repositooriumis, suur valmis action'ite kogu |
    | GitLab CI | push | GitLab või oma runner | konveier, register ja keskkonnad ühes tootes |
    | Jenkins | push | oma server | vanim, väga paindlik, haldus on oma kaela |
    | Argo CD | pull | Kubernetese klastris | veebiliides, näitab erinevust Giti ja klastri vahel ([Argo CD](https://argo-cd.readthedocs.io/en/stable/)) |
    | Flux | pull | Kubernetese klastris | ilma liideseta, kõik Kubernetese ressurssidena ([Flux](https://fluxcd.io/flux/concepts/)) |

Port 5432 jõudis tootmisse. Mis saab nüüd?

## 5. Viga tootmises

Iga viga ei jää konveieris kinni. Vea hind sõltub sellest, kui kiiresti seda märgatakse ja kui kiiresti saab selle tagasi võtta.

**Blue/green** tähendab, et kõrvuti on kaks ühesugust keskkonda. Uus versioon läheb ootel keskkonda ja liiklus suunatakse sinna alles pärast kontrolli. Tagasivõtt on liikluse tagasisuunamine ([Martin Fowler, Blue Green Deployment](https://martinfowler.com/bliki/BlueGreenDeployment.html)).

**Canary** tähendab, et uus versioon saab alguses väikese osa liiklusest. Kui vigade arv ja vastuseaeg on korras, saab see järk-järgult rohkem. Kui ei ole, puudutab viga ainult väikest osa kasutajatest ([Martin Fowler, Canary Release](https://martinfowler.com/bliki/CanaryRelease.html)).

**Funktsioonilüliti** (feature flag) eraldab paigalduse väljalaskest. Kood on serveris, aga uus funktsioon lülitatakse sisse hiljem ja sama kiiresti välja ([Martin Fowler, Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)).

Taristu muudatust võetakse tagasi samamoodi nagu tehakse: eelmine versioon koodist ja uus muudatus. GitOpsis tähendab tagasivõtt Giti commit'i tühistamist. Kui keegi muudab pilves midagi käsitsi, märkab plaan või agent erinevust ehk triivi.

Avatud pordi saab tagasi võtta, aga mõne minutiga võib keegi olla juba ligi pääsenud. Konveier, mis selle muudatuse tegi, on samuti ründaja huviorbiidis.

## 6. Konveier kui ründepind

Konveieril on õigused registrisse, pilve ja tootmisse. Kes konveieri üle võtab, saab need õigused. OWASP koostas CI/CD kümme suurimat riski ([OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)).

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

Püsiv võti konveieri seadetes on risk 6. OIDC annab konveierile ajutised volitused, mis kehtivad tunni ja ainult selle repositooriumi jaoks. Haru kaitse katab riski 1, vähimad õigused riski 5.

Riskid 3 ja 8 said näite 19. märtsil 2026. Ründaja avaldas varastatud volitustega Trivy pahatahtliku versiooni ja suunas 76 Trivy GitHub Actionsi tag'i 77-st koodile, mis varastas konveierist volitusi ([Trivy turvateade](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)). Kaitstud olid konveierid, mis viitasid action'ile commit'i räsiga, sest räsi ei saa ümber suunata.

Riski 9 jaoks on raamistik **SLSA**: iga artefakti juures on kirje, kes, millest ja millise konveieriga selle ehitas ([SLSA tasemed](https://slsa.dev/spec/v1.1/levels)).

??? question "Leia viga"

    Arendaja kirjutab oma AWS-i võtme töövoofaili, et konveier saaks masinaid luua:

    ```yaml
    env:
      AWS_ACCESS_KEY_ID: AKIA...
      AWS_SECRET_ACCESS_KEY: wJalr...
    ```

    ??? success "Vastus"

        Võti on Gitis ja jääb sinna ka pärast kustutamist. See kehtib igavesti ja annab arendaja kõik õigused. Õige on roll ainult vajalike õigustega, mida tohib kasutada ainult see repositoorium OIDC kaudu.

Kontrolle saab lisada lõputult. Kui palju neid on vaja?

## 7. Kiire ja usaldusväärne

Konveier, mis kestab pool tundi, õpetab inimesi sellest mööda minema: muudatusi kogutakse kokku, kontrolli oodatakse harvem ja kiireloomuline parandus tehakse käsitsi. Hea konveier on kiire, annab iga kord sama tulemuse ja selle tulemust mõistab iga meeskonnaliige.

Konveier on samuti tootmissüsteem. Kui CI-server või register on maas, ei jõua tootmisse ükski muudatus ega parandus.

Tulemust mõõdab Google'i uurimisrühm DORA viie näitajaga: muudatuse teekonna aeg commit'ist tootmiseni, paigalduste sagedus, taastumise aeg, ebaõnnestunud paigalduste osa ja plaanimata paigalduste osa ([DORA näitajad](https://dora.dev/guides/dora-metrics-four-keys/)). Uuringute järeldus on, et kiirus ja stabiilsus ei ole vastandid: väike muudatus on lihtne kontrollida ja lihtne tagasi võtta.

Avatud port 5432 oleks pidanud kinni jääma osas 3: staatiline analüüs pull request'is ja teine inimene, kes loeb plaani. Kumbki ei maksa peaaegu midagi. Tootmises leitud viga maksab alati rohkem.

??? question "Kontrolli ennast"

    1. Pank nõuab, et iga tootmismuudatuse kinnitab inimene. Kas sobib pidev tarnimine või pidev paigaldus?
    2. Konveier ehitab image'i uuesti enne staging'ut ja uuesti enne tootmist. Mis on selle oht?
    3. Miks tehakse taristu koodis plaan pull request'is, aga muudatus alles pärast liitmist?

    ??? success "Vastus"

        1. Pidev tarnimine: artefakt on valmis, tootmisse viimise otsustab inimene.
        2. Tootmises ei ole sama image, mida testiti.
        3. Muutmine vajab laiemaid õigusi. Pärast liitmist on kood üle vaadatud ja muutmisõigus võib olla ainult põhiharul.

??? abstract "Kokkuvõte"

    | Küsimus | Vastus |
    |---|---|
    | mis muutub pilves | provider, ühine state lukuga, keskkonnad, ajutised volitused |
    | kus kontrollitakse | puhtas keskkonnas iga muudatuse järel, mitte arendaja arvutis |
    | mida roheline tähendab | kirja pandud kontrollid õnnestusid, mitte et muudatus on õige |
    | kuidas jõuab tootmisse | sama artefakt, inimese kinnitusega või ise, push või pull |
    | mis saab veast | blue/green, canary, funktsioonilüliti, tagasivõtt koodiga |
    | kes kaitseb konveierit | ajutised volitused, vähimad õigused, räsiga action'id, päritolu |
    | milline on hea konveier | kiire, korduv, arusaadav |
