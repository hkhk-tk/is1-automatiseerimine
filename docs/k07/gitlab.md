---
tags:
  - GitLab CI
  - Ansible
  - Praktikum
---

# Praktikum: server muutub ainult push'iga

Täna paned GitLabi töövoo web01 seadistama: sina muudad koodi ja teed push'i, töövoog kontrollib koodi ja käivitab Ansible'i.

**Edenemine:** laboritahvel <http://192.168.125.187:8093/> (VPN-iga).

??? abstract "Õpiväljundid"
    1. Oskad teha GitLabis projektist oma koopia ja klooni selle control'i.
    2. Oskad paigaldada GitLab Runneri ja registreerida selle oma projektile.
    3. Oskad kirjutada `.gitlab-ci.yml` faili, milles on kolm stage'i: lint, deploy ja check.
    4. Oskad muuta serverit ainult push'iga ja näed, kuidas töövoog vea enne serverit kinni peab.
    5. Oskad viia muudatuse serverisse merge request'i kaudu ja hoida väärtusi GitLabi muutujates.
    6. Oskad lisada olemasolevale repositooriumile teise aadressi ja panna GitLabi oma projekti.

<figure markdown="span">
  ![Sina teed git push, GitLab loeb faili .gitlab-ci.yml ja annab töö runnerile, mis töötab control'is sinu kasutajana. Runner käivitab järjest lint, deploy ja check; deploy ühendub SSH-ga web01-ga, kus on leht pordil 8081 ja tervitustekst](assets/k07_gitlab_töövoog.svg)
  <figcaption>Joonis 7.1. Push käivitab töövoo, runner control'is teeb kolm sammu ja deploy seadistab web01 (Talvik, 2026).</figcaption>
</figure>

1\. kohtumisel tegid sama asja käsitsi, 2. kohtumisel Ansible'iga. Täna käivitab Ansible'i töövoog: serverisse ei logi keegi käsitsi sisse, muudatus jõuab sinna ainult Giti kaudu.

Rida **Ennusta** tähendab, et enne käsku mõtled läbi, mis juhtub. Vastus on kokkuvolditud plokis.

??? info "Testitud versioonid"
    GitLab CE 19.6, GitLab Runner 19.5, ansible-lint 6.17, Ubuntu 24.04.

## Osa 1 · Oma koopia ja esimene käsitsi käivitus

Kõigepealt käivitad playbook'i ise. Siis tead, mida töövoog hiljem sinu eest teeb.

**Eesmärk:** projekt `k07-starter` on sinu GitLabi kontol ja control'is ning `ansible-playbook veeb.yml` paneb web01-le lehe.  
**Kontroll:** `curl http://<web01 IP>:8081` näitab rida `Kohv on olemas.`.  
**Kus:** brauser ja control, kaust `~/kursus/k07-gitlab`.

### 1.1 Loo GitLabi konto

Kursuse GitLab töötab kooli sisevõrgus. Konto teed ise.

1. Ava <https://gitlab.lab.hkhk.lan> ja vajuta **Register now**.
2. Kasutajanimeks kirjuta sama nimi nagu GitHubis. E-postiks kirjuta oma kooli aadress `…@hkhk.edu.ee`, sest teiste aadressidega kontot luua ei saa.
3. Vali parool ja vajuta **Register**. GitLab võib küsida rolli ja eesmärki: vali sobiv ja jätka.

??? success "Oodatav tulemus"
    Oled sisse logitud ja paremal üleval on sinu kasutajanimi.

??? warning "Kui aadress ei avane"
    VPN-iga sülearvuti ei pruugi nime `gitlab.lab.hkhk.lan` leida. Ava <https://192.168.100.56> ja nõustu sertifikaadi hoiatusega. Control'is töötab nimi alati.

### 1.2 Tee oma koopia

Koopia (**fork**) on projekt sinu kontol, mida saad vabalt muuta. Pärast sisselogimist on avaleht tühi, sest seal on ainult sinu enda projektid ja neid veel ei ole.

1. Ava projekt **is126-automatiseerimine / k07-starter** aadressilt <https://gitlab.lab.hkhk.lan/is126-automatiseerimine/k07-starter>. Kui avasid GitLabi IP-aadressiga, on aadress <https://192.168.100.56/is126-automatiseerimine/k07-starter>.
2. Vajuta paremal üleval **Fork**.
3. Nimeruumiks vali oma kasutajanimi ja vajuta **Fork project**.

??? warning "Kui projekti ei leia"
    Kirjuta ülal otsingukasti `k07-starter` või vali vasakult menüüst **Explore** ja seal **Projects**. Kui projekt ikka ei paista, kontrolli paremalt ülevalt, et oled sisse logitud.

??? success "Oodatav tulemus"
    Aadress on `https://gitlab.lab.hkhk.lan/<kasutaja>/k07-starter` ja failide nimekirjas on `veeb.yml`, `inventory.ini`, `ansible.cfg` ja kaust `templates`.

### 1.3 Klooni control'i

Vajuta projekti lehel **Code** ja kopeeri **Clone with HTTPS** aadress. Git küsib kasutajanime ja parooli. Käsk `credential.helper` hoiab need neli tundi meeles, et neid iga push'i ajal uuesti ei küsitaks.

```bash
git config --global credential.helper 'cache --timeout=14400'
cd ~/kursus
git clone https://gitlab.lab.hkhk.lan/<kasutaja>/k07-starter.git k07-gitlab
cd k07-gitlab
ls
```

??? success "Oodatav tulemus"
    `ls` näitab faile `README.md`, `ansible.cfg`, `inventory.ini`, `templates` ja `veeb.yml`.

### 1.4 Pane inventory'sse oma web01

Starteris on web01 aadress `192.168.125.X`. Sinu web01 aadress on 2. kohtumise inventory's.

```bash
grep web01 ~/kursus/k02-ansible/inventory.ini
nano inventory.ini
```

??? example "Ülesanne: fail `inventory.ini`"
    ```ini
    [web]
    web01 ansible_host=192.168.125.<sinu web01>
    ```

### 1.5 Käivita playbook ise

Playbook paigaldab nginxi, paneb pordile 8081 lehe ja kirjutab SSH tervitusteksti (**motd**). 2. kohtumise leht pordil 80 jääb puutumata.

```bash
ansible-playbook veeb.yml
curl http://<web01 IP>:8081
```

??? success "Oodatav tulemus"
    Playbook lõpeb reaga `failed=0` ja `curl` näitab `<h1>Kohv on olemas.</h1>`.

**Ennusta:** mida näitab teine `ansible-playbook veeb.yml`?

??? success "Vastus"
    `changed=0`. Ansible võrdleb soovitud olekut tegelikuga ja kõik on juba õige.

Tee see muudatus commit'iks ja saada GitLabi:

```bash
git add inventory.ini
git commit -m "Minu web01"
git push
```

## Osa 2 · Runner control'is

GitLab ise käske ei käivita. Töö teeb **runner**: programm, mis küsib GitLabilt tööd ja käivitab selle oma masinas. Sinu runner töötab control'is sinu kasutajana, sest just sellel kasutajal on SSH-võti web01 jaoks.

**Eesmärk:** projekti runner on GitLabis roheline.  
**Kontroll:** **Settings → CI/CD → Runners** all on sinu runner olekuga **Online**.  
**Kus:** control ja brauser.

### 2.1 Paigalda runner ja kontrollitööriistad

```bash
curl -fsSL https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | sudo bash
sudo apt-get install -y gitlab-runner yamllint ansible-lint
gitlab-runner --version
```

??? success "Oodatav tulemus"
    `gitlab-runner --version` näitab versiooni, näiteks `Version: 19.5.3`.

### 2.2 Loo runner GitLabis

Ava oma projektis **Settings → CI/CD → Runners** ja vajuta **New project runner**. Väljale **Tags** kirjuta `control` ja vajuta **Create runner**. GitLab näitab käsku `gitlab-runner register` koos tokeniga. Token on salajane: ära pane seda faili ega ekraanipildile.

Käivita control'is GitLabi näidatud käsk koos `sudo`-ga. Kui käsk küsib:

- **GitLab instance URL**: vajuta Enter (`https://gitlab.lab.hkhk.lan`);
- **name for the runner**: `control-<kasutaja>`;
- **executor**: `shell`.

??? success "Oodatav tulemus"
    `Runner registered successfully.`

### 2.3 Käivita runner oma kasutajana

Vaikimisi töötab runner kasutajana `gitlab-runner`, kellel pole SSH-võtit. Teenus paigaldatakse uuesti nii, et see töötab sinu kasutajana. Töökaust peab olema enne olemas.

```bash
mkdir -p ~/gitlab-runner
sudo gitlab-runner uninstall
sudo gitlab-runner install --user $USER --working-directory $HOME/gitlab-runner
sudo systemctl daemon-reload
sudo systemctl restart gitlab-runner
systemctl is-active gitlab-runner
```

??? success "Oodatav tulemus"
    `active`. GitLabis on runner **Online** (vajadusel värskenda lehte).

??? warning "Kui teenus ei käivitu: `chdir /home/... no such file or directory`"
    Töökaust puudub. Käivita `mkdir -p ~/gitlab-runner` ja `sudo systemctl restart gitlab-runner`.

Ubuntu fail `~/.bash_logout` puhastab väljalogimisel ekraani. Runneri shell'is see ebaõnnestub ja iga töö kukub veaga `prepare environment: exit status 1`. Tõsta fail kõrvale:

```bash
mv ~/.bash_logout ~/.bash_logout.vana
```

## Osa 3 · Töövoog

Töövoog on fail `.gitlab-ci.yml` projekti juurkaustas. **Stage** on töövoo etapp ja **job** on töö, mis etapis käivitub. Etapid käivituvad järjest: kui üks kukub, järgmisi ei käivitata.

**Eesmärk:** töövoos on kolm etappi ja kõik on rohelised.  
**Kontroll:** projektis **Build → Pipelines** on viimane töövoog **Passed**.  
**Kus:** control, kaust `~/kursus/k07-gitlab`.

### 3.1 Esimene etapp: lint

`yamllint` kontrollib YAML-i süntaksit ja `ansible-lint` Ansible'i häid tavasid. Rida `tags: [control]` ütleb, et töö läheb sinu runnerile.

??? example "Ülesanne: fail `.gitlab-ci.yml`"
    ```yaml
    ---
    stages: [lint]

    default:
      tags: [control]

    lint:
      stage: lint
      script:
        - yamllint .
        - ansible-lint veeb.yml
    ```

```bash
git add .gitlab-ci.yml
git commit -m "Töövoog: lint"
git push
```

Ava **Build → Pipelines** ja vajuta töövoole, seejärel tööle `lint`. Logis näed käske ja nende väljundit.

??? success "Oodatav tulemus"
    Töövoog on **Passed** ja töö `lint` logi lõpus on `Job succeeded`.

??? warning "Kui töövoog jääb olekusse `pending`"
    Ükski runner ei võta tööd. Kontrolli, et runneril on GitLabis silt `control` ja olek **Online** ning control'is `systemctl is-active gitlab-runner` on `active`.

### 3.2 Teine ja kolmas etapp: deploy ja check

Deploy käivitab sama playbook'i, mille osas 1 ise käivitasid. Check kontrollib, et leht vastab. `curl -f` lõpetab veaga, kui leht ei vasta, ja siis on töö punane.

??? example "Ülesanne: `.gitlab-ci.yml` uus sisu"
    ```yaml
    ---
    stages: [lint, deploy, check]

    default:
      tags: [control]

    lint:
      stage: lint
      script:
        - yamllint .
        - ansible-lint veeb.yml

    deploy:
      stage: deploy
      script:
        - ansible-playbook veeb.yml

    check:
      stage: check
      script:
        - curl -fsS http://<web01 IP>:8081/ | grep -i "kohv"
    ```

**Ennusta:** mitu muudatust (`changed`) teeb deploy, kui sa playbook'i midagi ei muutnud?

```bash
git add .gitlab-ci.yml
git commit -m "Töövoog: deploy ja check"
git push
```

??? success "Oodatav tulemus"
    Kõik kolm etappi on rohelised. Töö `deploy` logis on `changed=0`, sest web01 oli juba õiges olekus.

## Osa 4 · Muudatus jõuab serverisse push'iga

Nüüd muudad serverit ilma sinna sisse logimata. Lehe tekst tuleb muutujast `teade` failis `veeb.yml`.

```bash
nano veeb.yml
```

??? example "Ülesanne: muuda rida failis `veeb.yml`"
    ```yaml
        teade: "Kohv on otsas. Teatas Ansible."
    ```

```bash
git commit -am "Kohv otsas"
git push
```

Oota, kuni töövoog on roheline, ja vaata tulemust:

```bash
curl http://<web01 IP>:8081
ssh <web01 IP> cat /etc/motd
```

??? success "Oodatav tulemus"
    Leht näitab `Kohv on otsas. Teatas Ansible.` ja tervitustekst ütleb, et seda serverit seadistab GitLab.

??? question "Kontrolli ennast"
    Kus on kirjas, mis tekst web01-l on, ja kes selle sinna pani?

    ??? success "Vastus"
        Tekst on Gitis failis `veeb.yml`. Sinna pani selle töövoog, mis käivitas Ansible'i. Giti ajaloost näed, kes ja millal teksti muutis.

## Osa 5 · Viga, mille töövoog kinni peab

<figure markdown="span">
  ![Push katkise YAML-iga: lint on punane ja failed, deploy ja check on hallid skipped, web01-l jääb vana leht](assets/k07_gitlab_viga.svg)
  <figcaption>Joonis 7.2. Kui lint kukub, deploy'd ei tehta ja server jääb puutumata (Talvik, 2026).</figcaption>
</figure>

Tee meelega viga: lisa failis `veeb.yml` muutuja `teade` järele rida, mille sulg jääb kinni panemata.

??? example "Ülesanne: vigane rida failis `veeb.yml`"
    ```yaml
        teade: "Katki"
        vale: [
    ```

**Ennusta:** milline etapp läheb punaseks ja mis tekst on pärast seda web01 lehel?

```bash
git commit -am "Katkine YAML"
git push
```

??? success "Vastus"
    `lint` on punane ja `deploy` ning `check` on **skipped**. Leht näitab endiselt `Kohv on otsas. Teatas Ansible.`: vigane kood serverisse ei jõudnud.

??? question "Leia põhjus"
    Ava töö `lint` logi. Mis fail ja mis rida on vigane?

    ??? success "Vastus"
        `yamllint` näitab faili `veeb.yml` ja rida, kus sulg jäi kinni panemata, näiteks `syntax error: expected ',' or ']'`.

Eemalda vigane rida, tee commit ja push. Töövoog on jälle roheline.

## Osa 6 · Muudatus käib läbi merge request'i

Ettevõttes ei saadeta muudatust otse harusse `main`, millest töövoog serverit seadistab. Muudatus tehakse eraldi harus, töövoog kontrollib seda ja teine inimene vaatab selle üle. Alles liitmine (**merge request**) viib muudatuse `main`-i ja sealt serverisse.

**Eesmärk:** harus käivitub ainult lint, pärast liitmist `main`-i teeb töövoog ka deploy'i.  
**Kontroll:** haru töövoos on üks töö `lint`, liitmise järel on lehel uus tekst.  
**Kus:** control ja brauser.

### 6.1 Deploy ainult harust `main`

Võti `rules` ütleb, millal töö käivitub. Muutuja `CI_COMMIT_BRANCH` on haru nimi, mille GitLab annab igale tööle.

??? example "Ülesanne: lisa töödele `deploy` ja `check` reegel"
    ```yaml
    deploy:
      stage: deploy
      rules:
        - if: $CI_COMMIT_BRANCH == "main"
      script:
        - ansible-playbook veeb.yml

    check:
      stage: check
      rules:
        - if: $CI_COMMIT_BRANCH == "main"
      script:
        - curl -fsS http://<web01 IP>:8081/ | grep -i "kohv"
    ```

```bash
git commit -am "Deploy ainult main"
git push
```

### 6.2 Muudatus harus

```bash
git switch -c uus-tekst
nano veeb.yml
```

??? example "Ülesanne: muuda rida failis `veeb.yml`"
    ```yaml
        teade: "Kohv on keemas. Teatas Ansible."
    ```

**Ennusta:** mitu tööd on selle haru töövoos ja mis tekst on pärast seda lehel?

```bash
git commit -am "Kohv keemas"
git push -u origin uus-tekst
```

??? success "Vastus"
    Haru töövoos on ainult `lint`. Leht näitab endiselt `Kohv on otsas. Teatas Ansible.`: muudatus on kontrollitud, aga serverisse see veel ei jõudnud.

### 6.3 Merge request ja liitmine

Push'i järel näitab GitLab projekti lehel nuppu **Create merge request**. Vajuta seda, kirjuta pealkiri ja vajuta **Create merge request**. Lehel on töövoo tulemus ja muudatus (**Changes**). Kui lint on roheline, vajuta **Merge**.

??? success "Oodatav tulemus"
    `main`-is käivitub uus töövoog kolme tööga ja pärast seda näitab leht `Kohv on keemas. Teatas Ansible.`.

Too muudatus oma masinasse ja mine tagasi harule `main`:

```bash
git switch main
git pull
```

??? question "Kontrolli ennast"
    Kus näeb pärast, kes muudatuse tegi, kes selle heaks kiitis ja millal see serverisse jõudis?

    ??? success "Vastus"
        Merge request'i lehel: seal on autor, liitja, kommentaarid ja töövoo tulemus. Töövoo logis on deploy'i aeg.

## Osa 7 · Teade GitLabi muutujast

Kõik väärtused ei pea olema koodis. GitLab hoiab projekti **muutujaid** (CI/CD variables) ja annab need tööle keskkonnamuutujatena. Nii saab väärtust muuta ilma koodi muutmata. Samamoodi hoitakse paroole ja tokeneid: need ei lähe Giti.

**Eesmärk:** lehe tekst tuleb GitLabi muutujast `TEADE`.  
**Kontroll:** muutuja muutmine ja töövoo käivitamine muudab lehte, kood jääb samaks.  
**Kus:** brauser ja control.

### 7.1 Muutuja GitLabis

Ava **Settings → CI/CD → Variables** ja vajuta **Add variable**. **Key** on `TEADE`, **Value** näiteks `Kohvimasin parandatud. Teatas töövoog.` Linnuke **Protect variable** jääb alles: siis saavad muutuja ainult kaitstud harud, nagu `main`. Vajuta **Add variable**.

### 7.2 Playbook loeb muutuja

Ansible'i `lookup('env', ...)` loeb keskkonnamuutujat. Kui muutujat pole, näiteks kui käivitad playbook'i ise control'is, kasutatakse vaikimisi teksti.

??? example "Ülesanne: muuda rida failis `veeb.yml`"
    ```yaml
        teade: "{{ lookup('env', 'TEADE') | default('Kohv on olemas.', true) }}"
    ```

??? example "Ülesanne: töö `check` kontrollib sama teksti"
    ```yaml
        - curl -fsS http://<web01 IP>:8081/ | grep -F "$TEADE"
    ```

```bash
git commit -am "Teade GitLabi muutujast"
git push
```

??? success "Oodatav tulemus"
    Pärast töövoogu näitab leht `Kohvimasin parandatud. Teatas töövoog.`

Muuda nüüd ainult muutujat: **Settings → CI/CD → Variables**, muutuja `TEADE` juures pliiats, uus väärtus näiteks `Kohv on jälle otsas. Teatas töövoog.` Käivita töövoog ilma koodi muutmata: **Build → Pipelines → New pipeline → Run pipeline**.

??? success "Oodatav tulemus"
    Leht näitab uut teksti. Gitis ei muutunud midagi.

## Osa 8 · Oma projekt GitLabis

Osades 1–7 oli projekt valmis antud. Siin paned GitLabi oma kursuse repositooriumi ja GitLab kontrollib 2. kohtumise Ansible'i koodi. Sama repositoorium võib olla korraga kahes kohas: kaust `~/kursus` on seotud GitHubiga nime `origin` all ja GitLab saab teise nime `gitlab`.

**Eesmärk:** kaust `~/kursus` on ka GitLabis ja töövoog kontrollib kausta `k02-ansible`.  
**Kontroll:** projektis `kursus` on **Build → Pipelines** all töövoog tööga `lint`.  
**Kus:** brauser ja control, kaust `~/kursus`.

### 8.1 Loo tühi projekt

Vajuta GitLabis üleval **+** ja vali **New project/repository**, siis **Create blank project**. Nimeks kirjuta `kursus` ja nimeruumiks vali oma kasutajanimi. Võta ära linnuke **Initialize repository with a README**, sest kood on juba olemas. Vajuta **Create project**.

??? success "Oodatav tulemus"
    Projekti leht ütleb, et repositoorium on tühi, ja näitab käske koodi lisamiseks.

### 8.2 Anna projektile runner

Runner on seotud ühe projektiga, seepärast vajab uus projekt oma runnerit. Korda sammu 2.2 projektis `kursus`: silt on jälle `control` ja nimeks sobib `control-<kasutaja>-kursus`. Sammu 2.3 ei ole vaja korrata, sest teenus töötab juba sinu kasutajana.

??? success "Oodatav tulemus"
    Projekti `kursus` lehel **Settings → CI/CD → Runners** on runner olekuga **Online**.

### 8.3 Lisa teine aadress ja töövoog

Käsk `git remote add` lisab repositooriumile teise aadressi. Fail `.yamllint` tuleb starterist kaasa, et `yamllint` kasutaks samu reegleid.

```bash
cd ~/kursus
git switch main
git remote add gitlab https://gitlab.lab.hkhk.lan/<kasutaja>/kursus.git
git remote -v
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

??? success "Oodatav tulemus"
    Projektis `kursus` on töövoog ühe tööga `lint`. `yamllint` võib näidata hoiatusi `missing document start`, need tööd punaseks ei tee.

??? warning "Kui töö `lint` on punane"
    Logi näitab faili ja rida. Paranda kood, tee commit ja käivita uuesti `git push gitlab main`. Selleks kontroll ongi: viga leitakse enne, kui kood serverisse jõuab.

## Töö esitamine

Projekti viimane töövoog harus `main` on roheline, projektis on liidetud merge request ja web01 lehe tekst tuleb muutujast `TEADE`.

```bash
git status
git log --oneline -3
```

Edenemist näed laboritahvlil. Töövoo tulemuse näeb koolitaja GitLabis sinu projekti all **Build → Pipelines**.

## Lisaülesanded

??? example "1 · Töövoo märk README-s"
    Ava **Settings → CI/CD → General pipelines → Pipeline status** ja kopeeri Markdowni rida README algusesse. Märk näitab, kas viimane töövoog õnnestus.

??? example "2 · Merge request'i kinnitus"
    Ava **Settings → Merge requests** ja märgi **Pipelines must succeed**. Nüüd ei saa liita merge request'i, mille töövoog on punane. Proovi katkise YAML-iga harust.

??? info "Loe juurde"
    - [GitLab CI/CD sissejuhatus](https://docs.gitlab.com/ci/): töövoo, etapi ja töö mõisted.
    - [`.gitlab-ci.yml` võtmed](https://docs.gitlab.com/ci/yaml/).
    - [GitLab Runneri shell executor](https://docs.gitlab.com/runner/executors/shell/).
