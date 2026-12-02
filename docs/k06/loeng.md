---
tags:
  - CI/CD
  - GitHub Actions
  - OpenTofu
  - AWS
  - Loeng
---

# Loeng: CI/CD ja OpenTofu pilves

4\. kohtumisel lõi OpenTofu masinad Proxmoxis ja enne muudatust lugesid plaani ise. 5. kohtumisel hoidis Kubernetes rakendust töös ja Argo CD tõi muudatused Gitist. Mõlemal korral käivitas kontrolli inimene. Täna kirjeldad kontrolli ja tarne konveierina, mis käivitub iga muudatuse järel ise, ning viid sama taristu koodi pilve.

??? abstract "Õpiväljundid"

    Pärast loengut ja praktikumi oskad:

    - selgitada, mis probleemi lahendab pidev integratsioon ja mida õnnestunud kontroll tõendab;
    - eristada pidevat tarnimist ja pidevat paigaldust ning push- ja pull-mudelit;
    - kirjeldada, kuidas taristu kood läbib konveieri: plaan pull request'is, muudatus pärast liitmist;
    - selgitada, kuidas konveier saab pilves õigused ilma püsiva võtmeta;
    - võrrelda viise, kuidas uus versioon tootmisse viiakse ja tagasi võetakse;
    - nimetada konveieri peamised turvariskid.

## 1. Pidev integratsioon

### Kuidas muudatus tavaliselt serverisse jõuab

Väikeses meeskonnas ehitab arendaja rakenduse oma arvutis ja saadab tulemuse administraatorile. Administraator kopeerib selle serverisse, taaskäivitab teenuse ja vaatab brauserist, kas leht avaneb. Testid jäävad sageli käivitamata, sest muudatus oli „ainult üks rida“. Arendaja arvutis on teised versioonid ja seaded kui serveris, nii et sama kood võib seal käituda teisiti.

Kui mitu inimest muudab sama koodi, tuleb nende muudatused kokku panna. Seda nimetatakse **integratsiooniks**. Kui muudatusi kogutakse nädalaid ja pannakse kokku korraga, tekib palju konflikte ning viga võib olla ükskõik millises neist. Mida harvem integreeritakse, seda raskem on leida, milline muudatus asja katki tegi.

### Integreeri sageli, kontrolli automaatselt

**Pidev integratsioon** (continuous integration, CI) tähendab, et iga muudatus ehitatakse ja kontrollitakse kohe pärast seda, kui see repositooriumisse jõuab. Ehitus käib alati sama käsuga ja puhtas keskkonnas, mitte arendaja arvutis. Martin Fowler kirjeldab CI-d tavana, kus iga arendaja integreerib oma töö vähemalt kord päevas ja iga integratsiooni kontrollib automaatne ehitus ([Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)). Viga, mis leitakse kümne minuti pärast, puudutab ühte commit'i.

Konveieriga näeb sama töö välja nii: arendaja teeb push'i, GitHub ehitab ja kontrollib rakenduse uues virtuaalmasinas ning näitab tulemust commit'i juures. Iga sammu logi jääb alles ja tulemust näeb kogu meeskond.

Kõiki automaatseid samme koos nimetatakse **konveieriks** (pipeline). Mõte on sama, mis 1. kohtumisel Ansible'iga: käsitsi tehtud sammud kirjutatakse koodiks, mida saab üle vaadata ja mis käib iga kord ühtemoodi.

<figure markdown="span">
  ![Neli kaarti: lähtekood (Git, GitHub, GitLab), ehitus ja test (GitHub Actions, Maven, Trivy), väljalase (Docker, ghcr.io) ja paigaldus (OpenTofu, Kubernetes, Argo CD). Kolm esimest on pidev integratsioon arenduses, viimane pidev tarne tootmisse](assets/k06_t_cicd_kaardid.png)
  <figcaption>Joonis 6.1. CI ja CD etapid ning tööriistad (Talvik, 2026). Logod: Simple Icons, kaubamärgid kuuluvad omanikele.</figcaption>
</figure>

### GitHub Actionsi töövoog

