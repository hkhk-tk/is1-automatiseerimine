---
tags:
  - Kokkuvõte
  - Loeng
---

# Loeng: kursuse kokkuvõte

1\. kohtumisel tegid web01-le kausta ja faili nelja käsuga. Täna muutis web01 lehte töövoog, kui sina tegid push'i. Vahepeal oli iga kohtumine üks samm sinnapoole, et masinaid ei seadistata käsitsi.

??? abstract "Õpiväljundid"
    Pärast kokkuvõtet oskad:

    - selgitada iga kohtumise kohta, mida see muutis masinate seadistamise viisis;
    - selgitada, miks käsitsi tehtud muudatus serveris järgmisel käivitusel kaob;
    - eristada töövoogu, mis viib muudatuse serverisse, ja tööriista, mis tõmbab selle Gitist ise.

<figure markdown="span">
  ![Mõttekaart: keskel automatiseerimine, seitse kohtumist. Ümber: 1 Bash ja Ansible, sama fail käsitsi, skriptiga ja playbook'iga; 2 rollid, üks käsk seadistab kogu labori; 3 Docker, uus versioon on uus konteiner; 4 OpenTofu, VM-id koodist, enne plaan; 5 Kubernetes, kustutatud pod tuleb tagasi; 6 AWS ja Actions, masin tekib ja kaob koodiga; 7 GitLab CI, web01 muutub push'iga](assets/k07_kursuse_pilt.svg)
  <figcaption>Joonis 7.3. Seitse kohtumist sama laboriga (Talvik, 2026).</figcaption>
</figure>

## 1. Seitse kohtumist

| Kohtumine | Mida automatiseerimise kohta õpid | Tööriist on ainult vahend |
|---|---|---|
| 1 | Korduv käsitsi töö muutub skriptiks. Skript kordab käske, aga soovitud olekut kirjeldav tööriist muudab ainult seda, mis on vaja. | Bash, Ansible |
| 2 | Seadistus on kood: seda saab taaskasutada, saladused hoitakse koodist eraldi ja muudatus käib järjekorras: kontroll, eelvaade, üks masin, siis kõik. | Ansible |
| 3 | Rakendus pakitakse muutumatuks artefaktiks. Viga ei parandata töötavas konteineris, vaid see asendatakse uuega. Andmed ja seadistus hoitakse eraldi. | Docker |
| 4 | Taristu on kood. Enne muudatust vaadatakse plaani ja state teab, mis on loodud. | OpenTofu |
| 5 | Kirjeldatakse soovitud olek ja süsteem hoiab seda ise: kustutatud osa tuleb ise tagasi. | Kubernetes |
| 6 | Pilv on API: masin tekib koodist ja kaob koodiga. Koristus kuulub automaatika juurde, sest tööle jäänud masin maksab. CI kontrollib iga muudatust. | AWS, GitHub Actions |
| 7 | Server muutub ainult Giti kaudu: töövoog on värav, mis peatab vea, ja muudatus vaadatakse merge request'is üle. Push- ja pull-mudel. | GitLab CI, Argo CD |

*Tabel 7.1. Mida iga kohtumine automatiseerimise kohta õpetas.*

??? question "Kontrolli ennast"
    1. Mis juhtus 1. kohtumise skripti ja playbook'i teisel käivitusel?
    2. Miks ei paigaldata uut versiooni töötavasse konteinerisse?

    ??? success "Vastused"
        1. Skript käivitas kõik käsud uuesti. Playbook võrdles faili soovitud olekuga ja ei muutnud midagi: `changed=0`.
        2. Konteiner tehakse image'ist. Konteineris tehtud muudatus kaob järgmisel asendamisel ja keegi ei tea, mis seal muudeti. Uus versioon on uus image ja uus konteiner.

## 2. Käsitsi muudatus

Kõigil kohtumistel oli sama muster: kood Gitis kirjeldab, milline masin peab olema, ja tööriist teeb masina selliseks. Käsitsi tehtud muudatust koodis ei ole. Seepärast kaob see järgmisel käivitusel: Ansible kirjutab faili üle, Kubernetes asendab pod'i ja OpenTofu plaan näitab erinevust.

