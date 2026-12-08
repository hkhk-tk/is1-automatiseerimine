---
tags:
  - GitLab CI
  - Git
  - Praktikum
---

# Praktikum: oma projekt GitLabis

Eelmises praktikumis oli projekt valmis antud. Nüüd teed projekti ise: kõigepealt väikese prooviprojekti otse veebis ja siis paned GitLabi oma kursuse repositooriumi.

## Algseis ja tulemus

Kaust `~/kursus` on seotud GitHubiga nime `origin` all. Osade 1 ja 2 jaoks piisab GitLabi kontost. Osade 3–6 jaoks peavad praktikumi [Server muutub ainult push'iga](gitlab.md) osad 1–3 olema tehtud, sest runner töötab control'is.

Sinu ülesanne:

- loo projekt `proov` ja kirjuta sellele töövoog otse veebis;
- anna fail ühelt töölt teisele artefaktina;
- loo GitLabis tühi projekt `kursus`;
- anna projektile runner;
- lisa repositooriumile teine aadress nimega `gitlab`;
- kirjuta töövoog, mis kontrollib kausta `k02-ansible`.

??? abstract "Õpiväljundid"
    1. Oskad luua GitLabis uue projekti ja kirjutada töövoo veebis.
    2. Oskad kasutada jagatud runnerit, image'it ja artefakti.
    3. Oskad lisada olemasolevale repositooriumile teise aadressi ja saata koodi kahte kohta.
    4. Oskad kirjutada töövoo oma koodi kontrollimiseks.

## Osa 1 · Esimene töövoog veebis

Kursuse GitLabis on üks **jagatud runner**, mis on kõigi projektide jaoks olemas. See käivitab iga töö uues konteineris ja võtab tööd, millel silti ei ole. Väikese töövoo jaoks ei ole seega oma runnerit vaja.

**Eesmärk:** projektis `proov` on roheline töövoog ühe tööga.  
**Kontroll:** töö logis on sinu tekst ja kuupäev.  
**Kus:** brauser.

Vajuta GitLabis üleval **+** ja vali **New project/repository**, siis **Create blank project**. Nimeks kirjuta `proov`, nimeruumiks vali oma kasutajanimi ja nähtavuseks **Private**. Linnuke **Initialize repository with a README** jääb sisse. Vajuta **Create project**.

Ava projektis **Build → Pipeline editor** ja vajuta **Configure pipeline**. Kustuta näidis ja kirjuta asemele üks töö. Redaktor kontrollib faili kirjutamise ajal ja näitab üleval, kas see on korras.

??? example "Ülesanne: fail `.gitlab-ci.yml`"
    ```yaml
    tere:
      script:
        - echo "Minu esimene töö"
        - date
    ```

Vajuta all **Commit changes**. Ava **Build → Pipelines**, vajuta töövoole ja siis tööle `tere`.

??? success "Oodatav tulemus"
    Töövoog on **Passed**. Logis on read `Minu esimene töö`, kuupäev ja lõpus `Job succeeded`. Logi alguses on kirjas runner ja image `alpine:3.20`.

??? question "Kontrolli ennast"
    Töös ei ole rida `tags`. Milline runner selle töö võttis?

    - A. Runner control'is.
    - B. Jagatud runner.
    - C. Ükski, töö käivitus GitLabi serveris.

    ??? success "Vastus"
        B. Runner control'is võtab ainult tööd sildiga `control` ja on seotud teise projektiga. Sildita töö võtab jagatud runner.

## Osa 2 · Kaks etappi ja artefakt

Iga töö algab uues tühjas konteineris. Fail, mille üks töö tegi, kaob koos konteineriga. Võti `artifacts` jätab faili alles ja annab selle järgmise etapi tööle.

**Eesmärk:** töö `ehitus` teeb faili ja töö `kontroll` loeb seda.  
**Kontroll:** mõlemad tööd on rohelised ja faili saab veebist alla laadida.  
**Kus:** brauser, **Build → Pipeline editor**.

**Ennusta:** mis juhtub tööga `kontroll`, kui tööl `ehitus` ei ole plokki `artifacts`?

??? example "Ülesanne: asenda faili `.gitlab-ci.yml` sisu"
    ```yaml
    stages: [ehitus, kontroll]

    variables:
      TERVITUS: "Tere GitLabist"

    ehitus:
      stage: ehitus
      image: alpine:3.20
      script:
        - echo "$TERVITUS, töövoog $CI_PIPELINE_ID" > leht.txt
      artifacts:
        paths: [leht.txt]

    kontroll:
      stage: kontroll
      image: alpine:3.20
      script:
        - cat leht.txt
        - grep "Tere" leht.txt
    ```

Vajuta **Commit changes** ja ava töövoog.

??? success "Oodatav tulemus"
    Töövoos on kaks etappi ja mõlemad on rohelised. Töö `kontroll` logis on rida `Tere GitLabist, töövoog` koos töövoo numbriga. Töö `ehitus` lehel paremal on nupp **Download**, millega saab artefakti alla laadida.

??? success "Vastus"
    Töö `kontroll` ebaõnnestub veaga `No such file or directory`, sest fail jäi eelmise töö konteinerisse. Proovi järele: kustuta plokk `artifacts` ja tee commit.

Failis on kolme liiki väärtusi. `TERVITUS` on tavaline muutuja, mis on kirjas failis endas. `CI_PIPELINE_ID` on muutuja, mille GitLab annab ise. Paroole ja tokeneid faili ei kirjutata: need lähevad lehele **Settings → CI/CD → Variables**.

## Osa 3 · Tühi projekt oma koodile

Prooviprojekt sündis GitLabis. Kursuse kood on juba olemas, seepärast peab teine projekt olema tühi. Sama repositoorium võib olla korraga kahes kohas. GitHubi poolel ei muutu midagi, GitLab saab koodist teise koopia.

Vajuta GitLabis üleval **+** ja vali **New project/repository**, siis **Create blank project**. Nimeks kirjuta `kursus` ja nimeruumiks vali oma kasutajanimi. Võta ära linnuke **Initialize repository with a README**, sest kood on juba olemas. Vajuta **Create project**.

??? success "Oodatav tulemus"
    Projekti leht ütleb, et repositoorium on tühi, ja näitab käske koodi lisamiseks.

## Osa 4 · Runner projektile `kursus`

Ansible'i koodi kontrolliks on vaja tööriistu `yamllint` ja `ansible-lint`, mis on paigaldatud control'i. Jagatud runneri konteineris neid ei ole. Control'i runner on seotud ühe projektiga, seepärast vajab uus projekt oma runnerit. Ava projektis `kursus` **Settings → CI/CD → Runners** ja vajuta **New project runner**. Väljale **Tags** kirjuta `control` ja vajuta **Create runner**.

Käivita control'is GitLabi näidatud käsk koos `sudo`-ga. Kui käsk küsib:

- **GitLab instance URL**: vajuta Enter;
- **name for the runner**: `control-<kasutaja>-kursus`;
- **executor**: `shell`.

Teenust uuesti paigaldada ei ole vaja, sest see töötab juba sinu kasutajana.

??? success "Oodatav tulemus"
    `Runner registered successfully.` Projekti `kursus` lehel **Settings → CI/CD → Runners** on runner olekuga **Online**.

## Osa 5 · Teine aadress

Käsk `git remote add` lisab repositooriumile teise aadressi. Asenda `<kasutaja>` oma GitLabi kasutajanimega.

```bash
cd ~/kursus
git switch main
git remote add gitlab https://gitlab.lab.hkhk.lan/<kasutaja>/kursus.git
git remote -v
```

??? success "Oodatav tulemus"
    `git remote -v` näitab nelja rida: kaks nimega `origin` GitHubi aadressiga ja kaks nimega `gitlab` GitLabi aadressiga.

## Osa 6 · Töövoog oma koodile

`yamllint` kontrollib YAML-i süntaksit ja `ansible-lint` Ansible'i häid tavasid. Fail `.yamllint` tuleb starterist kaasa, et `yamllint` kasutaks samu reegleid kui eelmises praktikumis.

```bash
cp k07-gitlab/.yamllint .
nano .gitlab-ci.yml
```

??? example "Ülesanne: fail `.gitlab-ci.yml`"
    ```yaml
    ---
    stages: [lint]

    default:
      tags: [control]

    lint:
      stage: lint
      script:
        - yamllint k02-ansible
        - cd k02-ansible && ansible-lint
    ```

**Ennusta:** kuhu läheb kood käsuga `git push gitlab main` ja kuhu käsuga `git push`?

```bash
git add .gitlab-ci.yml .yamllint
git commit -m "GitLabi töövoog: lint"
git push gitlab main
```

??? success "Vastus"
    `git push gitlab main` saadab haru `main` GitLabi. `git push` ilma nimeta saadab koodi endiselt GitHubi, sest haru on seotud nimega `origin`.

Ava projektis `kursus` **Build → Pipelines** ja vajuta töövoole, seejärel tööle `lint`.

??? success "Oodatav tulemus"
    Töövoos on üks töö `lint`. `yamllint` võib näidata hoiatusi `missing document start`, need tööd punaseks ei tee.

??? warning "Kui töö `lint` on punane"
    Logi näitab faili ja rida. Paranda kood, tee commit ja käivita uuesti `git push gitlab main`.

??? warning "Kui `git push` ütleb `rejected`"
    Projekt ei olnud tühi, sest linnuke **Initialize repository with a README** jäi sisse. Kustuta projekt lehelt **Settings → General → Advanced → Delete project** ja loo see uuesti ilma linnukeseta.

## Töö esitamine

Projektis `proov` on roheline töövoog kahe etapiga ja projektis `kursus` on harus `main` töövoog tööga `lint`.

```bash
git remote -v
git log --oneline -1
```

Töövoo tulemuse näeb koolitaja GitLabis sinu projekti all **Build → Pipelines**.

## Lisaülesanded

??? example "1 · Kontroll kõigile kaustadele"
    Lisa töö `lint` käskudesse ka teised kaustad, kus on YAML-faile, näiteks `k05-k8s`. Vaata, mida `yamllint` nende kohta ütleb.

??? example "2 · Rühm ja liikmed"
    Vajuta GitLabis üleval **+** ja vali **New group**, siis **Create group**. Pane rühmale nimi ja vali nähtavuseks **Private**. Loo rühma sisse üks tühi projekt. Ava rühmas **Manage → Members** ja vaata, mis rollid on valikus. Ava **Settings → General** ja vaata, kuidas nähtavust muudetakse.
