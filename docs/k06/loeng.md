---
tags:
  - CI/CD
  - GitHub Actions
  - OpenTofu
  - AWS
  - Loeng
---

# Loeng: CI/CD ja OpenTofu pilves

4\. kohtumisel lõi OpenTofu masinad Proxmoxis ja plaani luges inimene. 5. kohtumisel hoidis Kubernetes rakendust töös ja Argo CD tõi muudatused Gitist. Mõlemal korral käivitas kontrolli keegi käsitsi. Töökohal peab sama töö toimuma ka siis, kui keegi ei vaata, ja siis tekib küsimus: **kes ütleb, et muudatus on piisavalt hea, et see ilma inimeseta tootmisse jõuaks?** Loeng käib läbi kuus sammu selle vastuse poole: kontroll, selle piirid, tarne, taristu, viga tootmises ja töövoog ise.

??? abstract "Õpiväljundid"

    Pärast loengut ja praktikumi oskad:

    - selgitada, mis probleemi lahendab pidev integratsioon ja mida õnnestunud kontroll tõendab;
    - eristada pidevat tarnimist ja pidevat paigaldust ning push- ja pull-mudelit;
    - kirjeldada, kuidas taristu kood läbib töövoo: plaan muudatustaotluses (pull request), muudatus pärast ühendamist;
    - selgitada, kuidas töövoog saab pilves õigused ilma püsiva võtmeta;
    - võrrelda viise, kuidas uus versioon tootmisse viiakse ja tagasi võetakse;
    - selgitada, kuidas töövoog skannib koodi automaatselt.

## 1. Töötab minu arvutis

Väikeses meeskonnas ehitab arendaja rakenduse oma arvutis ja saadab tulemuse administraatorile. Administraator kopeerib selle serverisse, taaskäivitab teenuse ja vaatab brauserist, kas leht avaneb. Testid jäävad sageli käivitamata, sest muudatus oli „ainult üks rida“. Arendaja arvutis on teised versioonid ja seaded kui serveris, nii et sama kood võib seal käituda teisiti.
{ .osa-algus }

Kui sama koodi muudab mitu inimest, tuleb nende muudatused kokku panna. Seda nimetatakse **integratsiooniks**. Kui muudatusi kogutakse nädalaid ja pannakse kokku korraga, tekib palju konflikte ja viga võib olla ükskõik millises neist. Mida harvem integreeritakse, seda raskem on leida, milline muudatus asja katki tegi.

**Pidev integratsioon** (continuous integration, CI) pöörab selle ümber: iga muudatus ehitatakse ja kontrollitakse kohe, kui see repositooriumisse jõuab. Ehitus käib alati sama käsuga ja puhtas keskkonnas, mitte arendaja arvutis. Martin Fowler kirjeldab CI-d tavana, kus iga arendaja integreerib oma töö vähemalt kord päevas ja iga integratsiooni kontrollib automaatne ehitus ([Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)). Viga, mis leitakse kümne minuti pärast, puudutab ühte commit'i.

Töövooga näeb see välja nii: arendaja teeb push'i, GitHub ehitab ja kontrollib rakenduse uues virtuaalmasinas ning näitab tulemust commit'i juures. Iga sammu logi jääb alles ja tulemust näeb kogu meeskond. Kõiki automaatseid samme koos nimetatakse **töövooks** (pipeline, varem ka konveier). Mõte on sama, mis 1. kohtumisel Ansible'iga: käsitsi tehtud sammud kirjutatakse koodiks, mida saab üle vaadata ja mis käib iga kord ühtemoodi.