GitHubis teeb seda **GitHub Actions**. Konveier kirjeldatakse YAML-failina kaustas `.github/workflows/`, nii et ka konveier on kood ja selle muudatus vaadatakse üle nagu iga teine muudatus ([GitHub Actionsi mõisted](https://docs.github.com/en/actions/get-started/understand-github-actions)).

- **Töövoog** (workflow) on üks YAML-fail.
- **Sündmus** (`on:`) ütleb, millal töövoog käivitub, näiteks iga push'i järel.
- **Töö** (`jobs:`) on sammude rühm, mis töötab ühes masinas.
- **Runner** (`runs-on:`) on see masin. `ubuntu-latest` tähendab GitHubi uut virtuaalmasinat, mis kustutatakse pärast tööd.
- **Samm** on kas käsk (`run:`) või teise autori valmis kirjutatud tegevus ehk **action** (`uses:`).

```yaml title=".github/workflows/kontroll.yml"
on: push
jobs:
  kontroll:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - run: tofu fmt -check
```

Ülesehitus on sama mis Ansible'i playbook'il: playbook vastab töövoole, play tööle, `hosts:` runnerile ja moodul action'ile. Pikem selgitus on GitHub Actionsi [lisaloengus](../ci/loeng.md).

??? note "Levinud eksiarvamus: CI on GitHub Actions"

    **Arvatakse:** pidev integratsioon tähendab, et repositooriumis on GitHub Actionsi töövoog.

    **Miks see tundub õige:** tööriista seadistamine on nähtav ja selge töö, tava ei ole.

    **Tegelikult:** CI on töötava. Kui harud elavad nädalaid ja ebaõnnestunud kontrolli keegi ei vaata, on töövoog olemas, aga pidevat integratsiooni ei ole. Sama tava toimib ka GitLab CI või Jenkinsiga.

### Lühikesed harud ja kaitstud põhiharu

CI eeldab, et harud on lühikesed ja liidetakse põhiharusse sama päeva jooksul ([trunk-based development](https://trunkbaseddevelopment.com/)). Kui haru elab kaks nädalat, kontrollib konveier küll iga push'i, aga integreeritakse ikka harva ja suurte tükkidena.

Põhiharu peale ehitab kogu meeskond, seega peavad kontrollid seal alati õnnestuma. GitHubis hoiab seda **haru kaitse** (branch protection): liitmine on keelatud, kuni kontroll on õnnestunud ja teine inimene on muudatuse üle vaadanud ([kaitstud harud](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)).

??? info "Süvenemiseks: CI ajalugu"

    Mõistet *continuous integration* kasutas Grady Booch 1991. aastal. Tavaks muutis selle 1990. aastate lõpus Extreme Programming, kus kood pandi kokku mitu korda päevas. Üks esimesi CI-servereid oli ThoughtWorksi CruiseControl (2001). Kohsuke Kawaguchi tegi Sunis Hudsoni (2005), mis nimetati 2011. aastal ümber Jenkinsiks. Samal aastal alustas Travis CI, mis ehitas GitHubi repositooriume pilves. GitHub Actions tõi CI otse GitHubi 2019. aastal ja GitLabis on samaks otstarbeks GitLab CI.

    Enne CI-servereid oli levinud öine ehitus: ajastatud skript ehitas kell kaks öösel kõik päeva muudatused korraga. Tulemus tuli järgmisel hommikul kõigi muudatuste kohta korraga ja ehitusmasina keskkonda muudeti aastate jooksul käsitsi.

**Leia viga.** Meeskond tahab CI-d ja seadistas ehitusserveris järgmise cron-rea. Ehitus käib igal ööl ja logi läheb faili, mida keegi ei ava. Miks see ei ole pidev integratsioon?

```text
0 2 * * * cd /srv/labseis && git pull && mvn package > /var/log/build.log
```

??? success "Vastus"

    **Mida taheti:** iga muudatus kontrollitakse kohe ja viga leitakse siis, kui see puudutab üht commit'i.

    **Mis oli valesti:** ehitus käib kord ööpäevas kõigi päeva muudatuste kohta korraga. Tulemus jõuab inimeseni alles siis, kui keegi logi avab.

    **Õige:** ehitus ja kontrollid käivituvad iga push'i ja pull request'i järel ning tulemus on näha commit'i juures.

    **Miks:** CI väärtus on lühike tagasiside. Öine ehitus leiab sama vea, aga põhjuse otsimine algab kümnete muudatuste seast.

## 2. Mida kontroll tõendab

### Kontroll kontrollib ainult kirja pandut

Konveieri tulemust usaldatakse rohkem kui inimese pilku, seega peab teadma, mida see tegelikult tõendab.

Konveier kontrollib vormingut ja süntaksit, käivitab testid ja turvaskänni ning ehitab image'i. Õnnestunud kontroll tõendab ainult seda, et kirja pandud kontrollid läksid läbi. Kui keegi pole kirjutanud kontrolli avatud pordi kohta, läbib tulemüüri reegel, mis avab andmebaasi kogu internetile, konveieri ilma veateateta.

### Kiire tagasiside

Kontrolli väärtus on kiire tagasiside. Kui tulemust tuleb oodata pool tundi, hakkavad inimesed muudatusi kokku koguma ja kontrollist mööda minema. **Testpüramiid** soovitab palju väikeseid ja kiireid teste, vähem teenuste koostööd kontrollivaid teste ning väga vähe aeglaseid teste, mis käivad läbi kogu kasutaja tee ([Martin Fowler, Test Pyramid](https://www.martinfowler.com/bliki/TestPyramid.html)).

### Taristu koodi kontroll

4\. kohtumisel käivitasid vormingu ja süntaksi kontrolli käsitsi enne plaani. Konveieris käivituvad need iga muudatuse järel. Lisaks loeb **staatiline analüüs** koodi ja leiab ohtlikud seaded enne, kui midagi luuakse: avatud pordid, krüpteerimata kettad, puuduvad sildid. Selleks on tööriistad nagu Checkov ja Trivy ([Trivy taristu koodi kontroll](https://trivy.dev/docs/dev/guide/scanner/misconfiguration/)). Kumbki ei vaja pilve volitusi, sest loeb ainult faile. Skänner leiab, aga otsustab inimene.

??? note "Levinud eksiarvamus: õnnestunud konveier tähendab, et muudatus on korras"

    **Arvatakse:** kui konveier lõpeb veata, võib muudatuse tootmisse viia.

    **Miks see tundub õige:** konveier näeb välja nagu tervikkontroll ja selle tulemus on üks märk.

    **Tegelikult:** konveier kontrollib ainult seda, mis on kontrolliks kirja pandud. Avatud port, vale masina tüüp või loogikaviga läheb läbi, kui keegi pole selle kohta kontrolli kirjutanud. Seepärast loeb teine inimene enne liitmist muudatuse ja plaani läbi.

**Leia viga.** [Üks õpetus](https://dev.to/destinyobs/automating-cloud-deployments-aws-terraform-docker-and-cicd-3i1n) lõpetab GitHub Actionsi töövoo sammuga, mille käsu lõpus on `|| true`. Konveier lõpeb alati õnnestunult. Mis on valesti?

??? success "Vastus"

    **Mida taheti:** et konveier ei katkeks, kui konteineri käivitamine annab hoiatuse.

    **Mis oli valesti:** `|| true` muudab iga vea õnnestumiseks. Ka siis, kui rakendus ei käivitunud, näitab konveier, et kõik on korras.

    **Õige:** konveier peab vea korral peatuma. Kui mõni hoiatus on oodatud, kontrollitakse just seda hoiatust, mitte ei peideta kõiki vigu.

    **Miks:** kontroll, mis ei saa ebaõnnestuda, ei kontrolli midagi.

## 3. Tarne ja paigaldus

### Artefakt ehitatakse üks kord

CI tulemus on **artefakt**: fail, mille ehitus tootis, näiteks image. Artefakt ehitatakse üks kord ja sama artefakt läbib testid, staging'u ja tootmise. Jez Humble ja David Farley kirjeldasid seda 2010. aasta raamatus *Continuous Delivery* ([peatükk raamatust](https://www.informit.com/articles/article.aspx?p=1621865&seqNum=3)). Kui igas etapis ehitada uuesti, võib vahepeal muutuda mõni sõltuvus ja tootmises ei ole see, mida testiti.

### Pidev tarnimine ja pidev paigaldus

**Pidev tarnimine** (continuous delivery) tähendab, et iga kontrollitud artefakt on valmis tootmisse minema ja otsuse teeb inimene. **Pidev paigaldus** (continuous deployment) jätab inimese otsuse ära: iga kontrollitud muudatus jõuab ise tootmisse ([Atlassian, CI vs CD](https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment)). Mõlemat lühendatakse CD-ks.

??? note "Tabel 6.1. Pidev tarnimine ja pidev paigaldus"

    | | Pidev tarnimine | Pidev paigaldus |
    |---|---|---|
    | Kes otsustab tootmisse minekut | inimene | konveier |
    | Millal | kui meeskond otsustab | iga kontrollitud muudatus |
    | Sobib | pank, avalik sektor, kinnitust nõudvad muudatused | põhjalike testide ja kiire tagasivõtuga meeskonnad |

<figure markdown="span">
  ![ByteByteGo joonis: arendaja töötab harus, push saadab koodi Jenkinsile, CI leiab vea, parandus, CI õnnestub, ülevaatus, liitmine main'i, CI main'is, image registrisse ja paigaldus Kubernetese klastrisse](assets/k06_bytebytego_cicd.png)
  <figcaption>Joonis 6.2. CI/CD töövoog harust tootmisse. Allikas: <a href="https://blog.bytebytego.com/p/a-crash-course-in-cicd">ByteByteGo, A Crash Course in CI/CD</a>.</figcaption>
</figure>

### Push ja pull

5\. kohtumisel nägid tarne kahte viisi. **Push-mudelis** saadab konveier muudatuse klastrisse või pilve ja hoiab selleks volitusi. **Pull-mudelis** ehk **GitOpsis** toob klastris töötav agent, näiteks Argo CD, muudatuse Gitist ise ja konveier klastri volitusi ei vaja. Agent võrdleb Gitis kirjeldatud olekut pidevalt tegelikuga ([OpenGitOps](https://opengitops.dev/)).

??? note "Tabel 6.2. CI/CD tööriistad"

    | Tööriist | Mudel | Kus töötab | Mille poolest eristub |
    |---|---|---|---|
    | GitHub Actions | push | GitHubi pilv või oma runner | töövoog on repositooriumis, palju valmis action'eid |
    | GitLab CI | push | GitLab või oma runner | konveier, register ja keskkonnad ühes tootes |
    | Jenkins | push | oma server | vanim ja väga paindlik, haldus on oma kaela |
    | Argo CD | pull | Kubernetese klastris | veebiliides, näitab erinevust Giti ja klastri vahel |
    | Flux | pull | Kubernetese klastris | ilma liideseta, kõik Kubernetese ressurssidena |

??? note "Levinud eksiarvamus: pidev paigaldus tähendab, et tootmisse läheb kontrollimata kood"

    **Arvatakse:** kui inimene ei kinnita, jõuab tootmisse kõik, mis keegi kirjutas.

    **Miks see tundub õige:** inimese kinnitus tundub ainus turvavõrk.

    **Tegelikult:** pidevas paigalduses on kinnituse asemel põhjalikud automaatsed testid, järkjärguline levik ja kiire tagasivõtt. Kontrolli on rohkem, ainult see on automaatne.

??? info "Süvenemiseks: tarnimisest GitOpsini"

    2009\. aastal toimus Belgias Gentis esimene DevOpsDays ([DevOpsDays](https://devopsdays.org/about/)), kust levis mõte, et arendajad ja administraatorid vastutavad tarne eest koos. 2010. aastal kirjeldasid Humble ja Farley konveierit, mis viib muudatuse commit'ist tootmiseni. 2017. aastal tõi Weaveworks käibele mõiste GitOps.

??? question "Kontrolli ennast"

    1. Pank nõuab, et iga tootmismuudatuse kinnitab inimene. Kas sobib pidev tarnimine või pidev paigaldus?
    2. Konveier ehitab image'i uuesti enne staging'ut ja uuesti enne tootmist. Mis on selle oht?

    ??? success "Vastus"

        1. Pidev tarnimine: artefakt on valmis, tootmisse viimise otsustab inimene.
        2. Tootmises ei ole sama image, mida testiti.

## 4. Taristu konveieris

### Sama OpenTofu, teine provider

4\. kohtumisel kirjutasid koodi Proxmoxi **provider'iga**. Pilve jaoks vahetub provider, aga keel, plaan ja state jäävad samaks. Proxmoxi malli asemel on AWS-is mall **AMI** ning mälu ja protsessori asemel valitakse **masina tüüp**. Pilves on igal ressursil tunnihind, seega mida kood lõi, selle kood ka kustutab. EC2, IAM ja Session Manager on lähemalt Pilveteenuste kursuse [EC2 loengus](https://hkhk-pilv.github.io/pilveteenused/k01/loeng-ec2/).

### State ühises hoidlas

4\. kohtumisel oli state control node'i kaustas ja loengus oli lause, et meeskonnas hoitakse seda ühises hoidlas koos lukuga. Konveieris on see kohustuslik, sest konveier ja inimesed peavad lugema sama state'i. AWS-is on hoidla S3 bucket ja lukk takistab kahte samaaegset muudatust ([OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/)). Kui sama kood teenib mitut keskkonda, hoiab **Terragrunt** nende state'i seaded ühes failis ([Terragrunt](https://terragrunt.gruntwork.io/docs/)).

### Plaan pull request'is, muudatus pärast liitmist

Taristu koodi puhul on artefakt plaan. 4. kohtumisel lugesid plaani ise enne muutmist. Konveieris teeb plaani konveier igale pull request'ile ja teine inimene loeb koodi ja plaani koos. Muudatus rakendatakse alles pärast liitmist põhiharusse, nii et põhiharu kirjeldab alati seda, mis pilves töötab ([Gruntwork](https://www.gruntwork.io/blog/terragrunt-guides-continuous-integration-with-terragrunt-guide), [Terramate](https://terramate.io/rethinking-iac/mastering-terraform-workflows-apply-before-merge-vs-apply-after-merge/)).

Plaan vananeb. Kui pull request ootab päeva, võib keegi vahepeal pilves midagi käsitsi muuta. 4. kohtumisel nimetati seda triiviks. Konveier võib plaani teha ka ajakava järgi ja anda teada, kui tegelik olek erineb koodist.

### Näide: üks taristu muudatus konveieris

Järgmine näide käib läbi kõik eelnevad sammud ühe muudatusega. Arendaja tahab veebiserveri masina suuremaks teha ja muudab koodis masina tüübi `t3.small` asemel `t3.medium`.

1. **Haru ja push.** Muudatus tehakse lühikeses harus ja saadetakse GitHubi. Push käivitab töövoo.
2. **Kiired kontrollid.** Runner kontrollib vormingut ja süntaksit ning staatiline analüüs vaatab, kas muudatus avab midagi ohtlikku. See võtab alla minuti.
3. **Plaan pull request'is.** Konveier logib lugemisõigusega rolli alla ja teeb plaani. Plaan näitab ühte muudatust: `Plan: 0 to add, 1 to change, 0 to destroy.` Masina tüübi muutmiseks peatab AWS masina ja käivitab selle uuesti ([AWS-i provider, `instance_type`](https://search.opentofu.org/provider/hashicorp/aws/latest/docs/resources/instance)).
4. **Ülevaatus.** Teine inimene loeb koodi ja plaani koos. Ta teab, et peatamine katkestab teenuse mõneks minutiks, ja otsustab, et muudatus tehakse õhtul.
5. **Liitmine ja muudatus.** Pärast liitmist põhiharusse teeb muutmisõigusega roll plaani uuesti, sest vahepeal võis pilves midagi muutuda, ja rakendab selle.
6. **Kontroll pärast muudatust.** Konveier kontrollib, et veebileht vastab. Kui ei vasta, võetakse eelmine versioon koodist ja see läbib sama tee.

Kõigis sammudes teeb masin kordamist vajava töö ja inimene teeb otsuse. Kui sama muudatus oleks tehtud konsoolis, ei oleks jäänud jälge, kes, millal ja miks masinat muutis, ja järgmine plaan oleks näidanud triivi.

### Konveieri õigused pilves

4\. kohtumisel oli Proxmoxi token keskkonnamuutujas, sest koodis oleks see jäänud Giti ajalukku. AWS-i püsiv võti on samasugune: kehtib igavesti ja annab omaniku kõik õigused.

Turvalisem on **ajutine volitus**, mis aegub mõne tunni pärast ise. Konveier saab selle **OIDC** (OpenID Connect) kaudu. OIDC on standard, millega üks süsteem tõendab teisele, kes on päringu tegija: GitHub tõendab AWS-ile, millisest repositooriumist ja harust töö tuleb, ja AWS annab tunniks rolli õigused ([GitHubi OIDC AWS-iga](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)). 

Rolli õigused valitakse **vähimate õiguste** põhimõtte järgi: igaüks saab ainult need õigused, mida tema töö vajab ([IAM-i soovitused](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)). Plaani tegev roll vajab ainult lugemisõigust, muutmisõigusega roll töötab ainult põhiharus.

<figure markdown="span">
  ![Kolm veergu. Inimene logib sisse ja saab ajutised volitused, millega OpenTofu loob ressursid. GitHub Actionsi töö saab IAM-rollist tunniks volitused ja plaan loeb pilve. Haldaja jõuab Session Manageri kaudu EC2 masinasse ilma SSH-ta](assets/k06_t_aws_oigused.png)
  <figcaption>Joonis 6.3. Kust inimene, konveier ja haldus saavad õigused (Talvik, 2026). Ikoonid: AWS Architecture Icons, GitHub: Simple Icons.</figcaption>
</figure>

??? note "Levinud eksiarvamus: OIDC on GitHubi salvestatud salasõna"

    **Arvatakse:** kuskil GitHubi seadetes on ikkagi AWS-i võti, ainult peidetud.

    **Miks see tundub õige:** seadistamisel lisatakse GitHubi rolli nimi ja kõik tundub sarnane saladuse lisamisega.

    **Tegelikult:** GitHubis ei ole AWS-i võtit. Iga töö saab GitHubilt allkirjastatud tõendi ja AWS kontrollib allkirja ning rolli tingimust. Rolli nimi ei ole saladus: ilma õige repositooriumi tõendita sellega midagi teha ei saa.

**Leia viga.** Arendaja tahab, et GitHub Actions saaks masinaid luua, ja kirjutab oma AWS-i võtme töövoofaili:

```yaml
env:
  AWS_ACCESS_KEY_ID: AKIA...
  AWS_SECRET_ACCESS_KEY: wJalr...
```

??? success "Vastus"

    **Mida taheti:** anda konveierile õigus pilves masinaid luua.

    **Mis oli valesti:** võti on Gitis ja jääb sinna ka pärast kustutamist. See kehtib igavesti ja annab arendaja kõik õigused.

    **Õige:** roll ainult vajalike õigustega, mida tohib kasutada ainult see repositoorium OIDC kaudu.

    **Miks:** ajutine volitus aegub ise. Lekkinud püsiv võti on kasulik igavesti.

## 5. Viga tootmises

### Kui viga jõuab tootmisse

Iga viga ei jää konveieris kinni. Vea hind sõltub sellest, kui kiiresti seda märgatakse ja kui kiiresti saab selle tagasi võtta. 5. kohtumisel nägid esimest viisi: rolling update vahetab pod'id järk-järgult ja readinessProbe ei lase mittevalmis pod'ile päringuid saata.

### Kolm levinud viisi

=== "Blue/green"

    Kõrvuti on kaks ühesugust keskkonda. Uus versioon läheb ootel keskkonda ja liiklus suunatakse sinna alles pärast kontrolli. Tagasivõtt on liikluse tagasisuunamine ([Martin Fowler, Blue Green Deployment](https://martinfowler.com/bliki/BlueGreenDeployment.html)).

=== "Canary"

    Uus versioon saab alguses väikese osa liiklusest. Kui vigade arv ja vastuseaeg on korras, saab see järk-järgult rohkem. Kui ei ole, puudutab viga ainult väikest osa kasutajatest ([Martin Fowler, Canary Release](https://martinfowler.com/bliki/CanaryRelease.html)).

=== "Funktsioonilüliti"

    Kood on serveris, aga uus funktsioon lülitatakse sisse hiljem ja sama kiiresti välja. Nii eraldub **paigaldus**, kus kood jõuab serverisse, **väljalaskest**, kus kasutaja näeb uut funktsiooni ([Martin Fowler, Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)).

Taristu muudatus võetakse tagasi samamoodi, nagu see tehti: koodi eelmine versioon läbib konveieri uuesti. GitOpsis tähendab tagasivõtt Giti commit'i tühistamist.

??? question "Kontrolli ennast"

    1. Uus versioon võib aeglustada andmebaasipäringuid, aga seda on näha ainult kasutajate tegeliku liikluse all. Kas sobib paremini blue/green või canary?
    2. Mille poolest erineb paigaldus väljalaskest?

    ??? success "Vastus"

        1. Canary: aeglustus ilmneb esmalt väikesel osal kasutajatest ja uue versiooni saab enne laiemat levikut peatada.
        2. Paigalduses jõuab kood serverisse, väljalaskes näeb kasutaja uut funktsiooni. Funktsioonilüliti võimaldab need eraldada.

## 6. Konveier kui ründepind

### Miks konveier on sihtmärk

Konveieril on õigused registrisse, pilve ja tootmisse. Kes konveieri üle võtab, saab need õigused. Konveier on samuti tootmissüsteem: kui CI-server või register on maas, ei jõua tootmisse ükski muudatus ega parandus. OWASP koostas CI/CD kümme suurimat riski ([OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)).

??? note "Tabel 6.3. OWASP CI/CD kümme riski"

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

Haru kaitse katab riski 1. Ajutised volitused ja vähimad õigused katavad riskid 2, 5 ja 6.

### Kolmanda osapoole action'id

Töövoog kasutab teiste kirjutatud action'eid. 19. märtsil 2026 avaldas ründaja varastatud volitustega Trivy pahatahtliku versiooni ja suunas 76 Trivy GitHub Actionsi tag'i 77-st koodile, mis varastas konveierist volitusi ([Trivy turvateade](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)). Kaitstud olid konveierid, mis viitasid action'ile commit'i räsiga, sest räsi ei saa ümber suunata. Artefakti päritolu kirjeldamiseks on raamistik **SLSA**: iga artefakti juures on kirje, kes, millest ja millise konveieriga selle ehitas ([SLSA tasemed](https://slsa.dev/spec/v1.1/levels)).

### Hea konveier

Hea konveier on kiire, annab iga kord sama tulemuse ja selle tulemust mõistab iga meeskonnaliige. Google'i uurimisrühm DORA mõõdab tarnet viie näitajaga: muudatuse teekonna aeg commit'ist tootmiseni, paigalduste sagedus, taastumise aeg, ebaõnnestunud paigalduste osa ja plaanimata paigalduste osa ([DORA näitajad](https://dora.dev/guides/dora-metrics-four-keys/)). Uuringute järeldus on, et kiirus ja stabiilsus ei ole vastandid: väike muudatus on lihtne kontrollida ja lihtne tagasi võtta.

??? question "Kontrolli ennast"

    1. Töövoog kasutab action'it kujul `aquasecurity/trivy-action@v1`. Miks kaitseks commit'i räsi tag'i asemel?
    2. Miks peab konveierit hoidma sama hoolikalt kui tootmissüsteemi?

    ??? success "Vastus"

        1. Tag'i saab ümber suunata teisele koodile, räsi mitte. Räsiga viidatud action jääb samaks ka siis, kui keegi tag'i muudab.
        2. Konveieril on õigused registrisse, pilve ja tootmisse. Kes konveieri üle võtab, saab need õigused, ja kui konveier ei tööta, ei jõua tootmisse ka parandused.

??? abstract "Kokkuvõte"

    | Teema | Põhimõte |
    |---|---|
    | pidev integratsioon | iga muudatus kontrollitakse kohe, puhtas keskkonnas, lühikesed harud |
    | kontroll | tõendab ainult kirja pandut, peab olema kiire ja vea korral peatuma |
    | tarne | artefakt ehitatakse üks kord; tarnimine inimese otsusega, paigaldus ise; push või pull |
    | taristu konveieris | ühine state lukuga, plaan pull request'is, muudatus pärast liitmist |
    | õigused | ajutised volitused OIDC kaudu, vähimad õigused |
    | viga tootmises | blue/green, canary, funktsioonilüliti, tagasivõtt koodiga |
    | turvalisus | konveier on tootmissüsteem ja ründe sihtmärk |

??? info "Loe juurde"

    [GitHub Actionsi lisaloeng](../ci/loeng.md) · [Pilveteenuste EC2 loeng](https://hkhk-pilv.github.io/pilveteenused/k01/loeng-ec2/)