??? question "Kontrolli ennast"
    Keegi logib web01-sse sisse ja muudab K7 lehe teksti käsitsi, sest nii on kiirem. Mis juhtub järgmise töövoo käivitusega?

    ??? success "Vastus"
        Deploy käivitab Ansible'i, mis kirjutab lehe malli järgi uuesti. Käsitsi muudatus kaob. Kui tekst peab muutuma, tuleb muuta koodi või GitLabi muutujat `TEADE`.

## 3. Töövoog viib, Argo CD tõmbab

7\. kohtumise töövoog ühendub web01-ga SSH-ga ja käivitab Ansible'i. Muudatuse viib serverisse töövoog ja selleks on runneril serveri võti.

Kubernetese klastrites kasutatakse sageli teist viisi. [Argo CD](https://argo-cd.readthedocs.io/en/stable/) töötab klastri sees, vaatab Giti repositooriumi ja tõmbab muudatused ise. Kui keegi muudab klastris midagi käsitsi, taastab Argo CD selle, mis on Gitis. Seda nimetatakse **GitOps**'iks. Töövoog ei vaja klastri võtit, sest klaster küsib Gitilt ise.

??? note "Tabel 7.2. Töövoog ja Argo CD"
    | | Töövoog (GitLab CI, GitHub Actions) | Argo CD |
    |---|---|---|
    | Kes muudatuse teeb | runner ühendub serveriga | Argo CD klastris tõmbab Gitist |
    | Mida töövoog vajab | serveri SSH-võtit või tokenit | ainult ligipääsu Gitile |
    | Käsitsi muudatus serveris | jääb alles järgmise käivituseni | taastatakse kohe |
    | Kus kasutatakse | serverid, VM-id, pilveressursid | Kubernetese klastrid |

GitLabil on sama töö jaoks oma agent, mis paigaldatakse klastrisse ja hoiab ühendust GitLabiga. Muudatuste tõmbamiseks kasutatakse koos agendiga tavaliselt tööriista Flux. Terve näide AWS-i klastriga on töötoas [GitLab for EKS](https://gitlab-for-eks.awsworkshop.io/040_gitlab_gitops_via_agent.html).

5\. kohtumise lisaülesandes saad Argo CD oma k3s klastrisse paigaldada.

## 4. Terviklahendus ühel pildil

Töökohas on need tööriistad ühendatud üheks ahelaks. Joonisel on ühe ettevõtte lahendus Google'i pilves. Tööriistade nimed on osalt teised, aga iga kast teeb tööd, mida sellel kursusel ise tegid.

<figure markdown="span">
  ![Arendaja saadab koodi GitHubi. Jenkins käivitab esimese töövoo: SonarQube, Trivy ja OWASP skannivad koodi, Docker ehitab image'i, Trivy skannib image'i ja see läheb registrisse Artifact Registry. Paigalduse kirjeldus on teises GitHubi repositooriumis Helmi kujul ja Argo CD tõmbab selle Kubernetese klastrisse. Teine töövoog loob klastri Terraformiga. Klastrit jälgivad Prometheus ja Grafana ning kasutaja jõuab rakenduseni domeeni kaudu.](assets/k07_naide_gcp.png){ width="860" }
  <figcaption>Joonis 7.6. Rakenduse tee koodist kasutajani Google'i pilves. Allikas: gcpcloudhub.in.</figcaption>
</figure>

Joonisel on kaks töövoogu. Esimene viib rakenduse koodist klastrisse. Teine loob Terraformiga klastri, kus rakendus töötab.

| Joonisel | Mida see teeb | Sellel kursusel |
|---|---|---|
| GitHub | hoiab koodi ja muudatustaotlusi | GitHub, 7. kohtumisel GitLab |
| Jenkins | käivitab töövoo iga push'i järel | GitHub Actions, GitLab CI |
| SonarQube, Trivy, OWASP | otsivad koodist ja sõltuvustest vigu ja turvaauke | Checkov, `yamllint`, `ansible-lint` |
| Docker | ehitab image'i | 3. kohtumine |
| Artifact Registry | hoiab image'eid | Harbor |
| teine GitHubi repositoorium ja Helm | kirjeldab, mis klastris töötama peab | 5. kohtumise YAML-failid |
| Argo CD | tõmbab kirjelduse Gitist klastrisse | 5. kohtumise lisaülesanne |
| Terraform | loob klastri koodist | OpenTofu |
| Google Kubernetes Engine | Kubernetese klaster pilves | k3s, 6. kohtumisel AWS |
| Prometheus, Grafana | jälgivad, kas rakendus töötab | sellel kursusel ei olnud |
| Hostinger | domeeninimi ja HTTPS | sellel kursusel ei olnud |

*Tabel 7.11. Joonise tööriistad ja nende vasted kursusel.*

??? question "Kontrolli ennast"
    Kes joonisel paigaldab uue versiooni klastrisse?

    - A. Jenkins ühendub klastriga ja paigaldab.
    - B. Argo CD tõmbab muudatuse Gitist.
    - C. Arendaja käivitab käsu `kubectl apply`.

    ??? success "Vastus"
        B. Jenkins ehitab image'i ja kirjutab uue versiooni teise repositooriumisse. Klastrisse viib selle Argo CD. See on pull-mudel ja Jenkins ei vaja klastri võtit.

??? question "Kontrolli ennast"
    Uus arendaja küsib, kust näeb, milline versioon praegu klastris töötab. Kuhu ta vaatab?

    - A. Paigalduse kirjeldusega repositooriumisse.
    - B. Jenkinsi logisse.
    - C. Klastri masinatesse SSH-ga.

    ??? success "Vastus"
        A. Argo CD hoiab klastri samas olekus, mis on Gitis kirjas. Repositoorium on seetõttu koht, kust tõde näeb.

### Teine lahendus: GitHub Actions ja AWS

<figure markdown="span">
  ![Nõue muutub ülesandeks Jiras. Arendaja kirjutab koodi, proovib seda oma arvutis ja saadab GitHubi. GitHub Actions käivitab töövoo: Maven kompileerib koodi ja käivitab ühiktestid, SonarQube kontrollib koodi kvaliteeti, Trivy otsib turvaauke, Maven pakib rakenduse, Docker ehitab image'i, Trivy skannib image'i ja see läheb registrisse Amazon ECR. Sealt paigaldatakse rakendus Kubernetese klastrisse. Rakendust jälgivad Prometheus ja Grafana.](assets/k07_naide_actions_aws.png){ width="700" }
  <figcaption>Joonis 7.10. Rakenduse tee nõudest töötava rakenduseni GitHub Actionsi ja AWS-iga.</figcaption>
</figure>

See joonis algab varem kui eelmine: kõigepealt on nõue ja ülesanne, alles siis kood. Töövoos on samad sammud mis eelmisel joonisel ja samas järjekorras. Rakendus on Javas ja selle ehitab Maven, nagu Labori seisu 3. kohtumisel.

| | Esimene lahendus | Teine lahendus | 7. kohtumise praktikum |
|---|---|---|---|
| Töövoo käivitaja | Jenkins | GitHub Actions | GitLab CI |
| Kontroll enne ehitust | SonarQube, Trivy, OWASP | ühiktestid, SonarQube, Trivy | `yamllint`, `ansible-lint` |
| Mis ehitatakse | image | image | midagi, paigaldatakse Ansible'i kood |
| Register | Artifact Registry | Amazon ECR | puudub |
| Kes paigaldab | Argo CD tõmbab | töövoog viib | töövoog viib |
| Kuhu | Kubernetes Google'i pilves | Kubernetes AWS-is | virtuaalmasin web01 |
| Kontroll pärast paigaldust | Prometheus, Grafana | Prometheus, Grafana | töö `check` käsuga `curl` |

*Tabel 7.14. Kolm lahendust kõrvuti.*

Kolmes lahenduses on tööriistad erinevad, aga järjekord on sama: kontroll, ehitus, paigaldus ja järelkontroll. Uues töökohas tasub kõigepealt küsida, mis tööriist millist sammu teeb.

??? question "Kontrolli ennast"
    Mõlemal joonisel skannib Trivy kaks korda. Miks ei piisa ühest korrast?

    - A. Esimene kord kontrollib koodi ja selle sõltuvusi, teine kord valmis image'it koos operatsioonisüsteemi pakettidega.
    - B. Teine kord on varuks, kui esimene ebaõnnestub.
    - C. Trivy on aeglane ja töö jagatakse kaheks.

    ??? success "Vastus"
        A. Image'is on lisaks rakendusele ka alus-image'i paketid. Nendes olev turvaauk ei ole rakenduse koodist näha.

### Kolmas lahendus: kolm serverit ilma Kubernetesteta

<figure markdown="span">
  ![Internetist tuleb liiklus ruuterisse, mis suunab pordid 22, 80 ja 443 tootmisserverisse. Seal võtab Traefik päringud vastu ja suunab need hostinime järgi: company.com läheb rakendusele, dev.company.com alamnimed testserveri keskkondadele ja gitlab.company.com teenuste serverisse. Tootmisserveris on rakendus, sertifikaadid ja GitLab Runner. Testserveris on ehitus, kaks muudatuse testkeskkonda ja teine runner. Teenuste serveris on GitLab, Portainer, Harbor ja logide kogumine.](assets/k07_naide_traefik_docker.png){ width="820" }
  <figcaption>Joonis 7.11. Väikese ettevõtte lahendus kolme serveri, Dockeri ja GitLabiga.</figcaption>
</figure>

Väikeses ettevõttes ei ole Kubernetest sageli vaja. Sellel joonisel on kolm serverit ja igas töötavad konteinerid Dockeriga. See on kõige lähemal kursuse laborile.

| Joonisel | Mida see teeb | Sellel kursusel |
|---|---|---|
| teenuste server: GitLab, Harbor | kood, töövood ja image'ite register oma serveris | kooli GitLab ja Harbor |
| GitLab Runner tootmis- ja testserveris | töö käivitub masinas, kuhu paigaldatakse | runner control'is |
| testserver, keskkonnad muudatuste jaoks | muudatus proovitakse läbi enne tootmist | staging 6. kohtumisel |
| tootmisserver | rakendus, mida kasutajad näevad | web01 |
| Traefik | suunab päringu hostinime järgi õigesse konteinerisse | Nginx, Kubernetesel Ingress |
| Let's Encrypt | HTTPS-sertifikaadid | sellel kursusel ei olnud |

*Tabel 7.15. Kolmanda joonise osad ja nende vasted kursusel.*

??? question "Kontrolli ennast"
    Miks on runner nii tootmis- kui ka testserveris, mitte ainult teenuste serveris GitLabi kõrval?

    - A. GitLab nõuab vähemalt kahte runnerit.
    - B. Töö käivitub selles masinas, kus on runner. Paigaldus tootmisse peab käivituma tootmisserveris ja test testserveris.
    - C. Nii on töövoog kiirem.

    ??? success "Vastus"
        B. Runner käivitab käsud oma masinas. Sama põhjusega oli praktikumi runner control'is: seal oli võti, millega web01-le pääseb.

### Neljas lahendus: suur ettevõte

<figure markdown="span">
  ![Kood läheb GitHubi ja Tekton käivitab töövoo viie sammuga: commit'i kontroll, ehitus, turvakontroll, avaldamine ja paigaldus. Iga sammu all on tööriist: Jira ja muudatuste logi, Nexus, SonarQube, Harbor ning Argo CD koos Dockeri ja Helmiga. Paigaldus läheb Kubernetese keskkondadesse Test, QA ja Perf, mille tulemused kogub ReportPortal. Üleval on kogu ahelat toetavad teenused: Keycloak, Grafana ja Prometheus, Vault ning OpenSearch.](assets/k07_naide_suur_ettevote.png){ width="860" }
  <figcaption>Joonis 7.12. Suure ettevõtte töövoog koos tugiteenustega.</figcaption>
</figure>

Suures ettevõttes on tööriistu palju rohkem. Joonist loe keskmisest reast: seal on viis sammu ja need on samad mis eelmistel joonistel.

1. **Validate commit**: kas muudatus on seotud ülesandega.
2. **Build**: rakendus ehitatakse.
3. **SAST/SCA**: koodist ja sõltuvustest otsitakse turvaauke.
4. **Publish**: image läheb registrisse, siin Harborisse.
5. **Deploy**: Argo CD paigaldab rakenduse keskkondadesse Test, QA ja Perf.

Ülejäänud kastid on tugiteenused, mida kõik sammud kasutavad.

- **Keycloak** kontrollib, kes on sisse logitud.
- **Vault** hoiab saladusi. Sama tööd tegid kursusel Ansible Vault ja GitLabi kaitstud muutujad.
- **Prometheus ja Grafana** jälgivad, kas teenused töötavad.
- **OpenSearch** kogub kõigi teenuste logid ühte kohta.

Tundmatu tööriista nimi ei tähenda tundmatut tööd. Uue nime juures tasub küsida, millise viiest sammust see teeb või millist tugiteenust pakub.