CI leiab vead, mida oma arvutis ei märka ([TalTech, pideva integratsiooni sissejuhatus](https://materials.pages.taltech.ee/icd0011/materials/build-tools/ci-cd)).

- **„Minu masinas töötab“ vead.** CI server on puhas keskkond, kus ei ole ühe arendaja seadeid ega vanu faile.
- **Unustatud failid.** Fail, mis jäi commit'imata, on arendaja kaustas olemas, aga CI-s mitte, ja ehitus ebaõnnestub kohe.
- **Versioonikonfliktid.** Kui kahel arendajal on arvutis sama tööriista eri versioon, näitab CI, millist versiooni projekt tegelikult vajab.
- **Katkised ühendamised.** Kaks haru võivad kumbki eraldi töötada, aga koos mitte. CI kontrollib ühendatud tulemust.

CI ei asenda kontrolli oma arvutis. Viis minutit töövoo tulemust oodata on aeglasem kui sama käsk enne push'i ise käivitada. CI on turvavõrk.

### Töövoo etapid

Tüüpiline töövoog koosneb neljast etapist ([TalTech, CI/CD töövoog](https://materials.pages.taltech.ee/icd0011/materials/deployment/ci-cd-pipeline/)).

1. **Ehitus** (build). Lähtekood kompileeritakse ja sõltuvused tuuakse kohale.
2. **Testimine** (test). Käivitatakse ühiktestid, integratsioonitestid ja muud kontrollid.
3. **Pakendamine** (package). Luuakse paigaldatav artefakt, näiteks Dockeri tõmmis.
4. **Paigaldus** (deploy). Artefakt viiakse sihtkeskkonda ja käivitatakse uus versioon.

Järgmine etapp käivitub ainult siis, kui eelmine õnnestus. Ebaõnnestunud test peatab töövoo enne paigaldust. Kaks esimest etappi on CI ja kaks viimast CD.

<figure markdown="span">
  ![CI/CD neli etappi: lähtekood (Git, GitHub, GitLab), ehitus ja test (GitHub Actions, Maven, Trivy), väljalase (Docker, ghcr.io), paigaldus (OpenTofu, Kubernetes, Argo CD). CI katab etapid 1–2. Pidev tarne katab 1–3 ja tootmisse paigaldab inimene. Pidev paigaldus katab kõik neli automaatselt](assets/k06_t_cicd_kaardid.png)
  <figcaption>Joonis 6.1. CI, pidev tarne ja pidev paigaldus (Talvik, 2026).</figcaption>
</figure>

GitHubis teeb seda **GitHub Actions**. Töövoog kirjeldatakse YAML-failina kaustas `.github/workflows/`, nii et ka töövoog on kood ja selle muudatus vaadatakse üle nagu iga teine muudatus ([GitHub Actionsi mõisted](https://docs.github.com/en/actions/get-started/understand-github-actions)). Fail on **töövoog** (workflow). Selle `on:` ütleb, millal töövoog käivitub, näiteks iga push'i järel. `jobs:` all on **tööd**, sammude rühmad, millest igaüks töötab ühes masinas, ja `runs-on:` nimetab selle masina ehk **runneri**. `ubuntu-latest` tähendab GitHubi uut virtuaalmasinat, mis kustutatakse pärast tööd. Iga **samm** on kas käsk (`run:`) või teise autori valmis tegevus ehk **action** (`uses:`).

```yaml title=".github/workflows/kontroll.yml"
on: push
jobs:
  kontroll:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - run: tofu fmt -check
```

Ülesehitus on sama mis Ansible'i playbook'il: playbook vastab töövoole, play tööle, `hosts:` runnerile ja moodul action'ile. Pikem selgitus on [lisaloengus](../ci/loeng.md).

### Salajased väärtused

Töövoog vajab sageli paroole, API võtmeid ja tokeneid. Need ei tohi sattuda lähtekoodi, Gitis olevatesse konfiguratsioonifailidesse ega töövoo logidesse, sest kõik Giti lisatu jääb ajalukku alles ka pärast kustutamist. GitHubis on selleks hoidla, mille leiab repositooriumi seadetest **Settings → Secrets and variables → Actions → Repository secrets**. Töövoos viidatakse väärtusele nime järgi ja GitHub peidab selle logides automaatselt. GitLabis on sama asi nimega CI/CD Variables.

```yaml
- name: Logi registrisse
  run: docker login ghcr.io -u kasutaja -p ${{ secrets.REGISTRI_TOKEN }}
```

### Muudatustaotlus ja main haru

Hästi üles ehitatud töövoog käivitab eri etapid sõltuvalt sellest, mis selle käivitas.

- **Muudatustaotlus** (pull request). Käivituvad ainult ehitus ja testid. Paigaldust ei toimu, sest muudatus ei ole veel üle vaadatud.
- **Push main harusse.** Käivituvad ehitus, testid, pakendamine ja paigaldus. Kood on üle vaadatud ja ühendatud, seega võib selle paigaldada.

```yaml
on:
  pull_request:
    branches: [main]      # kontroll enne ühendamist
  push:
    branches: [main]      # pärast ühendamist

jobs:
  deploy:
    if: github.ref == 'refs/heads/main'   # paigaldus ainult main harust
```

### Ebaõnnestunud töövoo silumine

Töövood lähevad katki ja see on tavaline. Vea leiab repositooriumi vahelehelt **Actions**, kus tuleb valida ebaõnnestunud käivitus, selle seest ebaõnnestunud töö ja siis ebaõnnestunud samm. Veateade on tavaliselt logi viimastel ridadel.

1. **Loe veateadet.** Paljud vead ütlevad probleemi otse välja, näiteks `permission denied` või `command not found`.
2. **Korda sama käsku oma masinas.** Kui see ebaõnnestub ka seal, on viga koodis ja töövoog tegi oma töö õigesti.
3. **Vaata, mis muutus.** Kui töövoog varem töötas, näitab `git diff` viimase õnnestunud commit'i ja praeguse vahel sageli põhjuse.
4. **Ära peida ebastabiilset sammu uuesti proovimise taha.** Kui töövoog vahel õnnestub ja vahel mitte, tuleb leida põhjus.

| Veateade | Tõenäoline põhjus |
|---|---|
| `Permission denied` | skriptil puudub käivitusõigus või kasutajal pole õigust |
| `command not found` | tööriist ei ole runneris paigaldatud, sest iga töö algab tühjas masinas |
| Testid õnnestuvad oma arvutis, aga mitte töövoos | kõvasti sisse kirjutatud rada või puuduv keskkonnamuutuja |

Siin on kerge eksida ühes kohas: CI ei ole GitHub Actions. Tööriista seadistamine on nähtav töö ja seetõttu tundub, et CI on olemas, kui repositooriumis on töövoog. Tegelikult on CI tava. Kui harud elavad nädalaid ja ebaõnnestunud kontrolli keegi ei vaata, on töövoog olemas, aga pidevat integratsiooni ei ole. Sama tava toimib ka GitLab CI või Jenkinsiga.

Tava eeldab lühikesi harusid, mis ühendatakse main harusse sama päeva jooksul ([trunk-based development](https://trunkbaseddevelopment.com/)). Kahenädalase haru puhul kontrollib töövoog küll iga push'i, aga integreeritakse ikkagi harva ja suurte tükkidena. Main haru peale ehitab kogu meeskond, seepärast peavad kontrollid seal alati õnnestuma. GitHubis hoiab seda **haru kaitse** (branch protection): ühendamine on keelatud, kuni kontroll on õnnestunud ja teine inimene on muudatuse üle vaadanud ([kaitstud harud](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)).

??? info "Süvenemiseks: CI ajalugu"

    Mõistet *continuous integration* kasutas Grady Booch 1991. aastal. Tavaks muutis selle 1990. aastate lõpus Extreme Programming, kus kood pandi kokku mitu korda päevas. Üks esimesi CI-servereid oli ThoughtWorksi CruiseControl (2001). Kohsuke Kawaguchi tegi Sunis Hudsoni (2005), mis nimetati 2011. aastal ümber Jenkinsiks. Samal aastal alustas Travis CI, mis ehitas GitHubi repositooriume pilves. GitHub Actions tõi CI otse GitHubi 2019. aastal ja GitLabis on samaks otstarbeks GitLab CI.

    Enne CI-servereid oli levinud öine ehitus: ajastatud skript ehitas kell kaks öösel kõik päeva muudatused korraga. Tulemus tuli järgmisel hommikul kõigi muudatuste kohta korraga ja ehitusmasina keskkonda muudeti aastate jooksul käsitsi.

??? question "Leia viga: ehitusserveri cron"

    Meeskond tahab CI-d ja seadistab ehitusserverisse järgmise rea. Ehitus käib igal ööl ja logi läheb faili, mida keegi ei ava. Miks see ei ole pidev integratsioon?

    ```text
    0 2 * * * cd /srv/labseis && git pull && mvn package > /var/log/build.log
    ```

    ??? success "Vastus"

        Taheti, et iga muudatus kontrollitaks kohe ja viga leitaks siis, kui see puudutab ühte commit'i. Tegelikult käib ehitus kord ööpäevas kõigi päeva muudatuste kohta korraga ja tulemus jõuab inimeseni alles siis, kui keegi logi avab. Õige on, et ehitus ja kontrollid käivituvad iga push'i ja pull request'i järel ning tulemus on näha commit'i juures. CI väärtus on lühike tagasiside: öine ehitus leiab sama vea, aga põhjuse otsimine algab kümnete muudatuste seast.

Nüüd on kontroll automaatne ja küsimus on selles, mida see tegelikult tõendab.

## 2. Mida kontroll tõendab

Olgu tulemüüri reegel, mis avab andmebaasi pordi kogu internetile. Muudatus läbib töövoo ilma veateateta, sest keegi ei ole kirjutanud kontrolli avatud pordi kohta. Õnnestunud kontroll ütleb ainult seda, et kirja pandud kontrollid läksid läbi.
{ .osa-algus }

Töövoog kontrollib vormingut ja süntaksit, käivitab testid ja turvaskänni ning ehitab tõmmise. Töövoo tulemust usaldatakse rohkem kui inimese pilku, seepärast peab teadma selle piire. Kui keegi arvab, et õnnestunud töövoog tähendab korras muudatust, on põhjus see, et töövoog näeb välja nagu tervikkontroll. Avatud port, vale masina tüüp või loogikaviga läheb läbi, kui nende kohta pole kontrolli. Sellepärast loeb teine inimene enne ühendamist läbi nii koodi kui ka plaani.

<figure markdown="span">
  ![Töövoo neli kontrolli (süntaks, testid, turvaskänn, tõmmis) peatavad igaüks ühe vea. Andmebaas avatud internetti, vale masinatüüp ja loogikaviga lähevad läbi, sest nende jaoks kontrolli pole. Need leiab teine inimene, kes loeb koodi ja plaani](assets/k06_t_kontrolli_piirid.png)
  <figcaption>Joonis 6.2. Töövoog peatab ainult vead, mille jaoks on kontroll kirjutatud (Talvik, 2026).</figcaption>
</figure>

### Testide tüübid

Töövoog kontrollib koodi testidega. Testida saab käsitsi, kui inimene proovib rakenduse ise läbi, või automaatselt, kui sama kontroll on kirjutatud skriptiks. Töövoog saab käivitada ainult automaatteste. Terminid on võetud andmekaitse ja infoturbe leksikonist [AKIT](https://akit.cyber.ee/), sulgudes on ingliskeelne vaste.

| Tüüp | Mida kontrollib | Millal käivitub | Kestus | Tööriistad |
|---|---|---|---|---|
| Staatiline analüüs (static analysis) | loeb koodi seda käivitamata, leiab kirjavead ja ohtlikud seaded | iga push'i järel esimesena | sekundid | SonarQube, ShellCheck, Checkov |
| Üksuste testimine ehk ühiktest (unit test) | üks funktsioon eraldi | iga push'i järel | sekundid | pytest, JUnit, Jest |
| Integratsioonitestimine (integration test) | mitu osa koos, näiteks rakendus ja andmebaas | iga push'i või muudatustaotluse järel | minutid | Testcontainers, Docker Compose |
| Otsast lõpuni test (end-to-end test) | kogu rakendus kasutaja pilgu läbi | enne paigaldust staging'us | kümned minutid | Playwright, Selenium |
| Proovitestimine ehk suitsutest (smoke test) | kas rakendus pärast paigaldust vastab | kohe pärast paigaldust | sekundid | curl, lühike skript |
| Koormustestimine (load test) | kas rakendus peab vastu paljudele kasutajatele korraga | enne suurt väljalaset | tunnid | k6, JMeter |

**Regressioonitestimine** (regression test) tähendab, et pärast iga muudatust käivitatakse kõik varasemad testid uuesti, et näha, kas uus muudatus lõhkus midagi, mis enne töötas. Töövoog teeb just seda. Töövoos on iga tööriist üks samm.

```yaml
- run: pytest                                   # üksuste testid
- run: checkov -d k06-aws                       # staatiline analüüs
- uses: SonarSource/sonarqube-scan-action@v5    # SonarQube
- run: curl -f https://minu-rakendus.ee/health  # proovitest pärast paigaldust
```

Taristu koodil funktsioone ei ole, seepärast on praktikumi töövoos vormingu ja süntaksi kontroll ning staatiline analüüs.

Teine nõue kontrollile on kiirus. Kui tulemust tuleb oodata pool tundi, hakkavad inimesed muudatusi kokku koguma ja kontrollist mööda minema. **Testpüramiid** soovitab palju väikeseid ja kiireid teste, vähem teenuste koostööd kontrollivaid teste ning väga vähe aeglaseid teste, mis käivad läbi kogu kasutaja tee ([Martin Fowler, Test Pyramid](https://www.martinfowler.com/bliki/TestPyramid.html)).

<figure markdown="span">
  ![Testipüramiid: ühikteste palju ja need võtavad sekundeid, teenuste koostöö teste vähem ja need võtavad minuteid, otsast lõpuni teste väga vähe ja need võtavad kümneid minuteid](assets/k06_t_testipuramiid.png)
  <figcaption>Joonis 6.3. Testipüramiid: palju kiireid teste, vähe aeglasi (Talvik, 2026).</figcaption>
</figure>

Taristu koodi puhul käivitas 4. kohtumisel vormingu ja süntaksi kontrolli inimene enne plaani. Töövoos käivituvad need iga muudatuse järel. Lisaks loeb **staatiline analüüs** koodi ja leiab ohtlikud seaded enne, kui midagi luuakse: avatud pordid, krüpteerimata kettad, puuduvad sildid. Selleks on tööriistad nagu Checkov ja Trivy ([Trivy taristu koodi kontroll](https://trivy.dev/docs/dev/guide/scanner/misconfiguration/)). Kumbki ei vaja pilve volitusi, sest loeb ainult faile. Skänner leiab, aga otsustab inimene.

<figure markdown="span">
  ![Checkov või Trivy loeb main.tf faili ja leiab: port 5432 avatud kõigile, ketas krüpteerimata, sildid puudu. Pilve võtmeid pole vaja. Inimene otsustab: paranda või põhjendatud erand](assets/k06_t_staatiline_analuus.png)
  <figcaption>Joonis 6.4. Staatiline analüüs loeb ainult faile, otsuse teeb inimene (Talvik, 2026).</figcaption>
</figure>

??? question "Leia viga: töövoog, mis ei saa ebaõnnestuda"

    [Üks õpetus](https://dev.to/destinyobs/automating-cloud-deployments-aws-terraform-docker-and-cicd-3i1n) lõpetab GitHub Actionsi töövoo sammuga, mille käsu lõpus on `|| true`. Töövoog lõpeb alati õnnestunult. Mis on valesti?

    ??? success "Vastus"

        Taheti, et töövoog ei katkeks, kui konteineri käivitamine annab hoiatuse. `|| true` muudab aga iga vea õnnestumiseks: ka siis, kui rakendus ei käivitunud, näitab töövoog, et kõik on korras. Õige on, et töövoog peatub vea korral. Kui mõni hoiatus on oodatud, kontrollitakse just seda hoiatust, mitte ei peideta kõiki vigu. Kontroll, mis ei saa ebaõnnestuda, ei kontrolli midagi.

Kontrollitud muudatus tuleb nüüd serverisse viia ja siin on kaks otsust: mis viiakse ja kes selle üle otsustab.

## 3. Tarne ja paigaldus

Olgu töövoog, mis ehitab tõmmise uuesti enne staging'ut ja uuesti enne tootmist. Vahepeal võib muutuda mõni sõltuvus ja tootmises ei ole see, mida testiti. Sellepärast ehitatakse **artefakt**, fail, mille ehitus tootis, näiteks tõmmis, üks kord ja sama artefakt läbib testid, staging'u ja tootmise. Jez Humble ja David Farley kirjeldasid seda 2010. aasta raamatus *Continuous Delivery* ([peatükk raamatust](https://www.informit.com/articles/article.aspx?p=1621865&seqNum=3)).
{ .osa-algus }

Teine otsus on, kes tootmisse minemise kinnitab. **Pidev tarnimine** (continuous delivery) tähendab, et iga kontrollitud artefakt on valmis tootmisse minema ja otsuse teeb inimene. **Pidev paigaldus** (continuous deployment) jätab inimese otsuse ära: iga kontrollitud muudatus jõuab ise tootmisse ([Atlassian, CI vs CD](https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment)). Mõlemat lühendatakse CD-ks. Pank, kus iga tootmismuudatuse peab kinnitama inimene, kasutab pidevat tarnimist.

??? note "Tabel 6.1. Pidev tarnimine ja pidev paigaldus"

    | | Pidev tarnimine | Pidev paigaldus |
    |---|---|---|
    | Kes otsustab tootmisse minekut | inimene | töövoog |
    | Millal | kui meeskond otsustab | iga kontrollitud muudatus |
    | Sobib | pank, avalik sektor, kinnitust nõudvad muudatused | põhjalike testide ja kiire tagasivõtuga meeskonnad |

Pidevat paigaldust peetakse sageli kontrollimata koodi tootmisse laskmiseks, sest inimese kinnitus tundub ainus turvavõrk. Tegelikult on kinnituse asemel põhjalikud automaatsed testid, järkjärguline levik ja kiire tagasivõtt. Kontrolli on rohkem, ainult see on automaatne.

<figure markdown="span">
  ![ByteByteGo joonis: arendaja töötab harus, push saadab koodi Jenkinsile, CI leiab vea, parandus, CI õnnestub, ülevaatus, ühendamine main'i, CI main'is, tõmmis registrisse ja paigaldus Kubernetese klastrisse](assets/k06_bytebytego_cicd.png)
  <figcaption>Joonis 6.5. CI/CD töövoog harust tootmisse. Allikas: <a href="https://blog.bytebytego.com/p/a-crash-course-in-cicd">ByteByteGo, A Crash Course in CI/CD</a>.</figcaption>
</figure>

Muudatuse serverisse jõudmiseks on kaks teed, mida 5. kohtumisel nähti. **Push-mudelis** saadab töövoog muudatuse klastrisse või pilve ja hoiab selleks volitusi. **Pull-mudelis** ehk **GitOpsis** toob klastris töötav agent, näiteks Argo CD, muudatuse Gitist ise ja töövoog klastri volitusi ei vaja. Agent võrdleb Gitis kirjeldatud olekut pidevalt tegelikuga ([OpenGitOps](https://opengitops.dev/)).

??? note "Tabel 6.2. CI/CD tööriistad"

    | Tööriist | Mudel | Kus töötab | Mille poolest eristub |
    |---|---|---|---|
    | GitHub Actions | push | GitHubi pilv või oma runner | töövoog on repositooriumis, palju valmis action'eid |
    | GitLab CI | push | GitLab või oma runner | töövoog, register ja keskkonnad ühes tootes |
    | Jenkins | push | oma server | vanim ja väga paindlik, haldus on oma kaela |
    | Argo CD | pull | Kubernetese klastris | veebiliides, näitab erinevust Giti ja klastri vahel |
    | Flux | pull | Kubernetese klastris | ilma liideseta, kõik Kubernetese ressurssidena |

??? info "Süvenemiseks: tarnimisest GitOpsini"

    2009\. aastal toimus Belgias Gentis esimene DevOpsDays ([DevOpsDays](https://devopsdays.org/about/)), kust levis mõte, et arendajad ja administraatorid vastutavad tarne eest koos. 2010. aastal kirjeldasid Humble ja Farley töövoogu, mis viib muudatuse commit'ist tootmiseni. 2017. aastal tõi Weaveworks käibele mõiste GitOps.

### Paigaldusvõimalused

Valmis rakendus vajab masinat, kus töötada. Laias plaanis on kolm võimalust ([TalTech, paigaldusvõimalused](https://materials.pages.taltech.ee/icd0011/materials/deployment/deployment-options)).

| Tegur | Serverless | Renditud virtuaalmasin | Oma riistvara |
|---|---|---|---|
| Halduskoormus | väike | keskmine | suur |
| Kontroll keskkonna üle | väike | suur | täielik |
| Kulu väikese liiklusega | väike, päringupõhine | kindel kuutasu | püsikulu ja seadmete ost |
| Oma lisatarkvara | ei | jah | jah |
| Skaleerimine | automaatne | käsitsi või automaatne | käsitsi |

Serverless-mudelis käivitab pilvepakkuja koodi siis, kui tuleb päring, ja serverit kasutaja ei näe. Renditud virtuaalmasina puhul hoiab pakkuja riistvara ja võrku ning kõik alates operatsioonisüsteemist jääb kasutaja hallata. Oma riistvara annab täieliku kontrolli, aga ka rikked, elekter ja varukoopiad on enda vastutus. Kooli Proxmox on oma riistvara. Praktikumis renditakse virtuaalmasinad AWS-ist Stockholmi regioonist `eu-north-1`. Sama teenust pakuvad Microsoft Azure, Google Cloud ja väiksemad pakkujad nagu Hetzner, Zone ja Pilvio.

Seni oli juttu rakendusest. Mis juhtub, kui töövoog muudab hoopis pilve?

## 4. Taristu töövoos

Olgu arendaja, kes tahab veebiserveri masina suuremaks teha ja muudab koodis masina tüübi `t3.small` asemel `t3.medium`. See ühe rea muudatus näitab kogu taristu töövoo tee.
{ .osa-algus }

Muudatus tehakse lühikeses harus ja saadetakse GitHubi, kus push käivitab töövoo. Runner kontrollib vormingut ja süntaksit ning staatiline analüüs vaatab, kas muudatus avab midagi ohtlikku, ja see võtab alla minuti. Seejärel logib töövoog lugemisõigusega rolli alla ja teeb plaani, mis näitab ühte muudatust: `Plan: 0 to add, 1 to change, 0 to destroy.` Masina tüübi muutmiseks peatab AWS masina ja käivitab selle uuesti ([AWS-i provider, `instance_type`](https://search.opentofu.org/provider/hashicorp/aws/latest/docs/resources/instance)).

Siin astub sisse inimene. Teine inimene loeb koodi ja plaani koos, teab, et peatamine katkestab teenuse mõneks minutiks, ja otsustab, et muudatus tehakse õhtul. Pärast ühendamist main harusse teeb muutmisõigusega roll plaani uuesti, sest vahepeal võis pilves midagi muutuda, ja rakendab selle. Lõpuks kontrollib töövoog, et veebileht vastab. Kui ei vasta, võetakse eelmine versioon koodist ja see läbib sama tee.

Kõigis sammudes teeb masin kordamist vajava töö ja inimene teeb otsuse. Kui sama muudatus oleks tehtud konsoolis, ei oleks jäänud jälge, kes, millal ja miks masinat muutis, ja järgmine plaan oleks näidanud triivi.

Tee töötab kolme asja pärast. Esiteks on pilves sama OpenTofu, ainult provider on teine. 4. kohtumisel kirjutati kood Proxmoxi provider'iga ja pilve jaoks vahetub provider, aga keel, plaan ja state jäävad samaks. Proxmoxi malli asemel on AWS-is mall **AMI** ning mälu ja protsessori asemel valitakse **masina tüüp**. Pilves on igal ressursil tunnihind, seega mida kood lõi, selle kood ka kustutab. EC2, IAM ja Session Manager on lähemalt Pilveteenuste kursuse [EC2 loengus](https://hkhk-pilv.github.io/pilveteenused/k01/loeng-ec2/).

Teiseks on state ühises hoidlas. 4. kohtumisel oli state control node'i kaustas ja loengus oli lause, et meeskonnas hoitakse seda ühises hoidlas koos lukuga. Töövoos on see kohustuslik, sest töövoog ja inimesed peavad lugema sama state'i. AWS-is on hoidla S3 bucket ja lukk takistab kahte samaaegset muudatust ([OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/)). Kui sama kood teenib mitut keskkonda, hoiab **Terragrunt** nende state'i seaded ühes failis ([Terragrunt](https://terragrunt.gruntwork.io/docs/)).

Kolmandaks on plaan taristu artefakt. Töövoog teeb plaani igale pull request'ile ja muudatus rakendatakse alles pärast ühendamist main harusse, nii et main haru kirjeldab alati seda, mis pilves töötab ([Gruntwork](https://www.gruntwork.io/blog/terragrunt-guides-continuous-integration-with-terragrunt-guide), [Terramate](https://terramate.io/rethinking-iac/mastering-terraform-workflows-apply-before-merge-vs-apply-after-merge/)). Plaan vananeb: kui pull request ootab päeva, võib keegi vahepeal pilves midagi käsitsi muuta. 4. kohtumisel nimetati seda triiviks. Töövoog võib plaani teha ka ajakava järgi ja anda teada, kui tegelik olek erineb koodist.

Jääb küsimus, kuidas töövoog pilve pääseb. 4. kohtumisel oli Proxmoxi token keskkonnamuutujas, sest koodis oleks see jäänud Giti ajalukku. AWS-i püsiv võti on samasugune: kehtib igavesti ja annab omaniku kõik õigused. Turvalisem on **ajutine volitus**, mis aegub mõne tunni pärast ise. Töövoog saab selle **OIDC** (OpenID Connect) kaudu. OIDC on standard, millega üks süsteem tõendab teisele, kes on päringu tegija: GitHub tõendab AWS-ile, millisest repositooriumist ja harust töö tuleb, ja AWS annab tunniks rolli õigused ([GitHubi OIDC AWS-iga](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)).

Rolli õigused valitakse **vähimate õiguste** põhimõtte järgi: igaüks saab ainult need õigused, mida tema töö vajab ([IAM-i soovitused](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)). Plaani tegev roll vajab ainult lugemisõigust ja muutmisõigusega roll töötab ainult main harus. Sageli arvatakse, et OIDC on GitHubi salvestatud salasõna, sest seadistamisel lisatakse GitHubi rolli nimi ja see näeb välja nagu saladuse lisamine. GitHubis aga AWS-i võtit ei ole. Iga töö saab GitHubilt allkirjastatud tõendi ja AWS kontrollib allkirja ning rolli tingimust. Rolli nimi ei ole saladus, sest ilma õige repositooriumi tõendita sellega midagi teha ei saa.

<figure markdown="span">
  ![Kolm veergu. Inimene logib sisse ja saab ajutised volitused, millega OpenTofu loob ressursid. GitHub Actionsi töö saab IAM-rollist tunniks volitused ja plaan loeb pilve. Haldaja jõuab Session Manageri kaudu EC2 masinasse ilma SSH-ta](assets/k06_t_aws_oigused.png)
  <figcaption>Joonis 6.6. Kust inimene, töövoog ja haldus saavad õigused (Talvik, 2026). Ikoonid: AWS Architecture Icons, GitHub: Simple Icons.</figcaption>
</figure>

??? question "Leia viga: võti töövoofailis"

    Arendaja tahab, et GitHub Actions saaks masinaid luua, ja kirjutab oma AWS-i võtme töövoofaili:

    ```yaml
    env:
      AWS_ACCESS_KEY_ID: AKIA...
      AWS_SECRET_ACCESS_KEY: wJalr...
    ```

    ??? success "Vastus"

        Taheti anda töövoole õigus pilves masinaid luua. Võti on aga Gitis ja jääb sinna ka pärast kustutamist, kehtib igavesti ja annab arendaja kõik õigused. Õige on roll ainult vajalike õigustega, mida tohib kasutada ainult see repositoorium OIDC kaudu. Ajutine volitus aegub ise, lekkinud püsiv võti on kasulik igavesti.

Kõik need sammud vähendavad vea tõenäosust, aga ei hävita seda. Mis saab, kui viga siiski tootmisse jõuab?

## 5. Viga tootmises

Olgu uus versioon, mis aeglustab andmebaasipäringuid. Testides seda ei näe, sest aeglustus ilmneb ainult kasutajate tegeliku liikluse all. Igat viga ei püüa töövoog kinni ja vea hind sõltub sellest, kui kiiresti seda märgatakse ja kui kiiresti saab selle tagasi võtta. 5. kohtumisel oli esimene viis rolling update: see vahetab pod'id järk-järgult ja readinessProbe ei lase mittevalmis pod'ile päringuid saata.
{ .osa-algus }

**Blue/green** hoiab kõrvuti kaks ühesugust keskkonda. Uus versioon läheb ootel keskkonda ja liiklus suunatakse sinna alles pärast kontrolli. Tagasivõtt on liikluse tagasisuunamine ([Martin Fowler, Blue Green Deployment](https://martinfowler.com/bliki/BlueGreenDeployment.html)). Aeglustuse puhul see ei aita, sest kontrolli ajal liiklust ei ole.

**Canary** annab uuele versioonile alguses väikese osa liiklusest. Kui vigade arv ja vastuseaeg on korras, saab see järk-järgult rohkem. Kui ei ole, puudutab viga ainult väikest osa kasutajatest ([Martin Fowler, Canary Release](https://martinfowler.com/bliki/CanaryRelease.html)). Just siin tuleb aeglustus esmalt välja väikesel osal kasutajatest ja uue versiooni saab enne laiemat levikut peatada.

**Funktsioonilüliti** läheb veel ühe sammu kaugemale: kood on serveris, aga uus funktsioon lülitatakse sisse hiljem ja sama kiiresti välja. Nii eraldub **paigaldus**, kus kood jõuab serverisse, **väljalaskest**, kus kasutaja näeb uut funktsiooni ([Martin Fowler, Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)).

Taristu muudatus võetakse tagasi samamoodi, nagu see tehti: koodi eelmine versioon läbib töövoo uuesti. GitOpsis tähendab tagasivõtt Giti commit'i tühistamist.

Jääb viimane küsimus: mida saab töövoog lisaks testidele veel ise kontrollida?

## 6. Koodi skannimine

Osas 2 kontrollis töövoog vormingut, süntaksit ja Checkoviga taristu koodi seadeid. Sama mõtet kasutatakse laiemalt: **skänner** loeb koodi ja otsib teadaolevaid vigu, enne kui midagi luuakse. Skänner on töövoos tavaline töö. Kui see leiab vea, on töö punane ja haru kaitse ei lase muudatust main harusse.
{ .osa-algus }

Levinumad skännerid on:

| Tööriist | Mida otsib |
|---|---|
| SonarQube | koodi kvaliteet ja vead rakenduse koodis ([SonarQube'i GitHub Actionsi samm](https://github.com/SonarSource/sonarqube-scan-action)) |
| GitHubi code scanning | turvavead koodis, mootor on CodeQL ([GitHubi dokumentatsioon](https://docs.github.com/en/code-security/concepts/code-scanning/code-scanning)) |
| secret scanning | koodi jäetud võtmed ja paroolid |
| Dependabot | vanad ja haavatavad sõltuvused |
| Checkov, Trivy | taristu koodi ohtlikud seaded, näiteks avatud port või krüpteerimata ketas |

GitHubis lülitatakse CodeQL sisse repositooriumi seadetest: **Settings → Advanced Security → CodeQL analysis → Set up → Default**. GitHub kirjutab töövoo ise. Avalikes repositooriumides on see tasuta, privaatsetes on vaja litsentsi. Teised skännerid lisatakse töövoogu sammuna, nagu praktikumi osas 9.3 Checkov. Leid ei jää ainult logisse: GitHub näitab seda pull request'is faili ja rea juures.

Algne küsimus oli, kes ütleb, et muudatus on piisavalt hea. Vastus on, et töövoog ütleb seda niivõrd, kuivõrd inimene on talle öelnud, mida kontrollida. Osa kontrolle ei pea ise kirjutama, sest skännerid toovad kaasa valmis reeglid. Lõpliku otsuse teeb inimene pull request'is.

??? question "Kontrolli ennast"

    1. Pank nõuab, et iga tootmismuudatuse kinnitab inimene. Kas sobib pidev tarnimine või pidev paigaldus?
    2. Töövoog ehitab tõmmise uuesti enne staging'ut ja uuesti enne tootmist. Mis on selle oht?
    3. Uus versioon võib aeglustada andmebaasipäringuid, aga seda on näha ainult kasutajate tegeliku liikluse all. Kas sobib paremini blue/green või canary?
    4. Mille poolest erineb paigaldus väljalaskest?
    5. Kumb leiaks töövoofaili kirjutatud AWS-i võtme, Checkov või secret scanning?
    6. Kuidas lisatakse skänner, näiteks Checkov, töövoogu?

    ??? success "Vastused"

        1. Pidev tarnimine: artefakt on valmis, tootmisse viimise otsustab inimene.
        2. Tootmises ei ole sama tõmmis, mida testiti.
        3. Canary: aeglustus ilmneb esmalt väikesel osal kasutajatest ja uue versiooni saab enne laiemat levikut peatada.
        4. Paigalduses jõuab kood serverisse, väljalaskes näeb kasutaja uut funktsiooni. Funktsioonilüliti võimaldab need eraldada.
        5. Secret scanning. Checkov leiab ainult osa võtmeid.
        6. Tööna, mille sammud toovad koodi, paigaldavad skänneri ja käivitavad selle. Kui skänner leiab vea, on töö punane.

??? abstract "Kokkuvõte"

    | Teema | Põhimõte |
    |---|---|
    | pidev integratsioon | iga muudatus kontrollitakse kohe, puhtas keskkonnas, lühikesed harud |
    | kontroll | tõendab ainult kirja pandut, peab olema kiire ja vea korral peatuma |
    | tarne | artefakt ehitatakse üks kord; tarnimine inimese otsusega, paigaldus ise; push või pull |
    | taristu töövoos | ühine state lukuga, plaan pull request'is, muudatus pärast ühendamist |
    | õigused | ajutised volitused OIDC kaudu, vähimad õigused |
    | viga tootmises | blue/green, canary, funktsioonilüliti, tagasivõtt koodiga |
    | koodi skannimine | skänner otsib vigu iga muudatuse järel, leid on pull request'is faili ja rea juures |

??? info "Loe juurde"

    [GitHub Actionsi lisaloeng](../ci/loeng.md) · [CI/CD töövoog eesti keeles, TalTech](https://materials.pages.taltech.ee/icd0011/materials/deployment/ci-cd-pipeline/) · [Pilveteenuste EC2 loeng](https://hkhk-pilv.github.io/pilveteenused/k01/loeng-ec2/)
