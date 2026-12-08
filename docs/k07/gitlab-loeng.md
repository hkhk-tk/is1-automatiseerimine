---
tags:
  - GitLab CI
  - Loeng
---

# Loeng: GitLab ja GitLab CI

6\. kohtumisel kontrollis GitHub Actions iga push'i. Täna teeb sama töö GitLab, mis töötab kooli oma serveris. Mõisted on samad, erinevad on nimed ja failid.

??? abstract "Õpiväljundid"
    Pärast loengut oskad:

    - selgitada, mis on GitLab ja mille poolest see erineb GitHubist;
    - selgitada, kuidas GitLabis on üles ehitatud rühmad, projektid ja õigused;
    - nimetada GitLab CI osad: töövoog, etapp, töö ja runner;
    - selgitada, mis on artefakt ja eelmääratud muutuja;
    - leida GitHub Actionsi mõistele vaste GitLab CI-s;
    - selgitada, miks muudatus käib läbi muudatustaotluse ja miks saladused on muutujates.

## 1. Mis on GitLab

GitLab on veebirakendus, kus hoitakse Giti repositooriume ja tehakse nende ümber tööd: ülesanded, koodi ülevaatus, töövood ja paketid. Samad asjad on olemas GitHubis. Suurim erinevus on see, et GitLabi saab tasuta paigaldada oma serverisse.

**Mis oli enne.** Git on käsurea tööriist ja veebiliidest sellel ei ole. Ettevõtted hoidsid repositooriume oma serveris ja automaatkontrolli jaoks oli eraldi tööriist, enamasti Jenkins. Kood, ülesanded ja CI olid kolmes kohas ning igas kohas olid oma kasutajad ja õigused.

**Mis on praegu.** GitLabis on need ühes kohas. Kasutaja logib sisse üks kord ja sama õigus kehtib koodile, ülesannetele ja töövoole. GitLabi saab kasutada pilves aadressil gitlab.com või paigaldada oma serverisse. Kursuse GitLab on kooli serveris aadressil `gitlab.lab.hkhk.lan`.

**Kuhu see liigub.** GitLab lisab samasse tootesse turvakontrolle, pakettide ja image'ite registri ning AI-abilise. Suund on, et koodist paigalduseni piisab ühest tööriistast.

??? note "Tabel 7.3. GitHub ja GitLab"
    | | GitHub | GitLab |
    |---|---|---|
    | Kus töötab | GitHubi pilv, oma serveri versioon on tasuline | pilv gitlab.com või oma server |
    | Lähtekood | suletud | väljaanne Community Edition on avatud lähtekoodiga |
    | Automaatkontroll | GitHub Actions | GitLab CI/CD |
    | Muudatuse ülevaatus | pull request | merge request |
    | Millal valitakse | avatud lähtekoodiga projektid, suur kogukond | kood peab jääma oma võrku, näiteks riigiasutuses või pangas |

