---
tags:
  - GitLab CI
  - Git
  - Praktikum
---

# Praktikum: oma projekt GitLabis

Eelmises praktikumis oli projekt valmis antud. Nüüd paned GitLabi oma kursuse repositooriumi ja GitLab kontrollib 2. kohtumise Ansible'i koodi.

## Algseis ja tulemus

Kaust `~/kursus` on seotud GitHubiga nime `origin` all. Praktikumi [Server muutub ainult push'iga](gitlab.md) osad 1–3 on tehtud: GitLabi konto on olemas ja runner töötab control'is.

Sinu ülesanne:

- loo GitLabis tühi projekt `kursus`;
- anna projektile runner;
- lisa repositooriumile teine aadress nimega `gitlab`;
- kirjuta töövoog, mis kontrollib kausta `k02-ansible`.

??? abstract "Õpiväljundid"
    1. Oskad luua GitLabis uue tühja projekti.
    2. Oskad lisada olemasolevale repositooriumile teise aadressi ja saata koodi kahte kohta.
    3. Oskad kirjutada töövoo oma koodi kontrollimiseks.

## Osa 1 · Tühi projekt

Sama repositoorium võib olla korraga kahes kohas. GitHubi poolel ei muutu midagi, GitLab saab koodist teise koopia.

Vajuta GitLabis üleval **+** ja vali **New project/repository**, siis **Create blank project**. Nimeks kirjuta `kursus` ja nimeruumiks vali oma kasutajanimi. Võta ära linnuke **Initialize repository with a README**, sest kood on juba olemas. Vajuta **Create project**.

??? success "Oodatav tulemus"
    Projekti leht ütleb, et repositoorium on tühi, ja näitab käske koodi lisamiseks.

## Osa 2 · Runner

Runner on seotud ühe projektiga, seepärast vajab uus projekt oma runnerit. Ava projektis `kursus` **Settings → CI/CD → Runners** ja vajuta **New project runner**. Väljale **Tags** kirjuta `control` ja vajuta **Create runner**.

Käivita control'is GitLabi näidatud käsk koos `sudo`-ga. Kui käsk küsib:

- **GitLab instance URL**: vajuta Enter;
- **name for the runner**: `control-<kasutaja>-kursus`;
- **executor**: `shell`.

Teenust uuesti paigaldada ei ole vaja, sest see töötab juba sinu kasutajana.

??? success "Oodatav tulemus"
    `Runner registered successfully.` Projekti `kursus` lehel **Settings → CI/CD → Runners** on runner olekuga **Online**.

## Osa 3 · Teine aadress

Käsk `git remote add` lisab repositooriumile teise aadressi. Asenda `<kasutaja>` oma GitLabi kasutajanimega.

```bash
cd ~/kursus
git switch main
git remote add gitlab https://gitlab.lab.hkhk.lan/<kasutaja>/kursus.git
git remote -v
```

??? success "Oodatav tulemus"
    `git remote -v` näitab nelja rida: kaks nimega `origin` GitHubi aadressiga ja kaks nimega `gitlab` GitLabi aadressiga.

## Osa 4 · Töövoog oma koodile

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

Projektis `kursus` on harus `main` töövoog tööga `lint`.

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
