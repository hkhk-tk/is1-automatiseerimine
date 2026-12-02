---
tags:
  - OpenTofu
  - Terragrunt
  - AWS
  - CI/CD
  - GitHub Actions
---

# Loeng: OpenTofu pilves ja CI/CD

4\. kohtumisel lõi OpenTofu masinad kooli laboris ja sina lugesid enne muutmist plaani. 5. kohtumisel hoidis Kubernetes rakendust töös ja Argo CD tõi muudatused Gitist. Kumbagi muudatust ei kontrollinud keegi peale selle tegija. Täna liigub taristu pilve ja tekib küsimus: kes ütleb, et muudatus on piisavalt hea, et see tootmisse jõuaks, kui keegi ei vaata?

Läbi kogu loengu on näiteks üks muudatus: keegi muudab tulemüüri reeglit ja andmebaasi port 5432 avaneb kogu internetile.

??? abstract "Õpiväljundid"

    Pärast loengut ja praktikumi oskad:

    - selgitada, mida pidev integratsioon kontrollib ja mida mitte;
    - eristada pidevat tarnimist ja pidevat paigaldust;
    - kirjeldada, kuidas taristu kood läbib konveieri ja kuidas konveier saab pilves õigused;
    - võrrelda viise, kuidas uus versioon tootmisse viiakse ja tagasi võetakse;
    - nimetada konveieri peamised turvariskid ja nende vastumeetmed;
    - selgitada, mis teeb konveieri kiireks ja usaldusväärseks.

## 1. Töötab minu arvutis

Ilma konveierita ehitab arendaja muudatuse oma arvutis, kopeerib selle serverisse ja loodab, et töötab. Arendaja arvutis on teised versioonid, teised seaded ja unustatud failid. Kui midagi läheb katki, ei tea keegi, milline muudatus seda tegi.

**Pidev integratsioon** (continuous integration, CI) tähendab, et iga muudatus ehitatakse ja kontrollitakse kohe pärast seda, kui see repositooriumisse jõuab, alati samas puhtas keskkonnas ([Martin Fowler, Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)). Viga, mis leitakse kümne minuti pärast, puudutab ühte commit'i. Sama viga kuu aja pärast on uurimistöö.