GitLab ei ole ainus tööriist, mille saab paigaldada oma serverisse. [Gitea](https://about.gitea.com/) ja [Forgejo](https://forgejo.org/) on väiksemad ja töötavad ka nõrgas masinas. GitLab vajab vähemalt 8 GB mälu, aga selles on rohkem tööriistu ühes kohas.

??? info "Taust"
    GitLab algas 2011. aastal avatud lähtekoodiga projektina. CI oli alguses eraldi rakendus ja alates 2015. aastast on see GitLabi osa. GitHub Actions tehti kõigile kasutajatele kättesaadavaks 2019. aastal.

### Mis on GitLabi sees

GitLab ei ole üks programm. See koosneb samadest osadest nagu 2. kohtumise rakendus Labori seis: veebiserver ees, rakendus keskel ning andmebaas, vahemälu ja järjekord taga. Kooli GitLabis töötavad kõik osad ühes virtuaalmasinas.

<figure markdown="span">
  ![GitLabi osad viies kihis. Kasutaja brauser ühendub HTTPS-iga Nginxiga ja Giti käsud SSH-ga GitLab Shelliga. Mõlemad suunavad päringu Workhorse'ile. Workhorse annab päringu veebirakendusele Puma, taustatööd teeb Sidekiq. Andmed on PostgreSQL-is, Redises ja Gitalys.](assets/k07_gitlab_arhitektuur.png){ width="820" }
  <figcaption>Joonis 7.7. GitLabi osad. Allikas: Devopscube.</figcaption>
</figure>

??? note "Tabel 7.13. GitLabi osad ja nende vasted 2. kohtumise rakenduses"
    | Osa | Mida see teeb | Labori seisus |
    |---|---|---|
    | Nginx | võtab vastu brauseri päringud | Nginx web01-s |
    | GitLab Shell | võtab vastu Giti käsud, mis tulevad SSH-ga | puudub |
    | Workhorse | vahendab suuri päringuid, näiteks `git push` ja failide üleslaadimine | puudub |
    | Puma | käivitab GitLabi veebirakenduse | Tomcat app01-s |
    | Sidekiq | teeb taustatöid, näiteks saadab e-kirju ja loob töövooge | järjekorra töötleja |
    | PostgreSQL | hoiab kasutajaid, projekte, ülesandeid ja töövoogude andmeid | MariaDB db01-s |
    | Redis | hoiab seansse, vahemälu ja taustatööde järjekorda | Memcached ja RabbitMQ |
    | Gitaly | hoiab Giti repositooriume kettal | puudub |

Runnerit joonisel ei ole, sest see ei ole GitLabi serveri osa. Runner töötab eraldi masinas ja küsib GitLabilt töid HTTPS-i kaudu.

??? question "Kontrolli ennast"
    GitLabi veebileht avaneb, aga `git push` üle SSH ei tööta. Millisest osast alustad otsimist?

    - A. PostgreSQL
    - B. GitLab Shell
    - C. Sidekiq

    ??? success "Vastus"
        B. Brauseri päringud tulevad Nginxi kaudu ja need töötavad. SSH-ga tulevad Giti käsud võtab vastu GitLab Shell.

## 2. Rühmad ja projektid

```mermaid
flowchart TD
  S["GitLabi server<br>gitlab.lab.hkhk.lan"] --> R["rühm<br>is126-automatiseerimine"]
  S --> N["kasutaja nimeruum<br>mtamm"]
  R --> P1["projekt<br>k07-starter"]
  R --> P2["projekt<br>ci-naide"]
  N --> P3["projekt<br>k07-starter, sinu koopia"]
  N --> P4["projekt<br>kursus"]
```

<figure markdown="span">
  <figcaption>Joonis 7.4. Rühm, kasutaja nimeruum ja projektid kursuse GitLabis (Talvik, 2026).</figcaption>
</figure>

**Projekt** on üks repositoorium koos ülesannete, töövoogude ja seadetega. **Rühm** (group) koondab projekte. **Alamrühm** (subgroup) on rühm rühma sees. Igal kasutajal on lisaks oma nimeruum, kuhu ta saab ise projekte luua.

Projekti aadress näitab, kus projekt asub. Aadressil `gitlab.lab.hkhk.lan/is126-automatiseerimine/k07-starter` on rühm `is126-automatiseerimine` ja projekt `k07-starter`. Koopia aadress on `gitlab.lab.hkhk.lan/mtamm/k07-starter`, sest koopia on kasutaja `mtamm` nimeruumis.

### Õigused päranduvad ülevalt alla

Rühma liige on liige kõigis selle rühma alamrühmades ja projektides. Seepärast lisatakse inimene rühma ja igasse projekti eraldi teda lisama ei pea. Õiguse suurus sõltub rollist.

??? note "Tabel 7.4. Peamised rollid GitLabis"
    | Roll | Mida saab teha |
    |---|---|
    | Guest | näeb ülesandeid ja kommenteerib |
    | Reporter | loeb koodi ja loob ülesandeid |
    | Developer | teeb push'i harudesse, loob merge request'e, käivitab töövooge |
    | Maintainer | liidab muudatuse kaitstud harusse, muudab projekti seadeid, runnereid ja muutujaid |
    | Owner | haldab liikmeid, muudab nähtavust ja kustutab projekti |

Oma nimeruumis loodud projektis on kasutaja Owner. Praktikumis saad seetõttu oma koopias kõike ise seadistada.

### Nähtavus

Igal rühmal ja projektil on nähtavus.

- **Private**: näevad ainult liikmed.
- **Internal**: näeb iga sisse loginud kasutaja.
- **Public**: näeb igaüks, ka ilma kontota.

Praktikumi starter on `internal`. Iga kursuse õppija näeb seda ja saab teha koopia, kuigi ta ei ole rühma liige. Avalehel on ainult enda projektid, teiste projektid leiab menüüst **Explore**.

### Kuidas ettevõte oma rühmad üles ehitab

GitLab soovitab ehitada rühmad organisatsiooni järgi ([GitLabi blogi, organisatsiooni hierarhia](https://about.gitlab.com/blog/best-practices-to-set-up-organizational-hierarchies-that-scale/)).

- Rühm vastab organisatsioonile või selle osale, alamrühm tootele või teenusele ja projekt on ühe meeskonna repositoorium.
- Õigused antakse rühma või ülemise alamrühma tasemel. Siis ei pea neid igas projektis kordama ja keegi ei jää kogemata ligipääsuga projekti, kust ta pidi lahkuma.
- Sildid (labels), verstapostid (milestones) ja mallid luuakse kõrgemal tasemel, sest need päranduvad kõigile alumistele projektidele.
- Juhid vaatavad tööde seisu rühma tasemel, kuhu projektide ülesanded koonduvad.
- Aadressil gitlab.com on kõige ülemine rühm ettevõtte nimega. Oma serveris seda taset vaja ei ole, sest kogu server kuulub ühele ettevõttele.

Väikeses ettevõttes võib inimesi lisada ka otse projektidesse. Suures ettevõttes tulevad rühma liikmed tavaliselt personalisüsteemist automaatselt.

```text
haigla/                     rühm
├── taristu/                alamrühm
│   ├── ansible-rollid      projekt
│   └── opentofu-vorgud     projekt
└── patsiendiportaal/       alamrühm
    ├── veebirakendus       projekt
    └── paigaldus           projekt
```

Sama ülesehitust näeb GitLabi enda juures, sest ettevõte hoiab oma projektide nimekirja avalikult ([GitLabi käsiraamat, projektid](https://handbook.gitlab.com/handbook/engineering/projects/)). Projekti asukohast saab lugeda, kelle oma see on.

```text
gitlab-org/charts/ai-gateway-helm-chart      toote rühm, Helmi pakettide alamrühm
gitlab-com/gl-infra/argocd/apps              ettevõtte rühm, taristu alamrühm, Argo CD
```

Rühmas `gitlab-org` on toode ise ja rühmas `gitlab-com` ettevõtte enda töö, näiteks taristu ja veebileht. Nimekirjas on iga projekti juures kirjas ka ülevaatajad ja hooldajad.

??? question "Kontrolli ennast"
    Uus töötaja peab saama lugeda kõiki taristu projekte, aga patsiendiportaali koodi ta näha ei tohi. Kuhu ta liikmeks lisatakse?

    - A. Igasse taristu projekti eraldi.
    - B. Alamrühma `taristu`.
    - C. Rühma `haigla`.

    ??? success "Vastus"
        B. Alamrühma liige saab ligipääsu kõigile selle projektidele, ka neile, mis luuakse hiljem. Rühma `haigla` liige näeks ka patsiendiportaali.

## 3. GitLab CI osad

```mermaid
flowchart LR
  A["git push"] --> B["GitLab loeb faili<br>.gitlab-ci.yml"]
  B --> C["etapp lint"]
  C --> D["etapp deploy"]
  D --> E["etapp check"]
  R["runner"] -. käivitab tööd .-> C
  R -.-> D
  R -.-> E
```

<figure markdown="span">
  <figcaption>Joonis 7.5. Push käivitab töövoo, etapid käivituvad järjest ja tööd teeb runner (Talvik, 2026).</figcaption>
</figure>

GitLab CI-l on neli osa.

- **Töövoog** (pipeline) on kõik tööd, mis ühe push'i peale käivituvad.
- **Etapp** (stage) on töövoo järjestikune osa, näiteks kontroll, paigaldus ja järelkontroll.
- **Töö** (job) on käskude loetelu, mis käivitub ühes etapis.
- **Runner** on programm, mis küsib GitLabilt tööd ja käivitab selle oma masinas.

Töövoog on kirjas ühes failis `.gitlab-ci.yml` projekti juurkaustas.

```yaml
stages: [lint, deploy]

lint:
  stage: lint
  script:
    - yamllint .

deploy:
  stage: deploy
  script:
    - ansible-playbook veeb.yml
```

Etapid käivituvad selles järjekorras, mis on real `stages`. Kui etapis on mitu tööd, käivituvad need korraga. Kui mõni töö ebaõnnestub, järgmisi etappe ei käivitata. Vigane kood jääb seetõttu kontrolli taha ja serverisse ei jõua.

### Runner

GitLabi server ise käske ei käivita. Selleks on runner, mis võib töötada mis tahes masinas, kust pääseb GitLabi.

Levinud käivitusviise on kaks. **Shell** käivitab käsud otse runneri masinas ja **Docker** teeb iga töö jaoks uue konteineri.

??? note "Tabel 7.5. Runneri kaks levinud käivitusviisi"
    | | Shell | Docker |
    |---|---|---|
    | Kus käsud käivituvad | otse runneri masinas | iga töö jaoks uues konteineris |
    | Tööriistad | peavad olema masinasse paigaldatud | tulevad image'ist |
    | Millal sobib | töö vajab masina SSH-võtit või võrku | ehitus ja testid, mis ei tohi üksteist segada |

Runner võib olla jagatud kogu serverile, ühe rühma projektidele või seotud ühe projektiga. Aadressil gitlab.com on jagatud runnerid kohe olemas, aga nende aeg on piiratud: tasuta kontol oli 2026. aastal 400 arvutusminutit kuus. Oma serveris tuleb runner ise paigaldada ja hooldada.

Kursuse GitLabis on üks jagatud runner, mis käivitab iga töö konteineris ja võtab vastu ka töid, millel silti ei ole. Praktikumis on runner control'is ja seotud ainult sinu projektiga, sest sellel on SSH-võti web01 jaoks. Sellist runnerit teiste projektidega ei jagata: kes saab runneris töö käivitada, saab kasutada ka selle võtit.

Rida `tags` töö kirjelduses ütleb, milline runner töö võtab. Töö sildiga `control` suunatakse runnerile, millel on sama silt.

### Runner Kubernetese klastris

Suures ettevõttes käivitub korraga sadu töid ja üks masin ei jõua neid teha. Siis pannakse runner Kubernetese klastrisse. See on kolmas käivitusviis Shelli ja Dockeri kõrval.

<figure markdown="span">
  ![AWS-i pilves on Kubernetese klaster. Podis gitlab-runner töötab runneri haldur, mis on GitLabis registreeritud. Haldur loob iga töö jaoks uue podi, kus töötaja käivitab ehitustööriista. Haldur hoiab vahemälu S3 ämbris, mõlemal on oma IAM-i roll ja ehitatud image läheb image'ite registrisse.](assets/k07_runner_kubernetes.png){ width="760" }
  <figcaption>Joonis 7.8. GitLab Runner Kubernetese klastris AWS-is.</figcaption>
</figure>

- **Haldur** (manager) on pod, mis töötab kogu aeg. See on GitLabis registreeritud ja küsib sealt tööd.
- Iga töö jaoks loob haldur uue podi, **töötaja** (worker). Kui töö on tehtud, pod kustutatakse. Kui töid ei ole, ei kulu ka masinaid.
- Vahemälu hoitakse S3 ämbris, sest pod ja selle ketas kaovad pärast tööd.
- Halduril ja töötajal on eraldi IAM-i rollid. Töötaja saab ainult need õigused, mida ehitus vajab, näiteks image'i saatmine registrisse.

Osad on tuttavad: pod 5. kohtumiselt ning IAM-i roll ja S3 6. kohtumiselt. Praktikumi runner teeb sama tööd ühes masinas ja ühe töö korraga.

??? question "Kontrolli ennast"
    Miks ei hoia töötaja vahemälu oma kettal?

    - A. Ketas on liiga aeglane.
    - B. Pod kustutatakse pärast tööd ja ketas kaob koos sellega.
    - C. GitLab ei luba kettale kirjutada.

    ??? success "Vastus"
        B. Iga töö saab uue pod'i. Andmed, mis peavad pärast tööd alles jääma, hoitakse väljaspool pod'i: vahemälu S3-s, image registris ja artefaktid GitLabis.

### Test, ehitus ja avaldamine

Praktikumi töövoog seadistab serverit. Tarkvaraprojektis on töövoos tavaliselt kolm etappi: testid, ehitus ja avaldamine. Selle jaoks on vaja kahte võtit, mida praktikumis ei kasutata.

- **`image`** ütleb, millises konteineris töö käivitub. Docker-runner teeb iga töö jaoks uue konteineri ja tööriistad tulevad image'ist.
- **`artifacts`** jätab töö tulemuse alles. Iga töö algab tühjast kaustast, seepärast tuleb ehitatud failid järgmisele tööle edasi anda. Artefakti saab ka GitLabi veebist alla laadida.

```yaml
stages: [test, build, publish]

test:
  stage: test
  image: python:3.13
  script:
    - pip install -r requirements.txt
    - pytest

build:
  stage: build
  image: python:3.13
  script:
    - pip install mkdocs-material
    - mkdocs build -d public
  artifacts:
    paths: [public]

pages:
  stage: publish
  image: alpine:3.22
  script:
    - ls public
  artifacts:
    paths: [public]
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

Artefakti kõrval on olemas ka **vahemälu** (`cache`). Vahemälu hoiab allalaaditud pakette, et järgmine käivitus oleks kiirem, ja töövoog peab õnnestuma ka ilma selleta. Artefakt on töö tulemus, mida järgmine töö vajab.

Töö `build` ehitab dokumentatsiooni kausta `public` ja jätab selle artefaktina alles. Töö nimega `pages` on GitLabis eriline: kausta `public` sisu avaldatakse veebilehena. Seda teenust nimetatakse **GitLab Pages** ja see vastab GitHub Pagesile, kus on selle kursuse materjal. Reegel `rules` lubab avaldada ainult harust `main`, et lehel ei oleks pooleli oleva haru sisu.

Sama ülesehitust kirjeldab samm-sammult [Patrick Elseni artikkel Rusti projekti näitel](https://dev.to/xfbs/how-to-make-use-of-the-gitlab-ci-for-rust-projects-4j1o). Artikkel on aastast 2022 ja kasutab võtit `only`, mille asemel on praegu `rules`.

??? question "Kontrolli ennast"
    Töö `build` ehitas kausta `public`, aga töö `pages` ütleb, et kausta ei ole. Mis puudu on?

    - A. Tööl `build` puudub `artifacts`.
    - B. Tööl `pages` puudub `image`.
    - C. Runner on liiga aeglane.

    ??? success "Vastus"
        A. Iga töö algab tühjast kaustast. Ilma artefaktita kaovad ehitatud failid koos töö konteineriga.

## 4. GitHub Actions ja GitLab CI kõrvuti

Sama kontroll näeb kahes tööriistas välja nii. GitHub Actions:

```yaml
on: push
jobs:
  lint:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v5
      - run: yamllint .
```

GitLab CI:

```yaml
lint:
  script:
    - yamllint .
```

GitLab toob koodi runnerisse ise, seepärast eraldi sammu selleks ei ole. Käivitaja on vaikimisi iga push.

??? note "Tabel 7.6. GitHub Actionsi ja GitLab CI mõisted"
    | Mõiste | GitHub Actions | GitLab CI |
    |---|---|---|
    | Fail | `.github/workflows/*.yml`, võib olla mitu | `.gitlab-ci.yml`, üks fail |
    | Kogu käivitus | workflow run | pipeline |
    | Tööde järjekord | `needs:` | `stages:`, lisaks on olemas `needs:` |
    | Töö sisu | `steps:` | `script:` |
    | Failid tööde vahel | `actions/upload-artifact` | `artifacts:` |
    | Veebileht repositooriumist | GitHub Pages | GitLab Pages |
    | Valmis tükid | action, võti `uses:` | `include:` ja komponendid |
    | Kus töö käivitub | `runs-on:` | `tags:` ja runner |
    | Millal töö käivitub | `on:` | `rules:` |
    | Saladused | Secrets | CI/CD variables |
    | Ülevaatus | pull request | merge request |

??? question "Kontrolli ennast"
    GitLabi töövoos on etapid `lint`, `deploy` ja `check`. Töö `lint` ebaõnnestub. Mis juhtub tööga `deploy`?

    - A. See käivitub ikka, sest see on eraldi töö.
    - B. Seda ei käivitata.
    - C. See käivitub, aga ilma muudatusteta.

    ??? success "Vastus"
        B. Järgmine etapp käivitub ainult siis, kui eelmise etapi tööd õnnestusid. GitLab näitab tööd olekus **skipped**.

## 5. Muudatustaotlus ja kaitstud haru

Kui töövoog paigaldab harust `main` serverisse, on iga push sellesse harusse muudatus tootmises. Seepärast tehakse muudatus eraldi harus ja `main`-i jõuab see **muudatustaotluse** kaudu. GitLabis on selle nimi merge request ja GitHubis pull request.

1. Muudatus tehakse harus ja saadetakse GitLabi.
2. Töövoog kontrollib haru. Paigaldust harust ei tehta.
3. Teine inimene vaatab muudatuse üle ja näeb samal lehel töövoo tulemust.
4. Liitmine viib muudatuse `main`-i ja sealt paigaldab selle töövoog.

Reegel `rules` määrab, millal töö käivitub:

```yaml
deploy:
  stage: deploy
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  script:
    - ansible-playbook veeb.yml
```

Haru `main` on GitLabis vaikimisi **kaitstud haru** (protected branch). Sinna saavad liita ja push'ida ainult Maintainer'i õigusega liikmed. Developer teeb haru ja muudatustaotluse.

### Keskkonnad

**Keskkond** (environment) on koht, kuhu rakendus paigaldatakse, näiteks tootmine. Võti `environment` seob paigalduse töö keskkonnaga. GitLab näitab siis lehel **Operate → Environments**, milline versioon kus töötab ja kes selle millal paigaldas.

```mermaid
flowchart LR
  M["haru main"] --> P["keskkond production<br>kasutajad"]
  T["haru uus-tekst<br>muudatustaotlus"] --> R["keskkond review/uus-tekst<br>ajutine koopia"]
```

<figure markdown="span">
  <figcaption>Joonis 7.9. Haru `main` paigaldatakse tootmisse, muudatustaotluse haru ajutisse keskkonda (Talvik, 2026).</figcaption>
</figure>

Suuremates projektides saab iga muudatustaotlus oma ajutise keskkonna (review app). Ülevaataja näeb muudatust töötavas rakenduses enne liitmist. Kui haru liidetakse, keskkond kustutatakse. Kubernetese klastris on iga selline keskkond eraldi nimeruum.

```yaml
deploy:
  stage: deploy
  environment: production
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  script:
    - ansible-playbook veeb.yml
```

??? question "Kontrolli ennast"
    Kust näeb pool aastat hiljem, kes muutis web01 lehe teksti ja kes selle heaks kiitis?

    - A. Serveri logist `/var/log/auth.log`.
    - B. Muudatustaotluse lehelt GitLabis.
    - C. Seda ei näe kusagilt.

    ??? success "Vastus"
        B. Muudatustaotluses on autor, ülevaataja, arutelu ja töövoo tulemus. Serverisse ei loginud keegi sisse, seega seal jälge ei ole.

## 6. Muutujad ja saladused

Paroole, tokeneid ja võtmeid Giti ei salvestata, sest Giti ajaloost on neid väga raske eemaldada. GitLabis hoitakse neid **CI/CD muutujatena** (variables). Töö saab muutuja väärtuse keskkonnamuutujana.

- Muutuja saab luua projekti, rühma või kogu serveri tasemel. Rühma muutuja kehtib kõigis rühma projektides.
- **Masked** tähendab, et väärtus peidetakse töö logis.
- **Protected** tähendab, et muutuja saavad ainult kaitstud harude tööd.

Kaitstud muutuja on põhjus, miks tootmise parool ei jõua suvalise haru töövoogu. Haru võib luua iga Developer, aga `main`-i jõuab ainult üle vaadatud kood.

Tavalise väärtuse, mis ei ole saladus, võib kirjutada otse faili `.gitlab-ci.yml` võtme `variables` alla:

```yaml
variables:
  KESKKOND: "test"
```

### Muutujad, mille GitLab annab ise

Osa muutujaid on igas töös olemas ilma, et keegi neid looks. Need on **eelmääratud muutujad** (predefined variables) ja nende nimi algab tähtedega `CI_`. Täielik loetelu on [GitLabi dokumentatsioonis](https://docs.gitlab.com/ci/variables/predefined_variables/).

??? note "Tabel 7.7. Sagedamini kasutatavad eelmääratud muutujad"
    | Muutuja | Mis selles on |
    |---|---|
    | `CI_COMMIT_BRANCH` | haru nimi, näiteks `main` |
    | `CI_COMMIT_SHORT_SHA` | commit'i lühike räsi, näiteks `8375ca97` |
    | `CI_PROJECT_PATH` | nimeruum ja projekt, näiteks `mtamm/k07-starter` |
    | `CI_PIPELINE_ID` | töövoo number |
    | `CI_REGISTRY` | GitLabi image'ite registri aadress |
    | `CI_REGISTRY_IMAGE` | selle projekti image'i aadress registris |
    | `CI_REGISTRY_USER`, `CI_REGISTRY_PASSWORD` | ajutine kasutaja ja parool registrisse, kehtivad ühe töö ajal |

Praktikumi reegel `if: $CI_COMMIT_BRANCH == "main"` kasutab ühte neist.

### Näide: image ehitatakse töövoos

3\. kohtumisel ehitasid image'i käsuga `docker build` ja saatsid selle Harborisse käsitsi. Töövoos teeb sama töö iga push'i järel. GitLabil on oma image'ite register ja sisselogimiseks annab GitLab tööle ajutise parooli, nii et ühtegi parooli ei ole vaja ise luua ega faili kirjutada.

```yaml
build-image:
  stage: build
  image: docker:28
  services:
    - docker:28-dind
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

- Töö ise käivitub konteineris, kus Dockerit ei ole. Rida `services` käivitab selle kõrvale teise konteineri, milles on Docker. Seda nimetatakse Docker in Docker ehk **DinD** ja runner peab seda lubama.
- Image'i silt on commit'i räsi. Nii on iga image'i kohta teada, millisest koodist see ehitati. Silt `latest` seda ei ütle.
- Parool loetakse muutujast ja antakse käsule `docker login` sisendi kaudu, et see ei jääks logisse.

Kursuse GitLabis ei ole image'ite register sisse lülitatud, seepärast on see näide ainult loengus. Sama töövoogu .NET-i rakenduse ja Dockerfile'iga kirjeldab samm-sammult [Jelle Verheyeni artikkel](https://faun.pub/building-a-docker-image-with-gitlab-ci-and-net-core-8f59681a86c4). Artikkel on aastast 2019: selles on silt `latest`, võti `only` ja parool käsureal.

??? question "Kontrolli ennast"
    Tootmises on viga ja on vaja teada, millisest koodist töötav image ehitati. Milline silt aitab?

    - A. `latest`
    - B. `v-uus`
    - C. commit'i räsi, näiteks `8375ca97`

    ??? success "Vastus"
        C. Räsi järgi leiab Gitist täpse commit'i. Silt `latest` näitab iga ehituse järel uuele image'ile.

## 7. Kui töövoog on punane

Ava **Build → Pipelines**, vajuta töövoole ja siis punasele tööle. Logi lõpus on käsk, mis ebaõnnestus, ja selle veateade. Kõigepealt tasub aru saada, mis liiki viga see on.

- **Konfiguratsioon**: GitLab ei saanud failist `.gitlab-ci.yml` aru ja töövoogu ei tekkinud. Faili saab kontrollida lehel **Build → Pipeline editor**.
- **Runner**: töö ootab, sest ükski runner seda ei võta.
- **Käsk**: mõni käsk lõppes veaga.
- **Sõltuvus**: pakett, image või väline teenus ei olnud kättesaadav.
- **Saladus**: muutuja puudub, on aegunud või on kaitstud ja töö käivitus kaitsmata harus.

Roheline töövoog tähendab, et töövoos kirjeldatud käsud õnnestusid. Asja, mida töövoog ei kontrolli, roheline värv ei tõesta.

??? note "Tabel 7.8. Sagedased põhjused"
    | Mida näed | Põhjus |
    |---|---|
    | töövoog on olekus `pending` | ükski runner ei võta tööd: runner ei tööta või silt ei klapi |
    | `yaml invalid` enne esimest tööd | fail `.gitlab-ci.yml` on vigane, ava **Build → Pipeline editor** |
    | `command not found` | tööriist ei ole shell-runneri masinasse paigaldatud |
    | `Permission denied (publickey)` | runner töötab kasutajana, kellel ei ole serveri SSH-võtit |
    | muutuja on tühi | muutuja on kaitstud, aga töö käivitus harus, mis ei ole kaitstud |

??? note "Tabel 7.9. Sagedasemad võtmed failis `.gitlab-ci.yml`"
    | Võti | Milleks |
    |---|---|
    | `stages` | etappide järjekord |
    | `stage` | millisesse etappi töö kuulub |
    | `script` | käsud, mille töö käivitab |
    | `image` | konteineri image, kus töö käivitub |
    | `tags` | milline runner töö võtab |
    | `rules` | millal töö käivitub |
    | `artifacts` | töö tulemus, mis jääb alles |
    | `cache` | allalaaditud paketid järgmise käivituse jaoks |
    | `variables` | väärtused, mis ei ole saladused |
    | `needs` | töö sõltub otse teisest tööst |
    | `include` | töövoo osa võetakse teisest failist või projektist |

??? abstract "Kokkuvõte"
    - GitLab ühendab repositooriumid, ülevaatuse ja töövood ning seda saab pidada oma serveris.
    - Projektid on rühmades. Õigused antakse rühma tasemel ja need päranduvad alla.
    - Töövoog koosneb etappidest ja töödest. Tööd käivitab runner.
    - Mõisted on GitHub Actionsiga samad, nimed on teised.
    - Muudatus jõuab `main`-i muudatustaotluse kaudu ja saladused on kaitstud muutujates.

??? info "Loe juurde"
    - [GitLab CI/CD sissejuhatus](https://docs.gitlab.com/ci/) ja [esimene töövoog samm-sammult](https://docs.gitlab.com/ci/quick_start/).
    - [Rühmad](https://docs.gitlab.com/user/group/) ja [rollide õigused](https://docs.gitlab.com/user/permissions/).
    - [GitHub Actionsilt GitLab CI-le](https://docs.gitlab.com/ci/migration/github_actions/): mõistete vastavus näidetega.