CI eeldab lühikesi harusid, mis liidetakse tagasi päeva jooksul ([trunk-based development](https://trunkbaseddevelopment.com/)). Põhiharus peavad kontrollid alati õnnestuma. Seda hoiab **haru kaitse**: liitmine on keelatud, kuni kontroll on õnnestunud ja teine inimene on muudatuse üle vaadanud ([kaitstud harud](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)).

??? info "Ajalugu ja kuhu see läheb"

    **Mis oli enne.** 1990. aastatel pandi suurte projektide kood kokku harva, mõnikord kord kuus. Levinud oli öine ehitus: ajastatud skript ehitas kell kaks öösel kõik päeva muudatused korraga ja tulemust vaadati järgmisel hommikul.

    **Kust mõiste tuli.** Mõistet *continuous integration* kasutas Grady Booch 1991. aastal. Tavaks muutis selle 1990. aastate lõpus Extreme Programming, kus kood pandi kokku mitu korda päevas. Üks esimesi CI-servereid oli ThoughtWorksi CruiseControl (2001). Kohsuke Kawaguchi tegi Sunis Hudsoni (2005), mis nimetati 2011. aastal ümber Jenkinsiks. Samal aastal alustas Travis CI, mis ehitas GitHubi repositooriume pilves. GitHub Actions tõi CI otse GitHubi 2019. aastal.

    **Mis on praegu.** CI on koodihoidla osa: GitHub Actions, GitLab CI ja Bitbucket Pipelines käivituvad iga push'i järel ilma eraldi serverita. Jenkins on endiselt levinud ettevõtetes, kus konveier peab töötama oma serveris.

    **Kuhu see läheb.** Konveierisse lisanduvad turvakontrollid ja päritolu kirjed, nii et iga artefakti juures on teada, millest ja kuidas see ehitati.

<figure markdown="span">
  ![Neli kaarti: lähtekood (Git, GitHub, GitLab), ehitus ja test (GitHub Actions, Maven, Trivy), väljalase (Docker, ghcr.io) ja paigaldus (OpenTofu, Kubernetes, Argo CD). Kolm esimest on pidev integratsioon arenduses, viimane pidev tarne tootmisse](assets/k06_t_cicd_kaardid.png)
  <figcaption>Joonis 6.2. CI ja CD etapid ning tööriistad (Talvik, 2026). Logod: Simple Icons, kaubamärgid kuuluvad omanikele.</figcaption>
</figure>

Avatud pordiga muudatus läbib nüüd konveieri. Mida konveier selle juures tegelikult kontrollib?

## 2. Mida kontroll tõendab

CI kontrollib seda, mis on kirja pandud: vormingut, süntaksit, teste, turvaskänni ja image'i ehitust. Õnnestunud kontroll tõendab ainult seda, et kirja pandud kontrollid läksid läbi, mitte seda, et muudatus on õige. Kui keegi pole kirjutanud kontrolli avatud pordi kohta, läbib port 5432 konveieri ilma veateateta.

Kontrollid peavad olema kiired, sest aeglast tulemust ei oota keegi. **Testpüramiid** soovitab palju väikeseid ja kiireid teste ning vähe aeglaseid otsast lõpuni teste ([Martin Fowler, Test Pyramid](https://www.martinfowler.com/bliki/TestPyramid.html)).

Taristu koodil on oma kontroll. **Staatiline analüüs** loeb koodi ja leiab ohtlikud seaded enne, kui midagi luuakse: avatud pordid, krüpteerimata kettad, puuduvad sildid. Selleks on tööriistad nagu Checkov ja Trivy ([Trivy taristu koodi kontroll](https://trivy.dev/docs/dev/guide/scanner/misconfiguration/)). Port 5432 avatuna kogu internetile on üks esimesi leide, mida need annavad. Skänner leiab, aga otsustab inimene.

??? question "Leia viga"

    [Üks õpetus](https://dev.to/destinyobs/automating-cloud-deployments-aws-terraform-docker-and-cicd-3i1n) lõpetab töövoo käsuga, mille lõpus on `|| true`. Mis juhtub, kui see käsk ebaõnnestub?

    ??? success "Vastus"

        Töövoog lõpeb õnnestunult, kuigi käsk ebaõnnestus, sest `|| true` peidab vea. Tulemus on eksitav ja keegi ei tea, et midagi kukkus.

Muudatus on kontrollitud. Kuidas see serverisse jõuab?

## 3. Tarne ja paigaldus

CI tulemus on **artefakt**, näiteks image. **Pidev tarnimine** (continuous delivery) tähendab, et iga kontrollitud artefakt on valmis tootmisse minema ja otsuse teeb inimene. **Pidev paigaldus** (continuous deployment) jätab inimese otsuse ära: iga kontrollitud muudatus jõuab ise tootmisse ([Atlassian, CI vs CD](https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment)). Pank, kus iga tootmismuudatuse peab keegi kinnitama, valib pideva tarnimise.

Artefakt ehitatakse üks kord ja sama artefakt läbib testid, staging'u ja tootmise ([Humble ja Farley, Continuous Delivery](https://www.informit.com/articles/article.aspx?p=1621865&seqNum=3)). Kui igas etapis ehitada uuesti, ei ole tootmises see, mida testiti.

??? info "Ajalugu: tarnimisest GitOpsini"

    2009\. aastal toimus Belgias Gentis esimene DevOpsDays ([DevOpsDays](https://devopsdays.org/about/)). Sealt levis mõte, et arendajad ja administraatorid vastutavad tarne eest koos. 2010. aastal kirjeldasid Jez Humble ja David Farley raamatus *Continuous Delivery* konveierit, mis viib muudatuse commit'ist tootmiseni. 2017. aastal tõi Weaveworks käibele mõiste GitOps: soovitud olek on Gitis ja klastris töötav agent viib süsteemi sellega kooskõlla ([OpenGitOps](https://opengitops.dev/)).

<figure markdown="span">
  ![ByteByteGo joonis: arendaja töötab harus, push saadab koodi Jenkinsile, CI leiab vea, parandus, CI õnnestub, ülevaatus, liitmine main'i, CI main'is, image registrisse ja paigaldus Kubernetese klastrisse](assets/k06_bytebytego_cicd.png)
  <figcaption>Joonis 6.3. CI/CD töövoog harust tootmisse. Allikas: <a href="https://blog.bytebytego.com/p/a-crash-course-in-cicd">ByteByteGo, A Crash Course in CI/CD</a>.</figcaption>
</figure>

5\. kohtumisel nägid tarne kahte viisi. **Push-mudelis** saadab konveier muudatuse klastrisse ja hoiab selleks volitusi. **Pull-mudelis** ehk **GitOpsis** toob klastris töötav agent, näiteks Argo CD, muudatuse Gitist ise ja konveier klastri volitusi ei vaja. GitOpsi neli põhimõtet on: soovitud olek on kirjeldatud deklaratiivselt, hoitakse versioonidena, agent tõmbab selle ise ja võrdleb pidevalt tegelikuga ([OpenGitOps](https://opengitops.dev/)).

??? note "Tabel 6.1. CI/CD tööriistad"

    | Tööriist | Mudel | Kus töötab | Mille poolest eristub |
    |---|---|---|---|
    | GitHub Actions | push | GitHubi pilv või oma runner | töövoog on repositooriumis, suur valmis action'ite kogu |
    | GitLab CI | push | GitLab või oma runner | konveier, register ja keskkonnad ühes tootes |
    | Jenkins | push | oma server | vanim, väga paindlik, haldus on oma kaela |
    | Argo CD | pull | Kubernetese klastris | veebiliides, näitab erinevust Giti ja klastri vahel ([Argo CD](https://argo-cd.readthedocs.io/en/stable/)) |
    | Flux | pull | Kubernetese klastris | ilma liideseta, kõik Kubernetese ressurssidena ([Flux](https://fluxcd.io/flux/concepts/)) |

Rakenduse puhul on artefakt image. Mis on artefakt, kui muudetakse taristut?

## 4. Taristu konveieris

Seni oli juttu rakendusest. Taristu kood läbib sama ahela, ainult sammude sisu on teine. Mis saab, kui konveier ise muudab pilve?

4\. kohtumisel kirjutasid koodi Proxmoxi **provider'iga**. Pilve jaoks vahetub provider, aga keel, plaan ja state jäävad samaks. Pilves on igal ressursil tunnihind, nii et mida kood lõi, selle kood ka kustutab.

4\. kohtumisel oli state control node'i kaustas ja loengus oli lause, et meeskonnas hoitakse seda ühises hoidlas koos lukuga. Konveieris on see kohustuslik, sest konveier ja inimesed peavad lugema sama state'i. AWS-is on hoidla S3 bucket ja lukk takistab kahte samaaegset muudatust ([OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/)). Kui sama kood teenib mitut keskkonda, hoiab **Terragrunt** nende state'i seaded ühes failis ja käivitab moodulid sõltuvuste järjekorras ([Terragrunt](https://terragrunt.gruntwork.io/docs/)).

Levinud töövoog on selline: konveier teeb igale pull request'ile **plaani**, teine inimene loeb koodi ja plaani koos ning muudatus rakendatakse alles pärast liitmist põhiharusse ([Gruntwork](https://www.gruntwork.io/blog/terragrunt-guides-continuous-integration-with-terragrunt-guide)). Põhiharu on siis ainus kirjeldus sellest, mis pilves töötab. Mõned meeskonnad rakendavad muudatuse enne liitmist, et ebaõnnestunud muudatus ei jõuaks põhiharusse. Terramate peab liitmise järel rakendamist lihtsamaks ja töökindlamaks ([Terramate](https://terramate.io/rethinking-iac/mastering-terraform-workflows-apply-before-merge-vs-apply-after-merge/)).

Plaan vananeb. Kui pull request ootab päeva, võib keegi vahepeal pilves midagi muuta. 4. kohtumisel nimetati seda triiviks. Konveier võib plaani teha ka ajakava järgi ja anda teada, kui tegelik olek erineb koodist.

Pilve muutmiseks vajab konveier õigusi. Püsiv võti seadetes kehtiks igavesti. **OIDC** kaudu saab konveier **ajutised volitused**: GitHub tõendab AWS-ile, millisest repositooriumist ja harust töö tuleb, ja AWS annab tunniks rolli õigused ([GitHubi OIDC AWS-iga](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)). Plaan vajab ainult lugemisõigust ja võib töötada igas harus. Muutmisõigusega roll töötab ainult põhiharus.

<figure markdown="span">
  ![Kolm veergu. Inimene logib sisse ja saab ajutised volitused, millega OpenTofu loob ressursid. GitHub Actionsi töö saab IAM-rollist tunniks volitused ja plaan loeb pilve. Haldaja jõuab Session Manageri kaudu EC2 masinasse ilma SSH-ta](assets/k06_t_aws_oigused.png)
  <figcaption>Joonis 6.1. Kust inimene, konveier ja haldus saavad õigused (Talvik, 2026). Ikoonid: AWS Architecture Icons, GitHub: Simple Icons.</figcaption>
</figure>

EC2, IAM ja Session Manager on lähemalt Pilveteenuste kursuse [EC2 loengus](https://hkhk-pilv.github.io/pilveteenused/k01/loeng-ec2/).

Port 5432 avanes taristu muudatusega, mis läbis plaani ja rakendati. Mis saab nüüd?

## 5. Viga tootmises

Iga viga ei jää konveieris kinni. Vea hind sõltub sellest, kui kiiresti seda märgatakse ja kui kiiresti saab selle tagasi võtta. 5. kohtumisel nägid esimest viisi: rolling update vahetab pod'id järk-järgult ja readinessProbe ei lase mittevalmis pod'ile päringuid saata.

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

### Kiire ja usaldusväärne

Konveier, mis kestab pool tundi, õpetab inimesi sellest mööda minema: muudatusi kogutakse kokku, kontrolli oodatakse harvem ja kiireloomuline parandus tehakse käsitsi. Hea konveier on kiire, annab iga kord sama tulemuse ja selle tulemust mõistab iga meeskonnaliige.

Konveier on samuti tootmissüsteem. Kui CI-server või register on maas, ei jõua tootmisse ükski muudatus ega parandus.

Tulemust mõõdab Google'i uurimisrühm DORA viie näitajaga: muudatuse teekonna aeg commit'ist tootmiseni, paigalduste sagedus, taastumise aeg, ebaõnnestunud paigalduste osa ja plaanimata paigalduste osa ([DORA näitajad](https://dora.dev/guides/dora-metrics-four-keys/)). Uuringute järeldus on, et kiirus ja stabiilsus ei ole vastandid: väike muudatus on lihtne kontrollida ja lihtne tagasi võtta.

Avatud port 5432 oleks pidanud kinni jääma pull request'is: staatiline analüüs pull request'is ja teine inimene, kes loeb plaani. Kumbki ei maksa peaaegu midagi. Tootmises leitud viga maksab alati rohkem.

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
        | kus kontrollitakse | puhtas keskkonnas iga muudatuse järel, mitte arendaja arvutis |
    | mida kontroll tõendab | kirja pandud kontrollid õnnestusid, mitte et muudatus on õige |
    | kuidas jõuab tootmisse | sama artefakt, inimese kinnitusega või ise, push või pull |
    | kuidas läbib taristu | plaan pull request'is, muudatus pärast liitmist, ühine state lukuga, ajutised volitused |
    | mis saab veast | blue/green, canary, funktsioonilüliti, tagasivõtt koodiga |
    | kes kaitseb konveierit | ajutised volitused, vähimad õigused, räsiga action'id, päritolu |
    | milline on hea konveier | kiire, korduv, arusaadav |
