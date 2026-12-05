---
tags:
  - AWS
  - OpenTofu
  - Terragrunt
  - Kubernetes
  - GitHub Actions
  - Praktikum
---

# Praktikum: Labori seis pilve

Labori seis töötab kooli Proxmoxis. Kui serveriruumis on hooldus või rike, on teenus maas. Täna viid sama rakenduse AWS-i Kubernetese klastrisse nii, et kogu taristu on koodis ja ühe masina rike teenust maha ei vii. Töö algab ühe käsitsi tehtud masinaga ja lõpeb klastriga, mille loob üks käsk ja mille kustutab samuti üks käsk.

**Edenemine:** laboritahvel <http://192.168.125.187:8093/> (VPN-iga).

## Algseis ja tulemus

Praktikum koosneb kümnest osast. Osades 1 kuni 3 näed, kus asjad AWS-is on ja kui palju vaeva on käsitsi masina tegemine. Osades 4 ja 5 viid sama masina koodi ja state'i ühte kohta. Osades 6 kuni 8 lood klastri, haldad seda ilma avatud portideta ja katsetad masina kadu. Osas 9 kontrollib GitHub Actions iga push'i ja otsib koodist turvavigu. Haru `main` jõuavad ainult kontrollitud muudatused. Osas 10 kustutad kõik. Tulemus on joonisel.

<figure markdown="span">
  ![Kasutaja läheb koormusjaoturisse: port 80 suunab production'i NodePorti 30080, port 81 staging'u NodePorti 30081. AWS-i regioonis eu-north-1 on k3s klaster: server ja töösõlmed too1, too2, too3, kõik t3.small. Production'is töötab Labori seis kahe app01 ja web01 koopiaga ning db01, mc01, rmq01; staging'us igaüks ühe koopiaga. Kõik tekib Terragrundi koodist ühe apply'ga, state on S3-s lukuga ja GitHub Actions kontrollib iga push'i](assets/k06_arhitektuur.png)
  <figcaption>Joonis 6.1. Mida täna ehitad (Talvik, 2026).</figcaption>
</figure>

**Piirangud:** AWS-i Free plani konto lubab ainult osa masinatüüpe ja kursusel kasutad regiooni `eu-north-1` (Stockholm). Labori seisu image'id on valmis registris `ghcr.io/hkhk-tk/labori-seis-*`. Need on ehitatud 3. kohtumise Dockerfile'idest ([hkhk-tk/labori-seis-images](https://github.com/hkhk-tk/labori-seis-images)).

**Kulu:** klaster koos koormusjaoturiga kasutab Free plani krediiti umbes 13 senti tunnis ehk umbes 3,2 eurot ööpäevas. Osa 4 üksik masin on odavam, umbes 2 senti tunnis. Osa 10 kustutab kõik ([hinnad tabelis 6.2](#osa-10-koristus-ja-esitamine)).

??? abstract "Õpiväljundid"

    1. Viid käsitsi loodud taristu koodi ja olemasoleva state'i Terragrunti ilma ühtegi ressurssi uuesti loomata.
    2. Lood Terragrunti ja OpenTofuga klastri, mis käivitab rakenduse kahes keskkonnas ilma sisselogimiseta.
    3. Haldad klastrit ilma avatud portide ja püsivate võtmeteta.
    4. Leiad rikkekatse järel juurpõhjuse ja parandad selle koodis.
    5. Paned GitHub Actionsi koodi iga push'i järel kontrollima ja turvavigu otsima ning lubad muudatuse haru `main` ainult läbitud kontrolliga.
    6. Kustutad kõik, mida kood lõi, ja kontrollid, et midagi ei jäänud alles.

Konsooli ja Headlampi kasutad ainult vaatamiseks, et näha, kas automaatika tegi seda, mida ootasid. Kõik muudatused käivad koodi kaudu.

??? info "Testitud versioonid"

    AWS CLI 2.32, OpenTofu 1.13, Terragrunt 1.2, `hashicorp/aws` 6.x, k3s 1.37, Headlamp 0.46, regioon eu-north-1. Proovitud 1.12.2026.

## Teekaart

Praktikum on pikk. Tabelist näed ette, kus iga osa töö käib, milliseid käske kasutad ja mis kellaks peaks osa valmis olema. Kui jääd hätta, vaata siit, kus peaksid olema.

| Osa | Kus töötad | Peamised käsud | Valmis umbes |
|---|---|---|---|
| 1 · Esimest korda AWS-is | oma arvuti brauser, AWS-i konsool | ainult vaatad | 12.20 |
| 2 · Tööriistad ja sisselogimine | control, `~/kursus` | `git switch -c k06-aws`, `aws login --remote`, `aws sts get-caller-identity` | 12.35 |
| 3 · Üks masin käsitsi | control, `~/kursus` | `aws ec2 ...`, `ssh ubuntu@<IP>` | 12.45 |
| 4 · Sama masin OpenTofuga | control, `~/kursus/k06-aws/yksik` | `tofu init`, `tofu plan`, `tofu apply`, `curl` | 12.55 |
| 5 · Kolimine Terragrunti | control, `~/kursus/k06-aws/live/yksik` | `terragrunt init --backend-bootstrap`, `terragrunt state push`, `terragrunt destroy` | 13.00 |
| Paus | | enne pausi klastrit ei käivita | 13.10 |
| 6 · Klaster koodist | control, `~/kursus/k06-aws/live/klaster` | `terragrunt plan`, `terragrunt apply`, `curl $URL/health` | 13.40 |
| 7 · Haldus ilma avatud portideta | control ja server Session Manageri kaudu, brauser | `aws ssm start-session`, `kubectl`, Headlamp `localhost:8080` | 13.55 |
| 8 · Rikkekatse | AWS-i konsool ja control, `live/klaster` | konsoolis **Terminate instance**, `curl` tsükkel, `terragrunt apply` | 14.15 |
| 9 · Kontroll iga push'iga | control `~/kursus` ja GitHubi veeb | `git push`, vahekaart **Actions**, **Settings → Rules** | 14.45 |
| 10 · Koristus ja esitamine | control, `~/kursus` | `terragrunt run --all destroy`, `aws-leftovers.sh`, `git tag k06` | 15.00 |

Neli kohta, mis on täna teisiti kui varasematel kordadel:

- käsud käivad **control'is**, aga brauserit on vaja kolm korda, konsooli jaoks osas 1 ja 8, sisselogimiseks osas 2 ja Headlampi jaoks osas 7;
- `aws login` sessioon aegub mõne tunni pärast. Kui käsk ütleb `ExpiredToken`, käivita uuesti `aws login --remote`;
- `tofu` käsud käivad osas 4, alates osast 5 kasutad `terragrunt` käske. Need käivad alati kaustas `live/...`, mitte kaustas `moodulid`;
- klaster kulutab krediiti osast 6 kuni osa 10 lõpuni. Kui pead pooleli jätma, tee enne ära osa 10 koristus.

!!! warning "Enne alustamist peab olema olemas"

    - **AWS-i konto Free planiga.** Tegid selle enne tundi [AWS-i konto juhendi](aws-konto.md) järgi. Kui kontot pole, tee seda kohe, kinnitamine võib võtta aega.
    - **VPN** on ühendatud ja laboritahvel avaneb.
    - **Control** on VS Code'is avatud ja `ssh` töötab nagu eelmistel kordadel.
    - **OpenTofu** on 4. kohtumisest paigaldatud ja `tofu version` vastab.
    - **Kaustas `~/kursus`** pole salvestamata muudatusi ja `git status` ütleb `nothing to commit`.

??? tip "Kui jääd ajast maha"

    Osad ei ole ühepikkused ja keegi ei pea kõike tunnis valmis saama. Kolm reeglit:

    1. Kui kell on 13.00 ja osa 5 pole valmis, tee osa 5 lõpuni ja alusta klastriga pärast pausi.
    2. Kui kell on 14.30 ja klaster (osa 6) ei tööta, küsi kohe abi. Ära jäta klastrit üksi tööle.
    3. Osa 10 koristus tehakse **igal juhul samal päeval**, ka siis, kui osad 7–9 jäid tegemata. Klaster kulutab krediiti seni, kuni see on olemas. Osad 7–9 saad hiljem teha nii, et lood klastri uuesti.

??? tip "Kui oled eksinud"

    Kolm käsku ütlevad, kus oled:

    ```bash
    pwd                              # mis kaustas
    git branch --show-current        # mis harus, peab olema k06-aws
    aws sts get-caller-identity      # kas AWS-i sessioon kehtib
    ```

## Osa 1 · Esimest korda AWS-is

Esimene osa on ainult vaatamiseks, midagi ei automatiseeri. Eesmärk on teada, kus asjad AWS-i konsoolis on, et hiljem näha, mida kood tegi.

Osa lõpus oled konsoolis sisse loginud, tunned konsooli ülesehitust, regioon on `eu-north-1` ja tead, kus näed masinaid, tulemüüre ja krediiti. Töö käib sinu arvuti brauseris.
{ .osa-algus }

Konto tegid enne tundi [AWS-i konto juhendi](aws-konto.md) järgi. Kaks sõna, mida täna kogu aeg kasutad:

- **Konsool** on veebileht, kus inimene vaatab ja klõpsab.
- **Regioon** on linn, kus su masinad asuvad. Igal regioonil on oma masinad. Stockholmis loodud masinat Frankfurdi regioonis ei näe.

### 1.1 Logi konsooli sisse

Konsool on AWS-i veebiliides. Kõike, mida konsoolis teha saab, saab teha ka käsurealt või koodist, sest iga nupuvajutus on tegelikult päring AWS-i API-le.

Ava <https://console.aws.amazon.com> ja logi sisse samal viisil nagu konto loomisel ehk e-posti aadressiga, Google'i või GitHubiga. Nuppu **IAM user** ära kasuta, see on vanade kontode jaoks, kus on eraldi kasutajad.

<figure markdown="span">
  ![AWS-i sisselogimise leht: väli Email, nupp Continue ja all nupud Google, GitHub, Apple, Amazon ja IAM user](assets/k06_aws_sisselogimine.png)
  <figcaption>Joonis 6.2. Logi sisse samal viisil nagu konto loomisel.</figcaption>
</figure>

### 1.2 Konsooli ülesehitus

Konsoolil on igal lehel sama ülemine riba. Vasakul on teenuste menüü (üheksast täpist koosnev nupp), keskel otsing ja paremal konto menüü. Otsingu avab ka klahvikombinatsioon **Alt+S**. Kirjuta teenuse nimi, näiteks `EC2`, ja vajuta Enter.

AWS-is on üle kahesaja teenuse. Tänases praktikumis kasutad neist nelja. Need on **EC2** (virtuaalmasinad), **S3** (failide hoidla, kuhu läheb state), **IAM** (kasutajad ja rollid) ja **Systems Manager** (masinate haldus ilma SSH-ta). Ülejäänuid ei pea täna avama.

<figure markdown="span">
  ![Neli AWS-i teenust: EC2 virtuaalmasinad nagu Proxmoxi VM, S3 failide hoidla kuhu läheb state, IAM kasutajad ja rollid, Systems Manager masinate haldus ilma SSH-ta. EC2 lehe all on ka security group ja koormusjaotur](assets/k06_j_aws_teenused.png)
  <figcaption>Joonis 6.3. Neli AWS-i teenust, mida täna kasutad (Talvik, 2026).</figcaption>
</figure>

### 1.3 Regioon

Kursus kasutab regiooni **Europe (Stockholm) eu-north-1**, sest see on Eestile lähim. Uues konsoolis regiooni valikut ei ole, sest Free plani konto kasutab ühte regiooni ja see on kirjas brauseri aadressiribal, näiteks `?region=eu-north-1`. Kui aadressis on muu regioon, kirjuta [Küsimustesse](https://github.com/hkhk-tk/is126-arutelu/discussions).

Enamik teenuseid on regiooni piires. Stockholmis loodud masin, ketas ja tulemüür on näha ainult Stockholmi regioonis. Mõni teenus on kogu konto peale ühine, näiteks IAM ja arveldus. Nende lehel on regiooni asemel kirjas **Global**.

??? question "Kontrolli ennast"

    Lõid masina, aga EC2 loendis seda ei ole. Mis on kõige tõenäolisem põhjus?

    ??? success "Vastus"

        Masin loodi teises regioonis, kui konsool näitab. Vaata aadressiribalt `region=` ja käsureal `aws configure get region`.

### 1.4 EC2 leht

Ava otsingust **EC2**. Avaneb EC2 ülevaade (**Dashboard**), kus on loetletud selle regiooni ressursid ehk töötavad masinad, kettad, tulemüürid ja võtmed. Vasakult menüüst vali **Instances**.

<figure markdown="span">
  ![EC2 ülevaade: vasakul menüü Instances, Images, Elastic Block Store ja Network and Security. Keskel Resources loetleb masinad, võtmed, tulemüürid ja kettad, all nupp Launch instance ning regiooni käideldavustsoonid. Paremal Account attributes näitab vaikimisi võrku Default VPC](assets/k06_aws_ec2_dashboard.png)
  <figcaption>Joonis 6.4. EC2 ülevaade. Pildil on regioon Mumbai, sinul on Stockholm.</figcaption>
</figure>

Masinate loendis on iga masina kohta rida. Tähtsamad veerud on **Name** (silt `Name`), **Instance ID** (`i-` algusega tunnus, mida käsud kasutavad), **Instance state** (`running`, `stopped`, `terminated`), **Instance type** (masina suurus) ja **Public IPv4 address**.

Vali vasakult menüüst ka **Security Groups**. Loendis on juba üks tulemüür nimega `default`. Selle lõi AWS konto loomisel koos vaikimisi võrguga (**default VPC**), et esimese masina saaks luua ilma võrku seadistamata. Tänases praktikumis kasutad seda vaikimisi võrku.

??? info "Lisalugemine: EC2 samm-sammult"

    [AWS EC2 The Complete Guide](https://kerno.io/blog/aws-ec2-complete-guide/) näitab animatsioonidega, kuidas konsoolis masin luua ja kustutada, ning selgitab masinatüüpe ja hinnamudeleid. Juhend on 2023. aastast. Free tier'i masinatüüp `t2.micro` ei kehti enam, Free planil kasuta `t3.micro` või `t3.small`.

??? success "Oodatav tulemus"

    Aadressiribal on `region=eu-north-1`, masinate loend on tühi ja Security Groups all on ainult `default`. Siia ilmuvad hiljem klastri masinad ja tulemüürid.

### 1.5 Krediit ja kulu

Free plani kontol on krediit, millest AWS arvestab kulu maha. Ava konto menüüst paremal üleval **Billing and Cost Management**. Lehel on näha, kui palju krediiti on alles ja mitu päeva Free plan veel kehtib.

Kulu ei ilmu sinna kohe, sest AWS uuendab andmeid mõne tunni järel. Seepärast ei saa töö ajal arvelduse lehe järgi otsustada, kas midagi jäi alles. Selleks on osas 10 koristusskript, mis küsib ressursid otse AWS-ist.

??? question "Kontrolli ennast"

    Unustasid masina tööle ja vaatad kümne minuti pärast arvelduse lehte. Seal kulu ei ole. Kas masin on tasuta?

    ??? success "Vastus"

        Ei ole. Arveldus uueneb viitega. Masin maksab iga tunni eest, mil see töötab, ja kulu ilmub hiljem.

## Osa 2 · Tööriistad ja sisselogimine control'is

Enne koodi on control'i vaja kolme tööriista ja AWS-i sessiooni. Edaspidi kasutavad OpenTofu ja Terragrunt sama ajutist sessiooni ja koodis ei ole ühtegi võtit.

Töö käib control'is kaustas `~/kursus`. Osa on tehtud, kui `aws sts get-caller-identity` näitab sinu kontot ja faili `~/.aws/credentials` ei ole.
{ .osa-algus }

### 2.1 Haru ja kaust

Iga kohtumise töö käib oma harus, nagu varemgi. Nii jääb haru `main` puhtaks ja töö esitatakse lõpus tag'iga `k06`.

Kaust `k06-aws` tuleb starterist. Selles on mõned failid juba valmis, näiteks klastri masinate käivitusskriptid, mida kasutad osas 6. Need on ette antud, sest tänane teema on OpenTofu ja töövoog, mitte k3s'i paigaldusskripti kirjutamine. Käsud toovad starteri muudatused sinu repositooriumisse, teevad uue haru ja näitavad, mis kaustas on.

```bash
cd ~/kursus && git switch main && git pull
git switch -c k06-aws
ls k06-aws k06-aws/moodulid/klaster
```

??? success "Oodatav tulemus"

    `k06-aws` kaustas on `README.md`, `logid` ja `moodulid`. Kaustas `moodulid/klaster` on `headlamp.yaml`, `labseis.yaml.tftpl`, `server.sh` ja `too.sh`.

??? warning "Kui kausta `k06-aws` pole"

    Starteri failid pole sinu repositooriumisse jõudnud. Kirjuta koolitajale.

### 2.2 Paigalda tööriistad

Control'i on vaja kolme tööriista:

- **AWS CLI** on AWS-i käsurida. Sisselogimise käsk `aws login` on alles versioonis 2.32, Ubuntu paketis on vanem versioon. Seepärast paigaldad CLI otse AWS-ist ([AWS CLI paigaldusjuhend](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)).
- **Session Manageri plugin** lubab käsul `aws ssm` avada masinasse käsurea või tunneli ilma SSH-ta. Seda vajad osas 7 ([plugina paigaldusjuhend](https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-debian-and-ubuntu.html)).
- **Terragrunt** on tööriist OpenTofu ümber. See hoiab state'i asukoha ühes failis ja käivitab mitu kausta õiges järjekorras. Seda vajad alates osast 5. Paigaldamiseks laadid GitHubist alla ühe faili ja paned selle kausta `/usr/local/bin` ([Terragrundi paigaldusjuhend](https://terragrunt.gruntwork.io/docs/getting-started/install/)).

```bash
cd /tmp
curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip -q -o awscliv2.zip && sudo ./aws/install --update
curl -fsSL -o smp.deb "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb"
sudo dpkg -i smp.deb
TG=$(curl -s https://api.github.com/repos/gruntwork-io/terragrunt/releases/latest | grep -o '"tag_name": *"[^"]*"' | cut -d'"' -f4)
sudo curl -fsSL -o /usr/local/bin/terragrunt "https://github.com/gruntwork-io/terragrunt/releases/download/$TG/terragrunt_linux_amd64"
sudo chmod +x /usr/local/bin/terragrunt
cd ~/kursus
aws --version; session-manager-plugin --version; tofu version | head -1; terragrunt --version
```

??? success "Oodatav tulemus"

    `aws-cli/2.32` või uuem, plugina versioon, `OpenTofu v1.13` või uuem ja `terragrunt version v1.2` või uuem.

??? warning "Kui `tofu: command not found`"

    OpenTofu paigaldasid 4. kohtumisel. Paigalda see uuesti [4. kohtumise sammu 1.2](../k04/lab.md#12-paigalda-opentofu) järgi.

### 2.3 Logi sisse

AWS CLI, OpenTofu ja Terragrunt teevad pilves midagi sinu nimel, seega peavad nad teadma, kes sa oled ja mida sa tohid. Varem tehti selleks püsiv võti ehk kaks pikka rida failis `~/.aws/credentials`, mis kehtisid aastaid. Kui selline fail satub Giti või lekib muul moel, saab võõras sinu kontol masinaid luua.

`aws login` töötab teisiti. Sa logid sisse brauseris, samamoodi nagu konsooli, ja CLI saab **ajutise sessiooni**, mis aegub mõne tunni pärast ise. Kettale ei jää ühtegi võtit.

Control'is pole brauserit, seepärast on käsul võti `--remote`. See trükib aadressi, mille avad oma arvuti brauseris. Brauser annab koodi, mille kleebid tagasi control'i terminali. Esimesel korral küsib CLI regiooni, kirjuta `eu-north-1`.

```bash
aws login --remote
```

Brauseris logid sisse nagu konsooli. Siis vali projekti juures **Sign in** ja **Continue to sign in**. Viimane leht näitab nuppu **Copy verification code**.

<figure markdown="span">
  ![AWS-i leht Continue with an active session ja nupp Copy verification code](assets/k06_aws_kinnituskood.png)
  <figcaption>Joonis 6.5. Kopeeri kood ja kleebi see control'i terminali. Koodi ei saadeta kellelegi teisele.</figcaption>
</figure>

Kas sisselogimine õnnestus? Esimene käsk küsib AWS-ilt, kes sa oled. Teine näitab, millise regiooniga CLI töötab. Kolmas näitab, mis failid on kaustas `~/.aws`. Seal ei tohi olla faili `credentials`, sest see tähendaks püsivat võtit.

```bash
aws sts get-caller-identity
aws configure get region
ls ~/.aws/
```

??? success "Oodatav tulemus"

    `Arn` lõpeb `assumed-role/AccountFullAccessRole/…` ja regioon on `eu-north-1`. Kaustas `~/.aws/` on `config` ja `login`, aga faili `credentials` ei ole, seega püsivat võtit kettal pole.

??? warning "Kui hiljem tuleb `ExpiredToken` või `Your session has expired`"

    Sessioon aegub mõne tunni pärast. Käivita uuesti `aws login --remote`.

??? warning "Kui `Invalid choice: 'login'`"

    Käivitub vana CLI. `which -a aws` näitab, kus need on. Uus on `/usr/local/bin/aws`.

## Osa 3 · Üks masin käsitsi

Ka siin ei automatiseeri veel midagi. Ühe masina tegemine AWS CLI käskudega näitab, kui palju samme see võtab ja mida pead ise meeles pidama.

**EC2** on AWS-i virtuaalmasinate teenus ja üks masin on **instance**. Masina loomiseks on vaja nelja asja ehk tulemüüri reegleid (**security group**), SSH-võtit, operatsioonisüsteemi malli (**AMI**) ja masina suurust (**instance type**).

Töö käib control'is. Osa on tehtud, kui `ssh ubuntu@<avalik IP> hostname` vastab ja masin on lõpuks kustutatud.
{ .osa-algus }

### 3.1 Security group

Esimene samm on tulemüür, sest masin luuakse selle sisse. AWS-is nimetatakse masina tulemüüri **security group**'iks. Vaikimisi on kogu sissetulev liiklus keelatud ja sina lubad ainult selle, mida vaja on. Täna on see port 22 ehk SSH. Lubad selle ainult oma avalikult IP-aadressilt, sest kui port on avatud kogu internetile, algavad võõrad sisselogimiskatsed juba mõne minuti pärast. Kõik kooli masinad on internetis ühe aadressi taga ja `checkip` näitab seda aadressi.

```bash
MYIP=$(curl -s https://checkip.amazonaws.com)/32
echo $MYIP
aws ec2 create-security-group --group-name k06-kasitsi --description "K6 kasitsi"
aws ec2 authorize-security-group-ingress --group-name k06-kasitsi --protocol tcp --port 22 --cidr "$MYIP"
```

??? success "Oodatav tulemus"

    `create-security-group` väljastab `GroupId`, näiteks `sg-0abc...`. Teine käsk väljastab reegli, kus `FromPort` on 22 ja `CidrIpv4` on sinu aadress.

### 3.2 Võti ja masin

Masina loomiseks on vaja kahte asja. Need on võti, millega hiljem sisse logid, ja tõmmis ehk **AMI**, millest masin käivitub.

AWS-ile annad ainult avaliku võtme, privaatvõti jääb control'i. AWS paneb avaliku võtme masinasse ja SSH-ga sisse logides tõendad privaatvõtmega, et see oled sina. Sama tegid 1. kohtumisel oma masinatega.

AMI on valmis operatsioonisüsteemi tõmmis, nagu Proxmoxi mall 4. kohtumisel. AMI-i numbrid on igas regioonis erinevad ja muutuvad iga uuendusega, seepärast ei kirjuta sa numbrit käsitsi. Ubuntu avaldab uusima AMI-i numbri AWS-i parameetrite teenuses ja käsk küsib selle sealt. Viimane käsk loob masina ja väljastab selle ID.

```bash
aws ec2 import-key-pair --key-name control --public-key-material fileb://~/.ssh/id_ed25519.pub
AMI=$(aws ssm get-parameter \
  --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
  --query Parameter.Value --output text)
echo $AMI
aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro \
  --key-name control --security-groups k06-kasitsi \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=k06-kasitsi},{Key=Project,Value=labseis}]' \
  --query 'Instances[0].InstanceId' --output text
```

??? success "Oodatav tulemus"

    AMI on kujul `ami-0...` ja viimane käsk väljastab masina ID, näiteks `i-0abc...`. Kirjuta see üles.

### 3.3 Kontrolli ja kustuta

Käsitsi tehtud masin peab töötama ja sinna peab saama sisse. Masin käivitub umbes minutiga. Esimene käsk näitab masina olekut ja avalikku IP-aadressi, võti `--query` valib pikast väljundist ainult need väljad. Teine käsk logib SSH-ga sisse ja küsib masina nime.

Seejärel kustutad masina, sest osas 4 tuleb sama masin koodist.

```bash
aws ec2 describe-instances --filters Name=tag:Name,Values=k06-kasitsi \
  --query 'Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress]' --output table
ssh -o StrictHostKeyChecking=accept-new ubuntu@<avalik IP> hostname
```

??? success "Oodatav tulemus"

    Tabelis on olek `running` ja avalik IP. `ssh` vastab hostinimega kujul `ip-172-31-...`. EC2 Ubuntu kasutaja on `ubuntu`, mitte `kasutaja`.

Proovi esmalt kustutada security group, kuigi masin veel töötab. Enne käsku mõtle läbi, kas AWS lubab kustutada tulemüüri, mida töötav masin kasutab.

```bash
aws ec2 delete-security-group --group-name k06-kasitsi
```

??? question "Leia põhjus"

    Mida ütleb veateade ja mida see tähendab?

    ??? success "Vastus"

        `An error occurred (DependencyViolation) ... resource sg-... has a dependent object`. Security groupi kasutab masin ja AWS ei kustuta ressurssi, millest midagi sõltub. Käsitsi pead ise teadma, mis millest sõltub, ja kustutama vastupidises järjekorras ehk kõigepealt masin, siis security group.

Kustuta õiges järjekorras. Käsk `wait` ootab, kuni masin on täielikult kustunud:

```bash
aws ec2 terminate-instances --instance-ids <masina ID>
aws ec2 wait instance-terminated --instance-ids <masina ID>
aws ec2 delete-security-group --group-name k06-kasitsi
```

??? question "Kontrolli ennast"

    Mitu käsku kulus ühe masina loomiseks ja kustutamiseks? Mis juhtub, kui unustad masina ID või kustutamise?

    ??? success "Vastus"

        Umbes kümme käsku ja ID-d tuli käsitsi meeles pidada. Unustatud masin töötab edasi ja kulutab krediiti. Järgmises osas kirjutad sama koodina. OpenTofu mäletab state'is, mida ta lõi, ja `tofu destroy` kustutab kõik.

## Osa 4 · Sama masin OpenTofuga

Nüüd tuleb sama masin koodist. Masin saab ka kohe veebilehe, ilma et keegi sinna sisse logiks.

<figure markdown="span">
  ![Võrdlus. Osa 3, käsitsi: käskudega luuakse security group, võtmepaar ja masin; järgmine kord kõik uuesti ja keegi ei näe, mida tehti. Osa 4, koodiga: main.tf, tofu plan näitab ette 6 to add, tofu apply loob grupi, võtme ja masina, user_data paigaldab nginxi ja lehe](assets/k06_aws_tofu.png)
  <figcaption>Joonis 6.6. Sama masin käsitsi ja koodiga (Talvik, 2026).</figcaption>
</figure>

OpenTofu kood on sama ülesehitusega nagu 4. kohtumisel. Vahetub ainult provider: `bpg/proxmox` asemel `hashicorp/aws`. Provider loeb sisselogimise `aws login` sessioonist, nii et koodis ei ole ühtegi võtit.

Töö käib control'is kaustas `~/kursus/k06-aws/yksik`. Osa on tehtud, kui teine `tofu plan` ütleb `No changes` ja `curl` näitab masina lehelt rida `Tere pilvest!`.
{ .osa-algus }

### 4.1 Provider ja muutuja

Fail `main.tf` algab kahest asjast. Need ütlevad, millise pilvega OpenTofu räägib ja mis on sinu masina juures teistsugune kui teistel.

OpenTofu ise pilvest midagi ei tea, pilvega räägib **provider**. Plokis `provider "aws"` on regioon, kuhu masin luuakse, ja sildid. `default_tags` paneb sildi `Project = "labseis"` igale ressursile, mille kood loob. Selle sildi järgi leiab koristusskript osas 10 kõik üles, et midagi ei jääks raha kulutama.

Teiseks on vaja kaht väärtust, mis on igal õppijal erinevad. Need on **muutujad**:

- `my_ip` on sinu control'i avalik IP-aadress. See läheb masina tulemüüri, nii et SSH-ga pääsed masinasse ainult sina, mitte kogu internet.
- `ssh_public_key` ütleb, kus on control'i avalik võti. AWS paneb selle masinasse ja hiljem logid sisse oma privaatvõtmega.

??? example "Ülesanne: fail `k06-aws/yksik/main.tf`, provider ja muutuja"

    ```hcl
    terraform {
      required_providers {
        aws = {
          source  = "hashicorp/aws"
          version = "~> 6.0"
        }
      }
    }

    provider "aws" {
      region = "eu-north-1"
      default_tags {
        tags = {
          Project = "labseis"
        }
      }
    }

    variable "my_ip" {
      description = "Sinu avalik IP-aadress kujul 1.2.3.4/32"
      type        = string
    }

    variable "ssh_public_key" {
      description = "Control'i avaliku SSH-võtme fail"
      type        = string
      default     = "~/.ssh/id_ed25519.pub"
    }
    ```

Sinu IP-aadressi väärtus läheb faili `terraform.tfvars`. See fail on `.gitignore`-is, sest IP-aadress ei pea Giti minema. `tofu init` laadib alla AWS-i provideri ja `tofu validate` kontrollib, et kood on õigesti kirjutatud.

```bash
mkdir -p ~/kursus/k06-aws/yksik && cd ~/kursus/k06-aws/yksik
echo "my_ip = \"$(curl -s https://checkip.amazonaws.com)/32\"" > terraform.tfvars
tofu init
tofu validate
```

??? success "Oodatav tulemus"

    `init` laadib provider'i `hashicorp/aws` ja `validate` ütleb `Success!`.

Enne järgmist sammu kontrolli, et oled õiges kaustas ja mõlemad failid on olemas:

```bash
pwd
ls
```

??? success "Oodatav tulemus"

    ```text
    /home/kasutaja/kursus/k06-aws/yksik
    main.tf  terraform.tfvars
    ```

??? warning "Kui `tofu` ütleb `No configuration files`"

    Oled vales kaustas või on faili nimi vale, näiteks `main.tf.txt` või `Main.tf`. Kausta `k06-aws/moodulid` see kood ei lähe, sinna kolid selle alles osas 5.

### 4.2 Security group, võti ja masin

Nüüd kirjutad koodiks sama, mida osas 3 tegid käsitsi, ehk tulemüüri, võtme ja masina. Iga käsitsi tehtud samm on koodis üks plokk.

Security group'i iga reegel on eraldi plokk:

- SSH ainult sinu aadressilt, et saaksid masinasse sisse logida;
- HTTP ainult sinu aadressilt, et näeksid masina lehte;
- väljuv liiklus, et masin saaks internetist nginxi alla laadida. Konsool lisab selle reegli ise, OpenTofu mitte. Kui see koodist puudub, jääb nginx paigaldamata.

Iga ploki võimalikud argumendid on [provider'i dokumentatsioonis](https://search.opentofu.org/provider/hashicorp/aws/latest/docs/resources/instance). Sama töö samm-sammult on HashiCorpi õpetuses [Create infrastructure](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-create), seal on käsk `terraform` meie `tofu` asemel.

??? example "Ülesanne: security group ja reeglid `main.tf`-i lõppu"

    ```hcl
    resource "aws_security_group" "web" {
      name        = "k06-web"
      description = "K6 veebiserver"
    }

    resource "aws_vpc_security_group_ingress_rule" "ssh" {
      security_group_id = aws_security_group.web.id
      cidr_ipv4         = var.my_ip
      ip_protocol       = "tcp"
      from_port         = 22
      to_port           = 22
    }

    resource "aws_vpc_security_group_ingress_rule" "http" {
      security_group_id = aws_security_group.web.id
      cidr_ipv4         = var.my_ip
      ip_protocol       = "tcp"
      from_port         = 80
      to_port           = 80
    }

    resource "aws_vpc_security_group_egress_rule" "valja" {
      security_group_id = aws_security_group.web.id
      cidr_ipv4         = "0.0.0.0/0"
      ip_protocol       = "-1"
    }
    ```

Masinale on vaja kolme asja:

- Ubuntu tõmmist ehk **AMI**-t. Selle numbri küsib kood samast kohast nagu käsk osas 3.2;
- sinu avalikku võtit, et saaksid SSH-ga sisse logida;
- käivitusskripti **`user_data`**. Masin käivitab selle esimesel käivitusel. Skript paigaldab nginxi ja kirjutab lehe „Tere pilvest!“. Nii on masin kohe veebiserver ja Ansible'it pole vaja.

`user_data_replace_on_change` tähendab, et kui skripti muudad, tehakse uus masin, sest töötav masin skripti uuesti ei käivita.

??? example "Ülesanne: AMI, võti ja masin `main.tf`-i lõppu"

    ```hcl
    data "aws_ssm_parameter" "ubuntu" {
      name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
    }

    resource "aws_key_pair" "control" {
      key_name   = "k06-control"
      public_key = file(pathexpand(var.ssh_public_key))
    }

    resource "aws_instance" "web" {
      ami                         = data.aws_ssm_parameter.ubuntu.value
      instance_type               = "t3.mirco"
      key_name                    = aws_key_pair.control.key_name
      vpc_security_group_ids      = [aws_security_group.web.id]
      user_data_replace_on_change = true
      user_data                   = <<-EOT
        #!/bin/bash
        apt-get update
        apt-get install -y nginx
        echo "<h1>Tere pilvest!</h1><p>See server maksab umbes 2 senti tunnis. Ära unusta tofu destroy.</p>" > /var/www/html/index.html
      EOT

      tags = {
        Name = "k06-web"
      }
    }

    output "ip" {
      value = aws_instance.web.public_ip
    }
    ```

Koodis on meelega üks viga. Enne käsku mõtle läbi, mitu ressurssi plaan lisab.

```bash
tofu fmt
tofu plan
tofu apply
```

Plaan ütleb `Plan: 6 to add, 0 to change, 0 to destroy.` Need on security group, kolm reeglit, võti ja masin. AMI-i päring ei ole ressurss, see ainult loeb andmeid. `apply` aga ebaõnnestub. Loe veateadet ja leia põhjus.

??? question "Leia põhjus"

    Mida ütleb veateade? Mitu ressurssi jõuti luua?

    ??? success "Vastus"

        `InvalidParameterValue: Invalid value 't3.mirco' for InstanceType`. Masina tüübi nimes on kirjaviga, õige on `t3.micro`. `plan` ei leidnud viga, sest provider ei tea kõiki AWS-i masinatüüpe ette. Viga tuli AWS-ist alles loomise ajal. Security group, reeglid ja võti jõuti luua ja need on state'is.

Paranda viga failis `main.tf` ja käivita uuesti. Enne käsku mõtle läbi, mitu ressurssi plaan nüüd lisab.

```bash
tofu apply
```

??? success "Oodatav tulemus"

    `Plan: 1 to add, 0 to change, 0 to destroy.` Lisatakse ainult masin, sest teised ressursid on juba olemas. Pärast `apply`-d näitab output `ip` masina avalikku IP-aadressi.

??? warning "Kui tuleb `InvalidKeyPair.Duplicate`"

    Sama nimega võti on juba olemas. Kustuta see käsuga `aws ec2 delete-key-pair --key-name k06-control`.

??? question "Kontrolli ennast"

    Ava kõrvale oma 4. kohtumise `k04-tofu/01-alused/main.tf`. Mis on mõlemas failis sama ja mis vahetus?

    ??? success "Vastus"

        Sama on plokkide ülesehitus (`terraform`, `provider`, `data`, `resource`, `output`) ja töökäik `init`, `plan`, `apply`, `destroy`. Vahetusid provider (`bpg/proxmox` → `hashicorp/aws`), ressursside tüübid ja nende argumendid, malli otsimise andmeallikas ning sisselogimise viis.

### 4.3 Teine plaan, SSH ja leht

Kas kõik töötab? Kontrolle on kolm ja igaüks tõendab eri asja:

- **teine `tofu plan`** peab ütlema `No changes`. See tähendab, et kood ja pilv on kooskõlas ehk kood kirjeldab täpselt seda, mis pilves on. Sama mõte oli Ansible'is, kus teine käivitus andis `changed=0`;
- **`ssh`** näitab, et võti jõudis masinasse ja tulemüür laseb sinu aadressilt sisse;
- **`curl`** näitab, et `user_data` tegi oma töö ehk nginx on paigaldatud ja leht on olemas.

```bash
tofu plan
ssh -o StrictHostKeyChecking=accept-new ubuntu@$(tofu output -raw ip) hostname
curl http://$(tofu output -raw ip)
```

??? success "Oodatav tulemus"

    `No changes. Your infrastructure matches the configuration.`, `ssh` vastab hostinimega `ip-172-31-...` ja `curl` näitab `<h1>Tere pilvest!</h1>` ning hoiatust kulu kohta.

??? warning "Kui `curl` ütleb `Connection refused`"

    Masin töötab, aga `user_data` paigaldab nginxi veel. Oota minut ja proovi uuesti. Skripti logi näed masinas käsuga `ssh ubuntu@$(tofu output -raw ip) sudo tail /var/log/cloud-init-output.log`.

??? warning "Kui `ssh` aegub"

    Masin alles käivitub, oota minut. Kui ikka aegub, on sinu IP muutunud. Tee `terraform.tfvars` uuesti ja `tofu apply`.

Salvesta töö Giti. Failid `terraform.tfvars` ja `terraform.tfstate` ning kaust `.terraform/` Giti ei lähe, sest need on repositooriumi `.gitignore`-is.

```bash
cd ~/kursus
git add k06-aws/yksik
git status
git commit -m "k06: EC2 OpenTofuga, leht user_data'ga"
```

??? success "Oodatav tulemus"

    `git status` näitab `k06-aws/yksik/main.tf` ja `k06-aws/yksik/.terraform.lock.hcl`. Faile `terraform.tfvars`, `terraform.tfstate` ja kausta `.terraform/` seal ei ole.

## Osa 5 · Kolimine Terragrunti

State kolib nüüd control'ist ühte ühisesse kohta. Seni on state control'i kettal. Kui control kaob, ei tea OpenTofu enam, mida ta lõi, ja kaks inimest võivad korraga `apply` teha. Ettevõttes on state ühes kohas, krüpteeritud ja lukuga. Projekt algab tihti ühest kaustast ja kolitakse hiljem ümber. Täna teed sama.

Selleks kasutad Terragrunti, mille paigaldasid osas 2.2. See loob state'i bucketi ja kirjutab igasse kausta sama `backend` ploki ([Terragrunti dokumentatsioon](https://terragrunt.gruntwork.io/docs/)). Koodi kirjutad edasi OpenTofu keeles.

Töö käib control'is kaustas `~/kursus/k06-aws`. Osa on tehtud, kui osa 4 masin on Terragrunti all, state on S3-s ja ühtegi ressurssi ei loodud uuesti. `terragrunt plan` ütleb siis `No changes` ja teine samaaegne `plan` saab lukuvea.
{ .osa-algus }

### 5.1 Kaustad

Osa 4 kood läheb kausta `moodulid`. See on mall, mis ei tea, kus seda kasutatakse. Kaust `live` ütleb, millise mooduliga ja milliste väärtustega töötad. Fail `root.hcl` on kõigile ühine. Nii saab sama malli hiljem kasutada mitmes keskkonnas.

<figure markdown="span">
  ![root.hcl on ühine fail, kus on state'i asukoht ja lukk. Iga keskkonna kaustas live on terragrunt.hcl, mis ütleb, millist moodulit kasutada ja millised on väärtused. Moodul kaustas moodulid on OpenTofu kood. State läheb S3 bucketisse, iga keskkond oma failina, kõrval lukufail](assets/k06_j_terragrunt.png)
  <figcaption>Joonis 6.7. Terragrunti ühine fail, keskkonnad, moodulid ja state S3-s (Talvik, 2026).</figcaption>
</figure>

```text
k06-aws/
├── root.hcl              ühine: state S3-s, lukk
├── moodulid/yksik/       osa 4 kood
└── live/yksik/           kasutab moodulit, annab väärtused
```

Käsud teevad kaks uut kausta ja tõstavad osa 4 koodi kausta `moodulid/yksik`. `git mv` tõstab faili nii, et Git teab, et see on sama fail uues kohas. State jääb esialgu vanasse kausta, see kolib alles sammus 5.5.

```bash
cd ~/kursus/k06-aws
mkdir -p moodulid/yksik live/yksik
git mv yksik/main.tf moodulid/yksik/main.tf
git mv yksik/.terraform.lock.hcl moodulid/yksik/
ls yksik
```

??? success "Oodatav tulemus"

    Kaustas `yksik` on alles `terraform.tfstate`, `terraform.tfvars` ja `.terraform`. State on veel siin ja masin töötab.

### 5.2 Ühine fail

Fail `root.hcl` ütleb kõigile kaustadele korraga, kus state asub. Plokk `remote_state` kirjeldab selle koha. Bucketi nimes on konto number, sest bucketi nimi peab olema unikaalne kogu maailmas. `use_lockfile` paneb state'i kõrvale lukufaili, kuni keegi seda kasutab.

??? example "Ülesanne: fail `k06-aws/root.hcl`"

    ```hcl title="k06-aws/root.hcl"
    remote_state {
      backend = "s3"
      generate = {
        path      = "backend.tf"
        if_exists = "overwrite_terragrunt"
      }
      config = {
        bucket       = "k06-state-${get_aws_account_id()}"
        key          = "${path_relative_to_include()}/terraform.tfstate"
        region       = "eu-north-1"
        encrypt      = true
        use_lockfile = true
      }
    }
    ```

### 5.3 Keskkonna fail

Iga keskkond on kaustas `live` oma kaustaga ja igas on fail `terragrunt.hcl`. Fail on lühike, sest kõik ühine on juba `root.hcl`-is. Sellel on kolm osa:

- `include` võtab sisse `root.hcl`-i, nii et see kaust teab, kus state asub;
- `source` ütleb, millist moodulit see keskkond kasutab;
- `inputs` annab moodulile väärtused. See asendab osa 4 faili `terraform.tfvars`.

Väärtuseks `my_ip` on vaja sinu avalikku IP-aadressi, esimene käsk näitab seda.

```bash
curl -s https://checkip.amazonaws.com
```

??? example "Ülesanne: fail `k06-aws/live/yksik/terragrunt.hcl`"

    Kirjuta `my_ip` väärtuseks eelmise käsu vastus koos lõpuga `/32`.

    ```hcl title="k06-aws/live/yksik/terragrunt.hcl"
    include "root" {
      path = find_in_parent_folders("root.hcl")
    }

    terraform {
      source = "../../moodulid/yksik"
    }

    inputs = {
      my_ip = "1.2.3.4/32"
    }
    ```

Kontrolli üle, et aadress on täpselt sama mis osas 4. Käsk näitab mõlemat rida kõrvuti ja need peavad olema ühesugused. Üks vale number tähendab, et plaan sammus 5.5 tahab tulemüüri reegleid muuta.

```bash
grep -h my_ip ~/kursus/k06-aws/yksik/terraform.tfvars ~/kursus/k06-aws/live/yksik/terragrunt.hcl
```

### 5.4 Bucket ja tühi state

State läheb S3 bucketisse, aga bucketit veel pole. Terragrunt oskab selle luua, kui annad lipu `--backend-bootstrap`. Ilma lipuna Terragrunt bucketit ei loo, sest bucketi loomine on teadlik samm. Vale nimega bucket jääks kontole maksma.

Pärast seda küsi plaani ja loe see hoolikalt läbi. Masin töötab ju juba osast 4. Mida plaan selle kohta ütleb?

Enne käivitamist kontrolli, et kõik kolm faili on õiges kohas. Käsk peab näitama kolme faili ja ühtegi veateadet.

```bash
ls ~/kursus/k06-aws/root.hcl ~/kursus/k06-aws/live/yksik/terragrunt.hcl ~/kursus/k06-aws/yksik/terraform.tfstate
```

```bash
cd ~/kursus/k06-aws/live/yksik
terragrunt init --backend-bootstrap
terragrunt plan
```

??? success "Oodatav tulemus"

    `init` lõpeb reaga `Successfully configured the backend "s3"!`. **`plan` ütleb `Plan: 6 to add`.**

??? question "Leia põhjus"

    Masin töötab ju juba. Miks tahab `plan` luua kuus ressurssi? Mis juhtuks, kui teeksid nüüd `apply`?

    ??? tip "Vihje"

        Kus on state, mida Terragrunt praegu loeb, ja kus on state, kus masin kirjas on?

    ??? success "Vastus"

        Terragrunt loeb S3-st uut tühja state'i. Vana state on kaustas `yksik`. Tühja state'i järgi ei ole midagi olemas. `apply` looks teise masina, teise security groupi ja teise võtme, aga vanad jääksid alles ja maksaksid edasi, sest ükski state neid enam ei tea. **Seepärast loe plaani enne `apply`-d.**

### 5.5 State'i kolimine

Käsk `state push` laadib vana state'i kaustast `yksik` S3-sse. Pärast seda teab OpenTofu jälle, et masin on olemas, ja teine plaan ei taha midagi luua.

Nii kolitakse state ka ettevõtetes. Taristu jääb puutumata, muutub ainult koht, kus state'i hoitakse.

```bash
cd ~/kursus/k06-aws/live/yksik
terragrunt state push ~/kursus/k06-aws/yksik/terraform.tfstate
terragrunt plan
```

Vana state'i tee on kirjas täispikkuses, sest Terragrunt käivitab OpenTofu oma vahekaustas `.terragrunt-cache` ja suhteline tee, näiteks `../../yksik`, ei viiks sealt õigesse kohta.

??? warning "Kui tuleb `no such file or directory` või `Cannot read statefile`"

    Vana state'i fail ei ole seal, kust käsk seda otsib. Kontrolli käsuga `ls ~/kursus/k06-aws/yksik/terraform.tfstate`, et fail on olemas, ja kasuta käsus sama täispikka teed. Kui faili pole, siis ära kausta `yksik` uuesti ära loo, vaid küsi koolitajalt.

??? warning "Kui Terragrunt ütleb, et `terragrunt.hcl` puudub"

    Oled vales kaustas. Käsk `pwd` peab näitama `~/kursus/k06-aws/live/yksik`. Seal peab olema fail `terragrunt.hcl` sammust 5.3 ja kaks kausta kõrgemal fail `root.hcl` sammust 5.2.

??? success "Oodatav tulemus"

    `No changes. Your infrastructure matches the configuration.` Kood, state ja AWS on jälle kooskõlas ja ühtegi ressurssi ei loodud uuesti.

??? warning "Kui plaan ütleb `0 to add, 2 to change`"

    Plaan tahab muuta kahte tulemüüri reeglit, sest `my_ip` failis `live/yksik/terragrunt.hcl` ei ole sama mis osas 4. Võrdle neid sammu 5.3 käsuga `grep`, paranda aadress ja tee `terragrunt plan` uuesti. `apply` pole vaja teha.

??? warning "Kui plaan ütleb `1 to add, 1 to destroy` ja real `ami` on `forces replacement`"

    Sinu kood on õige. Ubuntu avaldab uusi masinapilte mitu korda nädalas ja kood küsib iga kord kõige uuemat. Kui uus pilt ilmus pärast masina loomist, tahab plaan masina uue pildiga asendada. Ära tee `apply`, mine edasi sammuga 5.6. Sammus 5.7 kustutad selle masina niikuinii. State'i kolimine õnnestus, kui `terragrunt state list` näitab seitset rida.

Konsoolis on nüüd **S3 → Buckets** all bucket `k06-state-…`. Kausta `live/yksik/` all on `terraform.tfstate`. Vahekaardil **Versions** näed iga state'i muudatust eraldi versioonina.

### 5.6 Lukk

State on nüüd ühes kohas ja seda saavad kasutada kõik, kellel on õigus. Kui kaks inimest teeksid samal ajal `apply`, kirjutaksid nad sama state'i üle ja tulemus oleks segane. Selle vastu on **lukk**. Kes alustab, paneb state'i kõrvale lukufaili ja teine peab ootama.

Proovid seda kahe terminaliga, nagu oleksite kaks inimest. Ava teine terminal (VS Code'is **Terminal → Split Terminal**). Esimeses käivita `terragrunt apply` ja ära vasta küsimusele, nii jääb lukk peale. Teises käivita kohe:

```bash
cd ~/kursus/k06-aws/live/yksik
terragrunt plan -lock-timeout=0s
```

??? success "Oodatav tulemus"

    ```text
    Error: Error acquiring the state lock
    Lock Info:
      Operation: OperationTypeApply
      Who:       kasutaja@control
    ```

    Teine käsk ei pääse state'i juurde, kuni esimene töötab. Vasta esimeses terminalis `no`.

<figure markdown="span">
  ![Enne on state fail yksik/terraform.tfstate control'is, lukuta. terragrunt state push viib selle S3 bucketisse k06-state-<konto>, seadistus on root.hcl-is ja use_lockfile = true. Kui terminalis 1 käib terragrunt apply, saab terminal 2 plan'i peale vea Error acquiring the state lock](assets/k06_t_terragrunt_state.png)
  <figcaption>Joonis 6.8. State liigub control'ist S3-sse ja saab luku (Talvik, 2026).</figcaption>
</figure>

### 5.7 Vana kaust ja masin ära

Üksikut masinat pole enam vaja, osas 6 tuleb selle asemele klaster. `destroy` kustutab kõik, mida state teab, ehk masina, võtme, tulemüüri ja selle reeglid. Seejärel kustutad vana kausta `yksik`, sest selle state on nüüd S3-s ja kood moodulis. Giti lähevad ühine fail, moodul ja keskkonna fail.

```bash
terragrunt destroy
rm -rf ~/kursus/k06-aws/yksik
cd ~/kursus
git add k06-aws/root.hcl k06-aws/moodulid/yksik k06-aws/live/yksik
git commit -m "k06: üks masin Terragrunti all, state S3-s"
```

??? success "Oodatav tulemus"

    `Destroy complete! Resources: 6 destroyed.`

## Osa 6 · Klaster koodist

Üks käsk loob tühjale kontole kolm töösõlme, Kubernetese, koormusjaoturi ja Labori seisu kahes keskkonnas. Keegi ei logi masinasse.

Töö käib control'is kaustas `~/kursus/k06-aws`. Osa on tehtud, kui `/health` vastab nii tootmises kui ka staging'us `"status":"UP"`.
{ .osa-algus }

### 6.1 Valmis failid

Klastri tegemiseks on vaja käivitusskripte, mis paigaldavad masinatele k3s'i ja Labori seisu. Need on starteris valmis, sest tänane teema on OpenTofu ja Terragrunt, mitte k3s'i paigaldamine. Sina kirjutad OpenTofu koodi, mis loob masinad ja annab neile need skriptid kaasa.

Kaustas `moodulid/klaster` on neli faili, mida ei pea muutma. Vaata need üle, et teaksid, mida kood osades 6.2–6.6 kasutab:

??? note "Tabel 6.1. Valmis failid"

    | Fail | Mida teeb |
    |---|---|
    | `server.sh` | `user_data`: paigaldab k3s-i juhtosa, kirjutab Labori seisu ja Headlampi failid kausta, mille k3s ise rakendab, ja **loob paroolid klastris** (`openssl rand`) |
    | `too.sh` | `user_data`: paigaldab k3s-i töösõlme ja liitub serveriga |
    | `labseis.yaml.tftpl` | Labori seis Kubernetese jaoks: 5 teenust, probe'id, andmebaasi ketas. Nimeruum ja koopiate arv tulevad muutujast |
    | `headlamp.yaml` | Kubernetese veebiliides ja kasutaja, kes saab ainult vaadata |

Paroolid ei ole koodis ega OpenTofu state'is. Need luuakse klastris ja masinast ei lahku.

### 6.2 Provider ja muutujad

Klastri moodul algab samamoodi nagu osa 4, providerite ja muutujatega.

Lisaks AWS-ile on teine provider `hashicorp/random`. See teeb juhusliku tokeni, millega töösõlmed klastriga liituvad. Server ja kõik töösõlmed saavad sama tokeni ja ainult selle tokeniga masin pääseb klastrisse.

`default_tags` paneb igale ressursile kolm silti, milleks on projekt, omanik ja tööriist, mis ressurssi haldab. Kui keegi leiab kontol tundmatu masina, näeb ta siltidest, kelle oma see on ja et seda tohib muuta ainult koodiga.

??? example "Ülesanne: fail `k06-aws/moodulid/klaster/main.tf`, algus"

    ```hcl title="k06-aws/moodulid/klaster/main.tf"
    terraform {  # (1)!
      required_providers {
        aws = {
          source  = "hashicorp/aws"
          version = "~> 6.0"
        }
        random = {
          source  = "hashicorp/random"
          version = "~> 3.6"
        }
      }
    }

    provider "aws" {
      region = "eu-north-1"  # (2)!
      default_tags {
        tags = {
          Project   = "labseis"
          Owner     = var.omanik  # (3)!
          ManagedBy = "terragrunt"
        }
      }
    }

    variable "my_ip" {
      description = "Sinu avalik IP-aadress kujul 1.2.3.4/32"
      type        = string
    }

    variable "omanik" {
      description = "Sinu GitHubi kasutajanimi"
      type        = string
    }

    variable "toosolmed" {  # (4)!
      description = "Töösõlmede nimed"
      type        = set(string)
      default     = ["too1", "too2", "too3"]
    }

    variable "image_owner" {
      description = "Kelle ghcr.io-s on Labori seisu image'id"
      type        = string
    }

    variable "image_tag" {
      description = "Image'i silt"
      type        = string
    }

    resource "random_password" "k3s" {  # (5)!
      length  = 32
      special = false
    }

    data "aws_ssm_parameter" "ubuntu" {  # (6)!
      name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
    }

    data "aws_vpc" "vaikimisi" {  # (7)!
      default = true
    }

    data "aws_subnets" "vaikimisi" {
      filter {
        name   = "vpc-id"
        values = [data.aws_vpc.vaikimisi.id]
      }
    }
    ```

    1. Koodil on kaks providerit, AWS ja random. `init` laadib need alla.
    2. Kõik ressursid luuakse Stockholmi.
    3. Iga ressurss saab sildiks sinu GitHubi nime. Nii on kontol näha, kelle oma see on.
    4. Töösõlmede nimed. Kolm nime tähendab kolme masinat.
    5. Klastri liitumise token on 32 juhuslikku märki. Ainult selle tokeniga masin pääseb klastrisse.
    6. Küsib uusima Ubuntu AMI-i numbri, nagu osas 3.2. `data` ainult loeb, midagi ei looda.
    7. Kasutab AWS-i vaikimisi võrku, mida nägid osas 1.4. Uut võrku ei looda.

### 6.3 Õigused ja tulemüür

Masinad vajavad õigusi ja tulemüüri.

Masinad saavad **rolli**, mitte võtme. Roll `AmazonSSMManagedInstanceCore` lubab masinat hallata Session Manageri kaudu, seega SSH-d ja porti 22 pole vaja. Koormusjaotur on internetis ainult sinu IP-le. Klastri masinad räägivad omavahel kõigis portides ja koormusjaoturilt saavad ainult pordid 30080 ja 30081.

??? example "Ülesanne: lisa `main.tf`-i lõppu"

    ```hcl title="k06-aws/moodulid/klaster/main.tf"
    resource "aws_iam_role" "masin" {  # (1)!
      name = "k06-masin"
      assume_role_policy = jsonencode({
        Version = "2012-10-17"
        Statement = [{
          Effect    = "Allow"
          Principal = { Service = "ec2.amazonaws.com" }
          Action    = "sts:AssumeRole"
        }]
      })
    }

    resource "aws_iam_role_policy_attachment" "ssm" {
      role       = aws_iam_role.masin.name
      policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"  # (2)!
    }

    resource "aws_iam_instance_profile" "masin" {
      name = "k06-masin"
      role = aws_iam_role.masin.name
    }

    resource "aws_security_group" "lb" {  # (3)!
      name        = "k06-lb"
      description = "K6 koormusjaotur"
    }

    resource "aws_vpc_security_group_ingress_rule" "lb_http" {
      security_group_id = aws_security_group.lb.id
      cidr_ipv4         = var.my_ip
      ip_protocol       = "tcp"
      from_port         = 80
      to_port           = 80
    }

    resource "aws_vpc_security_group_ingress_rule" "lb_staging" {
      security_group_id = aws_security_group.lb.id
      cidr_ipv4         = var.my_ip
      ip_protocol       = "tcp"
      from_port         = 81
      to_port           = 81
    }

    resource "aws_vpc_security_group_egress_rule" "lb_valja" {
      security_group_id = aws_security_group.lb.id
      cidr_ipv4         = "0.0.0.0/0"
      ip_protocol       = "-1"
    }

    resource "aws_security_group" "klaster" {  # (4)!
      name        = "k06-klaster"
      description = "K6 k3s klaster"
    }

    resource "aws_vpc_security_group_ingress_rule" "sisemine" {
      security_group_id            = aws_security_group.klaster.id
      referenced_security_group_id = aws_security_group.klaster.id  # (5)!
      ip_protocol                  = "-1"
    }

    resource "aws_vpc_security_group_ingress_rule" "nodeport" {
      security_group_id            = aws_security_group.klaster.id
      referenced_security_group_id = aws_security_group.lb.id  # (6)!
      ip_protocol                  = "tcp"
      from_port                    = 30080
      to_port                      = 30081
    }

    resource "aws_vpc_security_group_egress_rule" "klaster_valja" {
      security_group_id = aws_security_group.klaster.id
      cidr_ipv4         = "0.0.0.0/0"
      ip_protocol       = "-1"
    }
    ```

    1. Roll, mida EC2 masin tohib kasutada. Masinale ei anta ühtegi võtit.
    2. Need õigused lubavad Session Manageril masinat hallata. Seda kasutad osas 7.
    3. Koormusjaoturi tulemüür lubab sisse ainult sinu IP-lt, pordid 80 ja 81.
    4. Klastri masinate tulemüür.
    5. Klastri masinad räägivad omavahel kõigis portides.
    6. Koormusjaoturilt tulevad ainult pordid 30080 ja 30081. Porti 22 pole, SSH-d ei kasutata.

### 6.4 Masinad

Nüüd tulevad masinad. Klastris on üks **server**, mis juhib klastrit, ja kolm **töösõlme**, kus rakendused töötavad. Iga masin saab käivitusskripti. Server saab skripti `server.sh`, töösõlmed skripti `too.sh`.

Skriptidesse on vaja panna väärtused, mis selguvad alles koodi käivitamisel. `templatefile` loeb skripti ja asendab selles kohatäited. Serverile läheb token ja Labori seisu kahe keskkonna failid, töösõlmedele serveri privaatne aadress ja sama token. Tootmises töötab rakendus kahes koopias, staging'us ühes.

??? example "Ülesanne: lisa `main.tf`-i lõppu"

    ```hcl title="k06-aws/moodulid/klaster/main.tf" hl_lines="3"
    resource "aws_instance" "server" {
      ami                         = data.aws_ssm_parameter.ubuntu.value
      instance_type               = "t3.medium"
      iam_instance_profile        = aws_iam_instance_profile.masin.name
      vpc_security_group_ids      = [aws_security_group.klaster.id]
      user_data_replace_on_change = true
      user_data = templatefile("${path.module}/server.sh", {  # (1)!
        token      = random_password.k3s.result
        production = templatefile("${path.module}/labseis.yaml.tftpl", { ns = "production", replicas = 2, nodeport = 30080, owner = var.image_owner, tag = var.image_tag })  # (2)!
        staging    = templatefile("${path.module}/labseis.yaml.tftpl", { ns = "staging", replicas = 1, nodeport = 30081, owner = var.image_owner, tag = var.image_tag })  # (3)!
        headlamp   = file("${path.module}/headlamp.yaml")
      })

      tags = {
        Name = "k06-server"
      }
    }

    resource "aws_instance" "too" {
      for_each                    = var.toosolmed  # (4)!
      ami                         = data.aws_ssm_parameter.ubuntu.value
      instance_type               = "t3.small"
      iam_instance_profile        = aws_iam_instance_profile.masin.name
      vpc_security_group_ids      = [aws_security_group.klaster.id]
      user_data_replace_on_change = true
      user_data = templatefile("${path.module}/too.sh", {
        token  = random_password.k3s.result
        server = aws_instance.server.private_ip  # (5)!
      })

      tags = {
        Name = "k06-${each.key}"
      }
    }
    ```

    1. `templatefile` loeb skripti `server.sh` ja paneb sinna allolevad väärtused. Masin käivitab skripti esimesel käivitusel.
    2. Labori seis tootmisse kahe koopiaga, NodePort 30080.
    3. Labori seis staging'usse ühe koopiaga, NodePort 30081.
    4. Üks masin iga nime kohta muutujas `toosolmed` ehk too1, too2, too3.
    5. Töösõlm saab serveri aadressi, et klastriga liituda. Seepärast luuakse server enne töösõlmi.

### 6.5 Koormusjaotur

Rakendused töötavad klastri masinates, aga internetist nendeni otse ei pääse. Klastri ette tuleb **koormusjaotur**, mis on klastri ainus uks internetti. See võtab päringu vastu ja saadab selle mõnele töötavale masinale.

Koormusjaotur saadab pordi 80 päringud tootmisse (NodePort 30080) ja pordi 81 päringud staging'usse (NodePort 30081). Iga 10 sekundi järel küsib see igalt masinalt `/health`. Masin, mis ei vasta, jääb liiklusest välja. Just see hoiab osa 8 rikkekatses tootmise töös.

??? example "Ülesanne: lisa `main.tf`-i lõppu"

    ```hcl title="k06-aws/moodulid/klaster/main.tf"
    resource "aws_lb" "tere" {  # (1)!
      name               = "k06-tere"
      load_balancer_type = "application"
      security_groups    = [aws_security_group.lb.id]
      subnets            = data.aws_subnets.vaikimisi.ids
    }

    locals {
      masinad = merge({ server = aws_instance.server.id }, { for k, m in aws_instance.too : k => m.id })  # (2)!
    }

    resource "aws_lb_target_group" "production" {  # (3)!
      name     = "k06-production"
      port     = 30080
      protocol = "HTTP"
      vpc_id   = data.aws_vpc.vaikimisi.id
      health_check {
        path     = "/health"
        interval = 10
      }
    }

    resource "aws_lb_target_group_attachment" "production" {
      for_each         = local.masinad
      target_group_arn = aws_lb_target_group.production.arn
      target_id        = each.value
      port             = 30080
    }

    resource "aws_lb_listener" "http" {  # (4)!
      load_balancer_arn = aws_lb.tere.arn
      port              = 80
      protocol          = "HTTP"
      default_action {
        type             = "forward"
        target_group_arn = aws_lb_target_group.production.arn
      }
    }

    resource "aws_lb_target_group" "staging" {
      name     = "k06-staging"
      port     = 30081
      protocol = "HTTP"
      vpc_id   = data.aws_vpc.vaikimisi.id
      health_check {
        path     = "/health"
        interval = 10
      }
    }

    resource "aws_lb_target_group_attachment" "staging" {
      for_each         = local.masinad
      target_group_arn = aws_lb_target_group.staging.arn
      target_id        = each.value
      port             = 30081
    }

    resource "aws_lb_listener" "staging" {  # (5)!
      load_balancer_arn = aws_lb.tere.arn
      port              = 81
      protocol          = "HTTP"
      default_action {
        type             = "forward"
        target_group_arn = aws_lb_target_group.staging.arn
      }
    }

    output "url" {  # (6)!
      value = "http://${aws_lb.tere.dns_name}"
    }

    output "staging" {
      value = "http://${aws_lb.tere.dns_name}:81"
    }

    output "server_id" {
      value = aws_instance.server.id
    }
    ```

    1. Koormusjaotur ise. `application` tähendab, et see saab aru HTTP-päringutest.
    2. Kõigi nelja masina ID-d ühes loendis, et koormusjaotur saadaks liiklust kõigile.
    3. Sihtrühm määrab, kuhu tootmise päringud lähevad. Tervisekontroll küsib iga 10 sekundi järel `/health`.
    4. Kuulab porti 80 ja saadab päringud tootmise sihtrühma.
    5. Port 81 läheb staging'usse.
    6. Aadress, mille avad brauseris. Käsk `terragrunt output -raw url` näitab seda.

Moodul on valmis. `tofu fmt` joondab koodi ühtlaseks, sama kontrolli teeb hiljem ka töövoog osas 9.

```bash
tofu fmt -recursive ~/kursus/k06-aws/moodulid
```

### 6.6 Keskkond ja apply

Moodul on valmis, aga see on mall. Klaster tekib alles siis, kui mõni keskkond seda moodulit kasutab. Viimane fail on keskkonna `live/klaster` oma. See ütleb, millist moodulit kasutatakse ja millised on sinu väärtused.

Seejärel käivitad klastri. `plan` näitab, mida luuakse, `apply` loob selle. Siit alates klaster töötab ja kulutab krediiti, kuni osas 10 selle kustutad.

??? example "Ülesanne: fail `k06-aws/live/klaster/terragrunt.hcl`"

    `omanik` on sinu GitHubi kasutajanimi, `my_ip` sama mis osas 5.

    ```hcl title="k06-aws/live/klaster/terragrunt.hcl"
    include "root" {
      path = find_in_parent_folders("root.hcl")
    }

    terraform {
      source = "../../moodulid/klaster"
    }

    inputs = {
      omanik      = "sinu-github"
      my_ip       = "1.2.3.4/32"
      image_owner = "hkhk-tk"
      image_tag   = "k6"
    }
    ```

Enne käsku mõtle läbi, mitu ressurssi plaan lisab.

```bash
cd ~/kursus/k06-aws/live/klaster
terragrunt plan
terragrunt apply
```

??? success "Oodatav tulemus"

    `Plan: 29 to add`. `apply` aga kukub serveri juures.

??? question "Leia põhjus"

    Mida ütleb veateade? Mitu ressurssi jõuti luua?

    ??? tip "Vihje"

        Free plani konto lubab ainult osa masinatüüpe. Nende loendi annab `aws ec2 describe-instance-types --filters Name=free-tier-eligible,Values=true --query 'InstanceTypes[].InstanceType'`.

    ??? success "Vastus"

        `InvalidParameterCombination: The specified instance type is not eligible for Free Tier`. `t3.medium` ei ole Free planil lubatud, `t3.small` on. Tulemüür, roll ja koormusjaotur jõuti luua ja need on state'is. Paranda failis serveri tüüp `t3.small`-iks ja käivita `terragrunt apply` uuesti. Plaan lisab ainult puuduvad ressursid.

??? success "Oodatav tulemus pärast parandust"

    `Apply complete!` ja kolm väljundit `server_id`, `staging` ja `url`. Kokku võtab see 2–3 minutit.

Masinad on olemas, aga k3s-i paigaldus ja image'ite tõmbamine võtab veel 2–5 minutit. Oota, kuni tootmine vastab:

```bash
URL=$(terragrunt output -raw url)
until curl -s $URL/health | grep -q '"status":"UP"'; do sleep 15; echo ootan; done
{ echo "tootmine: $(curl -s $URL/health)"; echo "staging: $(curl -s $(terragrunt output -raw staging)/health)"; } | tee ../../logid/klaster.txt
```

??? success "Oodatav tulemus"

    ```text
    tootmine: {"status":"UP","db":"UP","queue":"UP","cache":"UP"}
    staging: {"status":"UP","db":"UP","queue":"UP","cache":"UP"}
    ```

Ava brauseris aadress `$URL/s/demo-kati-token`. Ilma lõputa küsib Labori seis tokenit. Andmebaasis on kolm demoõppijat ja see on ühe token.

<figure markdown="span">
  ![Labori seis tootmises: pealkiri Minu labori seis, demoõppija nimi ja IS1-26, tabel Tulemusi veel pole, all labori-seis 1.1.0](assets/k06_laboriseis.png)
  <figcaption>Joonis 6.9. Labori seis töötab AWS-is koormusjaoturi taga.</figcaption>
</figure>

Klaster töötab. Salvesta kood ja `/health` vastuste logi Giti. Logi on tõend, mida Classroom 50 kontrollib.

```bash
cd ~/kursus
git add k06-aws/moodulid/klaster/main.tf k06-aws/live/klaster k06-aws/logid/klaster.txt
git commit -m "k06: klaster Terragrundiga, Labori seis kahes keskkonnas"
```

## Osa 7 · Haldus ilma avatud portideta

Klastrit haldad ilma SSH-ta ja ilma ühegi avatud haldusportita. Session Manager teeb rolli õigustega krüpteeritud ühenduse ja iga sessioon jääb AWS-i logisse.

Töö käib control'is. Osa on tehtud, kui `kubectl get nodes` näitab 4 sõlme ja Headlampis on nimeruumid production ja staging.
{ .osa-algus }

### 7.1 Käsurida serveris

4. kohtumisel läksid masinasse SSH-ga, sest masinal oli port 22 lahti ja control'is oli privaatvõti. Klastri masinatel porti 22 lahti ei ole ja võtit ka pole. Sisse saad ikkagi, sest masinas töötab Session Manageri agent, mis hoiab ise ühendust AWS-iga. Sina küsid AWS-ilt sessiooni oma `aws login` õigustega ja AWS ühendab sind masinaga.

Esimene käsk võtab state'ist serveri ID ja avab sellega sessiooni. Pärast seda oled serveri käsureal, mitte enam control'is ja viip muutub.

```bash
cd ~/kursus/k06-aws/live/klaster
aws ssm start-session --target $(terragrunt output -raw server_id)
```

Serveris vaatad klastrit:

- `kubectl get nodes` näitab klastri masinaid ehk sõlmi, milleks on üks server ja kolm töösõlme. Kõik peavad olema olekus `Ready`;
- `kubectl get pods -n production -o wide` näitab tootmise rakendusi ja seda, millises masinas iga koopia töötab. Seda on vaja osas 8;
- `exit` viib tagasi control'i.

```bash
sudo k3s kubectl get nodes
sudo k3s kubectl get pods -n production -o wide
exit
```

??? success "Oodatav tulemus"

    4 sõlme olekus `Ready`, üks neist `control-plane`. Tootmises on 7 pod'i ja veerus `NODE` on näha, mis masinas igaüks töötab.

??? warning "Kui `TargetNotConnected`"

    SSM-i agent masinas käivitub paar minutit pärast masina loomist. Oota ja proovi uuesti.

### 7.2 Headlamp tunneliga

Käsureal näeb klastrit tekstina. **Headlamp** on Kubernetese veebiliides, kus on näha samad asjad pildina, ehk masinad, rakendused ja nende olek. Headlamp töötab klastris pordil 30082, aga see port ei ole internetti avatud.

Sinna pääseb **tunneliga**. Session Manager suunab control'i pordi 8080 serveri pordile 30082. VS Code näeb, et control'is avati port, ja suunab selle omakorda sinu arvutisse (vahekaart **Ports**). Brauseris avad `localhost:8080` ja näed klastri veebiliidest, kuigi ükski port pole internetti lahti.

<figure markdown="span">
  ![Brauser avab localhost:8080. Control'is hoiab aws ssm tunnelit lahti, ühendus käib AWS Session Manageri kaudu serveri porti 30082, kus töötab Headlamp ainult lugemiseks. SSH-porti pole avatud](assets/k06_t_ssm_tunnel.png)
  <figcaption>Joonis 6.10. Headlamp SSM-tunneli kaudu, ilma avatud pordita (Talvik, 2026).</figcaption>
</figure>

Käsk avab tunneli ja jääb tööle. Ära sulge seda terminali, kuni Headlampi kasutad.

```bash
aws ssm start-session --target $(terragrunt output -raw server_id) \
  --document-name AWS-StartPortForwardingSession \
  --parameters portNumber=30082,localPortNumber=8080
```

Teises terminalis tee token, mis kehtib 2 tundi ja lubab ainult vaadata:

```bash
cd ~/kursus/k06-aws/live/klaster
aws ssm start-session --target $(terragrunt output -raw server_id)
sudo k3s kubectl -n kube-system create token vaataja --duration=2h
exit
```

Tunnel avab pordi 8080 control'is, aga brauser on sinu arvutis. Port tuleb sinu arvutisse edasi suunata ja seda teeb VS Code.

1. Ava VS Code'is all vahekaart **Ports**. Kui seda pole näha, vali menüüst **View → Open View** ja kirjuta `Ports`.
2. Kui real 8080 midagi ei ole, vajuta **Forward a Port**, kirjuta `8080` ja vajuta Enter.
3. Veerus **Forwarded Address** on aadress, mille pead avama. Tavaliselt on see `localhost:8080`. Kui sinu arvutis on port 8080 juba kasutusel, valib VS Code teise pordi, näiteks `localhost:8081`. Ava alati see aadress, mis veerus kirjas on. Maakera ikoon rea lõpus avab selle brauseris.

Brauseris on klastri **main** juures olek **Authentication required**. Klõpsa klastril, kleebi token väljale **ID token** ja vajuta **Authenticate**.

??? warning "Kui leht ei avane"

    Kontrolli kolme asja järjest.

    - Tunneli terminal peab olema lahti ja seal peab olema rida `Waiting for connections...`. Kui terminal on suletud, käivita tunneli käsk uuesti.
    - Control'is peab port vastama. Käsk `curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/` uues terminalis peab trükkima `200`.
    - VS Code'i vahekaardil **Ports** peab olema rida 8080. Ava aadress veerust **Forwarded Address**, mitte peast kirjutatud `localhost:8080`.

??? warning "Kui ühes arvutis töötab ja teises mitte"

    Põhjus on siis selles arvutis, mitte klastris. Windowsis kontrolli PowerShellis kolme asja.

    Kas port 8080 on juba kasutusel. Tühi vastus tähendab, et port on vaba.

    ```powershell
    netstat -ano | findstr ":8080"
    ```

    Kas tunnel vastab ilma brauserita. Vastus `200` tähendab, et tunnel töötab ja viga on brauseris.

    ```powershell
    curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:8080/
    ```

    Kas brauser kasutab puhverserverit. Kui vastus ei ole `Direct access`, proovi teist brauserit või aadressi `http://127.0.0.1:8080`.

    ```powershell
    netsh winhttp show proxy
    ```

**Teine viis ilma VS Code'ita** on SSH-tunnel oma arvutist control'i. Tunneli käsk control'is jääb tööle nagu enne.

1. Ava oma arvutis uus terminal. Windowsis sobib PowerShell.
2. Käivita käsk oma control'i aadressiga ja jäta aken lahti.
3. Ava brauseris `http://localhost:8080`.

```bash
ssh -L 8080:localhost:8080 kasutaja@192.168.125.X
```

Liiklus käib siis kolmes lõigus. Sinu arvuti port 8080 läheb SSH-ga control'i porti 8080 ja sealt viib Session Manager selle serveri porti 30082, kus töötab Headlamp.

??? warning "Kui sinu arvutis on port 8080 juba kasutusel"

    Vali vasakule teine number, näiteks 9090, ja ava brauseris `http://localhost:9090`.

    ```bash
    ssh -L 9090:localhost:8080 kasutaja@192.168.125.X
    ```

<figure markdown="span">
  ![Headlampi aken Authentication: väli ID token ja nupp Authenticate](assets/k06_headlamp_token.png)
  <figcaption>Joonis 6.11. Token on üks pikk rida, mis algab eyJ. Kopeeri see ilma reavahetusteta.</figcaption>
</figure>

??? success "Oodatav tulemus"

    **Map** näitab nimeruume production ja staging, kummaski 5 teenust. **Nodes** näitab 4 sõlme.

??? warning "Kui `Error authenticating`"

    Token läks kopeerimisel mitmele reale. Kopeeri uuesti nii, et see oleks üks rida.

## Osa 8 · Rikkekatse

Üks masin kaob ja vaatad, kas tootmine jääb tööle ilma, et keegi midagi teeks. Seda nimetatakse **rikkekatseks**. Rike tekitatakse ise, kontrollitud tingimustes, et teada, mis juhtub siis, kui see tuleb ootamatult.

Töö käib control'is ja AWS-i konsoolis. Osa on tehtud, kui oled leidnud, miks tootmine masina kadudes maha läks, parandanud selle koodis ja teisel katsel vastab tootmine ka masina kustutamise ajal.
{ .osa-algus }

### 8.1 Kus koopiad on

Enne masina kustutamist on vaja teada, millistel masinatel rakenduse koopiad töötavad. Tootmises on kaks `app01` ja kaks `web01` koopiat. Headlampis ava **Map** ja vali ülal **Group By: Node**. Või vaata SSM-i käsureal:

```bash
sudo k3s kubectl get pods -n production -o wide
```

Leia masin, kus on mõlemad `app01` koopiad või kõige rohkem tootmise pod'e. Vaata selle masina IP-aadressi (sõlme nimi `ip-172-31-…`).

Enne järgmist sammu mõtle läbi, mis juhtub, kui see masin kaob.

### 8.2 Masin kaob

Nüüd kustutad masina, kus on kõige rohkem tootmise pod'e. Samal ajal jälgib control'is tsükkel iga 10 sekundi järel, kas tootmine vastab. Nii näed täpselt, kui kaua tootmine oli maas ja millal see tagasi tuli.

AWS-i konsoolis **EC2 → Instances** leia masin, mille **Private IP** on sama mis sõlme nimes. Vali see ja **Instance state → Terminate instance**. Control'is jälgi tootmist:

```bash
cd ~/kursus/k06-aws/live/klaster
URL=$(terragrunt output -raw url)
for i in $(seq 1 30); do echo "$(date +%T) $(curl -s -m 5 -o /dev/null -w '%{http_code}' $URL/health)"; sleep 10; done
```

??? question "Leia põhjus"

    Mitu minutit oli tootmine maas? Miks ei aidanud kaks koopiat?

    ??? tip "Vihje"

        Headlampis ava **Cluster**, vali nimeruum `production` ja vaata **Events** loendit aja järgi. Mis sündmus oli esimene?

    ??? success "Vastus"

        Mõlemad koopiad olid samas masinas. Kubernetes paneb pod'i sinna, kus on ruumi, ega tea, et koopiad peaksid olema eri masinates. Lisaks ootab Kubernetes vaikimisi umbes 5 minutit, enne kui ta mittetöötavalt sõlmelt pod'id teistele tõstab. Kogu selle aja on tootmine maas. Kaks koopiat aitavad ainult siis, kui need on eri masinates.

### 8.3 Parandus koodis

Mõlemad põhjused parandatakse koodis, mitte käsitsi klastris:

- `topologySpreadConstraints` nõuab, et koopiad oleksid eri masinates;
- `tolerationSeconds: 30` tõstab pod'i rikkis masinalt ära 30 sekundiga, mitte 5 minutiga.

Siis teed katse uuesti ja võrdled tulemust.

<figure markdown="span">
  ![Enne parandust on mõlemad app01 koopiad masinas too1. Kui too1 kustutatakse, on tootmine umbes 5 minutit maas. Pärast parandust on app01 koopiad eri masinates, teine koopia vastab ja 30 sekundi pärast tõstetakse pod'id ümber. Parandus tehakse koodis ja rakendatakse terragrunt apply'ga](assets/k06_t_rikkekatse.png)
  <figcaption>Joonis 6.12. Rikkekatse enne ja pärast koopiate jaotamist (Talvik, 2026).</figcaption>
</figure>

??? example "Ülesanne: `labseis.yaml.tftpl`, Deployment'ides `app01` ja `web01`"

    Lisa mõlema Deployment'i plokis `spec:` (pod'i mall) rea `containers:` ette. `app01` asemel kirjuta `web01` juures `web01`.

    ```yaml title="k06-aws/moodulid/klaster/labseis.yaml.tftpl"
          topologySpreadConstraints:
            - maxSkew: 1
              topologyKey: kubernetes.io/hostname
              whenUnsatisfiable: DoNotSchedule
              labelSelector: {matchLabels: {app: app01}}
          tolerations:
            - {key: node.kubernetes.io/unreachable, operator: Exists, effect: NoExecute, tolerationSeconds: 30}
            - {key: node.kubernetes.io/not-ready, operator: Exists, effect: NoExecute, tolerationSeconds: 30}
    ```

Mall on serveri `user_data` osa. Enne käsku mõtle läbi, mida `plan` sellega teeb.

```bash
terragrunt plan
```

??? success "Oodatav tulemus"

    Server ja töösõlmed asendatakse (`must be replaced`), sest `user_data` muutus. Masinat ei parandata, see tehakse uuesti. Koos sellega luuakse ka kustutatud masin uuesti.

Rakenda muudatus. Teine käsk ootab, kuni tootmine vastab jälle `UP`, ja trükib vahepeal `ootan`.

```bash
terragrunt apply
until curl -s $URL/health | grep -q '"status":"UP"'; do sleep 15; echo ootan; done
```

Klaster on uus, seega korda 8.1 ja 8.2. Leia masin, kus on üks `app01`, kustuta see ja jälgi tootmist.

??? success "Oodatav tulemus"

    Koopiad on eri masinates. Proovis kontrolliti tootmist iga 10 sekundi järel ja see vastas 30 kontrollist 27 korda koodiga 200. Kolm kontrolli ebaõnnestusid, kuni koormusjaoturi tervisekontroll masina eemaldas.

??? question "Kontrolli ennast"

    `db01`, `mc01` ja `rmq01` on ühes koopias. Mis juhtub, kui kaob masin, kus on `db01`?

    ??? success "Vastus"

        Tootmine läheb maha, kuni andmebaas teises masinas käivitub. Kahe koopiaga rakendus ei aita, kui andmebaas on üks. Ettevõttes kasutatakse selleks hallatud andmebaasi, näiteks AWS RDS mitmes käideldavustsoonis.

Salvesta parandus Giti.

```bash
cd ~/kursus
git add k06-aws/moodulid/klaster/labseis.yaml.tftpl
git commit -m "k06: koopiad eri masinatele, rike 30 sekundiga"
```

## Osa 9 · Kontroll iga push'iga

Iga push GitHubis käivitab töövoo, mis kontrollib, et kood on vormis ja kehtiv, enne kui keegi seda pilves käivitab.

Mis on CI ja CD ning kuidas GitHub Actions töötab, on lahti seletatud [loengu osas 1](loeng.md#1-tootab-minu-arvutis). Mis tüüpi teste on olemas ja millal neid kasutatakse, on [loengu osas 2](loeng.md#testide-tuubid). Siin teed CI ise. Sama tööriist kontrollib su töid juba siis, kui teed tag'i ja Classroom 50 annab tulemuse.

Töö käib control'is kaustas `~/kursus` ja GitHubi veebis. Osa on tehtud, kui töövoo **K6 CI** kõik kolm tööd on rohelised ja haru `main` on kaitstud.
{ .osa-algus }

### 9.1 Esimene töövoog

Seni käivitasid kontrolle `tofu fmt`, `tofu validate` ja `plan` ise. Nüüd teeb seda GitHub iga push'i järel automaatselt.

Fail kaustas `.github/workflows` on **töövoog**. **Sündmus** (`on: push`) ütleb, millal töövoog käivitub. **Töö** (`jobs`) käivitub GitHubi masinas ehk **runneris**. **Sammud** (`steps`) on töö käsud järjest. Esimene töövoog on meelega lihtne ja sellel on üks töö, mis trükib nalja. Nii näed, et töövoog käivitub, enne kui hakkad sellele kontrolle lisama.

<figure markdown="span">
  ![Sündmus push käivitab töövoo k06-ci.yml. Töövoos on kolm tööd: nali, tofu ja skann. Igas töös on sammud: lilla on valmis action (uses), tumesinine on käsk (run). Tööd käivad järjest needs abil](assets/k06_j_gha_moisted.png)
  <figcaption>Joonis 6.13. Töövoog, mille selles osas ehitad, koos sündmuse, kolme töö ja nende sammudega (Talvik, 2026).</figcaption>
</figure>

??? example "Ülesanne: fail `.github/workflows/k06-ci.yml`"

    ```yaml title=".github/workflows/k06-ci.yml"
    name: K6 CI

    on:
      push:
        paths:
          - "k06-aws/**"
          - ".github/workflows/k06-ci.yml"

    jobs:
      nali:
        runs-on: ubuntu-latest
        steps:
          - name: Chuck Norris
            run: curl -sf https://api.chucknorris.io/jokes/random | jq -r .value
    ```

Töövoo fail peab olema repositooriumi juurkaustas `.github/workflows`, muidu GitHub seda ei leia. `nano` avab faili, kleebi sinna ülesande sisu. Push käivitab töövoo esimest korda.

```bash
mkdir -p .github/workflows
nano .github/workflows/k06-ci.yml
git add .github/workflows/k06-ci.yml
git commit -m "k06: töövoog"
git push -u origin k06-aws
```

??? success "Oodatav tulemus"

    GitHubis vahekaardil **Actions** on käivitus **K6 CI**, töö `nali` on roheline ja sammu logis on üks nali.

??? failure "Kui töö on punane"

    Ava vahekaardil **Actions** punane käivitus, selle seest punane töö ja punane samm. Veateade on logi viimastel ridadel. Loe see läbi ja käivita sama käsk control'is. Kui käsk ebaõnnestub ka seal, on viga failis ja töövoog tegi oma töö õigesti. Levinud veateated ja nende põhjused on [loengus](loeng.md#ebaonnestunud-toovoo-silumine).

### 9.2 Moodulite kontroll

Nali näitas, et töövoog käivitub. Nüüd saab töövoog teise töö, mis vaatab üle, kas sinu OpenTofu kood on vormistatud ja kas see on kehtiv.

Runner on iga kord tühi masin. Seepärast toob esimene samm `actions/checkout` sinna koodi ja teine `opentofu/setup-opentofu` paigaldab OpenTofu. `validate` ei vaja AWS-i, sest see kontrollib koodi ega küsi AWS-ilt midagi, nii et töövoog ei vaja ühtegi võtit. `needs` paneb töö ootama, kuni eelmine töö on valmis.

<figure markdown="span">
  ![Iga töö saab uue puhta virtuaalmasina ubuntu-latest. Töö nali kestab 4 sekundit, tofu 23 ja skann 27. needs paneb tööd järjekorda. Pärast tööd masin kustutatakse, nii et fail, mille üks töö lõi, teises töös ei ole](assets/k06_j_runner.png)
  <figcaption>Joonis 6.14. Iga töö käib eraldi puhtas runneris (Talvik, 2026).</figcaption>
</figure>

Töö `nali` jääb failis alles. Uus töö `tofu` läheb faili lõppu, töö `nali` alla, ja algab sama taandega nagu `nali`. Kui `nali` kustutada, ei käivitu töövoog üldse, sest `needs: nali` viitab tööle, mida enam ei ole.

??? example "Ülesanne: lisa `jobs:` alla töö `tofu`"

    ```yaml title=".github/workflows/k06-ci.yml"
      tofu:
        needs: nali
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v5
          - uses: opentofu/setup-opentofu@v1
          - name: Vorming
            run: tofu fmt -check -recursive k06-aws/moodulid
          - name: Validate
            run: |
              for m in k06-aws/moodulid/*/; do
                tofu -chdir=$m init -backend=false -input=false
                tofu -chdir=$m validate
              done
    ```

Iga push käivitab töövoo uuesti. Vaata GitHubis vahekaardilt **Actions**, et töö `tofu` on roheline.

??? failure "Kui käivituse nimi on faili tee ja töid ei ole"

    Kui vahekaardil **Actions** on käivituse nimeks `.github/workflows/k06-ci.yml` ja selle all pole ühtegi tööd, on töövoo fail vigane. Kõige sagedamini on töö `nali` failist kustutatud või on uue töö taane vale. Failis peab `jobs:` all olema kolm tööd samal taandel: `nali`, `tofu` ja hiljem `skann`.

```bash
git commit -am "k06: töövoog kontrollib mooduleid"
git push
```

Tee meelega viga. Lisa failis `moodulid/klaster/main.tf` reale `region` tühikuid, näiteks `region     =    "eu-north-1"`, ja tee push.

Enne push'i mõtle läbi, milline töö ebaõnnestub ja millise sammu juures.

??? success "Vastus"

    `nali` on roheline, `tofu` on punane sammu **Vorming** juures ja logis on failinimi. `Validate` jäi vahele. Paranda käsuga `tofu fmt -recursive k06-aws/moodulid`, siis commit ja push.

### 9.3 Turvaskänn

`fmt` ja `validate` kontrollivad, kas kood on korrektne. Kas see on ka turvaline, need ei kontrolli. **Checkov** on staatilise analüüsi tööriist. See loeb OpenTofu koodi ja võrdleb seda sadade reeglitega, näiteks kas ketas on krüpteeritud või kas port on maailmale avatud. Checkov AWS-i poole ei pöördu ja võtmeid ei vaja, sest see kontrollib ainult faile.

Iga reegel on kujul `CKV_AWS_<number>`. Iga leitud viga võib kas koodis parandada või põhjendusega erandiks märkida. Erand ilma põhjuseta peidab vea. Põhjusega erand on otsus, mida teine inimene saab üle vaadata.

<figure markdown="span">
  ![Push või pull request käivitab töövoo, töövoog käivitab skännerid: SonarQube, GitHub code scanning, Checkov, secret scanning ja Dependabot. Leid on muudatustaotluses faili ja rea juures ning kontroll on punane](assets/k06_j_skann.png)
  <figcaption>Joonis 6.15. Skännerid töövoos. Täna kasutad Checkovi (Talvik, 2026).</figcaption>
</figure>

Ka see töö läheb faili lõppu. Tööd `nali` ja `tofu` jäävad alles.

??? example "Ülesanne: lisa `jobs:` alla töö `skann`"

    ```yaml title=".github/workflows/k06-ci.yml"
      skann:
        needs: tofu
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v5
          - name: Paigalda Checkov
            run: pipx install checkov==3.4.3
          - name: Checkov
            run: checkov -d k06-aws --framework terraform --compact --quiet
    ```

Push käivitab töövoo nüüd kolme tööga. Oota, kuni kõik on läbi, ja ava töö `skann` logi.

```bash
git commit -am "k06: turvaskänn"
git push
```

??? success "Oodatav tulemus"

    `nali` ja `tofu` on rohelised, `skann` on punane. Logi lõpus on rida `Passed checks: 58, Failed checks: 33`. Iga vea juures on reegel, ressurss ja fail koos reanumbriga.

Logis on 33 viga, aga reegleid on ainult 13: sama reegel kordub iga masina juures. Kaks reeglit puudutavad masinaid ja nende parandus on lihtne:

- **CKV_AWS_8:** masina ketas ei ole krüpteeritud. Kui ketta koopia satub valedesse kätesse, on andmed loetavad.
- **CKV_AWS_79:** masina metaandmetele saab ligi ilma tokenita (IMDSv1). Metaandmetes on masina rolli ajutised võtmed. Kui veebirakenduses on viga, mis teeb päringuid rakenduse nimel, saab ründaja need võtmed kätte.

Ülejäänud 11 reeglit nõuavad HTTPS-i, logide bucket'it, WAF-i ja muid asju, mis laboris maksavad lisaraha või vajavad domeeni. Need lähevad erandiks koos põhjusega.

??? example "Ülesanne: lisa failis `moodulid/klaster/main.tf` mõlema `aws_instance` ressursi lõppu, enne `tags` plokki"

    ```hcl
      root_block_device {
        encrypted = true
      }

      metadata_options {
        http_tokens = "required"
      }
    ```

??? example "Ülesanne: fail `k06-aws/.checkov.yaml`"

    Iga erandi järel on kommentaarina põhjus. Kui oled mõne põhjusega teist meelt, paranda selle asemel kood.

    ```yaml title="k06-aws/.checkov.yaml"
    framework: terraform
    compact: true
    quiet: true
    skip-check:
      - CKV_AWS_23    # turvagrupi reeglite kirjeldus: nimed ütlevad sama
      - CKV_AWS_126   # detailne monitooring maksab lisaraha
      - CKV_AWS_135   # EBS-optimeeritud: t3 masinatel vaikimisi sees
      - CKV_AWS_2     # HTTPS: laboris pole domeeni ega sertifikaati
      - CKV_AWS_378   # sama: HTTP sihtgrupp
      - CKV_AWS_103   # TLS 1.2: HTTPS-i pole
      - CKV2_AWS_20   # HTTP → HTTPS suunamine: HTTPS-i pole
      - CKV_AWS_131   # vigaste päiste eemaldamine: laboris ei rakendata
      - CKV_AWS_91    # koormusjaoturi logid: S3 bucket maksaks lisaks
      - CKV_AWS_150   # kustutamiskaitse: labor kustutatakse iga kord
      - CKV2_AWS_28   # WAF maksab lisaraha
    ```

Töövoos asenda Checkovi käsu võtmed konfiguratsioonifailiga:

```yaml title=".github/workflows/k06-ci.yml"
          - name: Checkov
            run: checkov -d k06-aws --config-file k06-aws/.checkov.yaml
```

Vorminda kood, salvesta parandused ja erandite fail ning tee push. Töövoog kontrollib kõik uuesti.

```bash
tofu fmt -recursive k06-aws/moodulid
git add k06-aws/.checkov.yaml
git commit -am "k06: ketas krüpteeritud, IMDSv2, põhjendatud erandid"
git push
```

??? success "Oodatav tulemus"

    Kõik kolm tööd on rohelised. Töö `skann` logis on `Passed checks: 64, Failed checks: 0, Skipped checks: 0`. Kui tegid lisaülesande 1, on läbitud kontrolle rohkem.

??? question "Miks pole parandatud klastrit vaja uuesti luua?"

    Töövoog kontrollib koodi, mitte töötavat klastrit. Kood on nüüd parem ja järgmine `apply` loob masinad krüpteeritud ketastega. Töötav klaster kustutatakse osas 10.

### 9.4 Haru `main` ainult kontrollitud muudatustega

Seni sai igaüks, kellel on repositooriumi õigus, kirjutada haru `main` otse ja punane töövoog ei takistanud midagi. **Haru kaitse** (ruleset) lubab haru `main` muuta ainult **pull request**'i (PR) kaudu ja ainult siis, kui nõutud kontrollid on rohelised. Nii saab töövoost värav. Kui kontroll ebaõnnestub, ei saa muudatust ühendada.

??? example "Ülesanne: lisa repositooriumile reegel"

    GitHubis ava oma repositoorium, **Settings → Rules → Rulesets → New ruleset → New branch ruleset**:

    - **Ruleset name:** `main kaitse`;
    - **Enforcement status:** **Active**;
    - **Target branches → Add target → Include default branch**;
    - linnuke **Require a pull request before merging**, **Required approvals** jääb 0;
    - linnuke **Require status checks to pass**, **Add checks** alt lisa `tofu` ja `skann`;
    - **Create**.

    Juhend piltidega: [Creating rulesets for a repository](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository).

Ava PR harust `k06-aws` harusse `main`. GitHubis on pärast push'i kollane riba **Compare & pull request**. Teine võimalus on vahekaart **Pull requests → New pull request**, **base:** `main`, **compare:** `k06-aws`. Pealkiri võib olla `K6`, vajuta **Create pull request**. Ära veel ühenda, koristuse logi tuleb osas 10 samasse harusse.

??? success "Oodatav tulemus"

    PR-i lehe all on kontrollide loend, kus `tofu` ja `skann` on märgitud **Required**. Kui need on rohelised, on nupp **Merge pull request** aktiivne.

Tee meelega turvaviga. Kustuta failist `.checkov.yaml` rida `CKV_AWS_126` ja tee push.

Enne push'i mõtle läbi, mis juhtub PR-i lehel.

??? success "Vastus"

    `skann` läheb punaseks, PR-i lehel on **Merging is blocked** ja nõutud kontroll on punane. Lisa rida tagasi, tee commit ja push. PR läheb uuesti roheliseks.

## Osa 10 · Koristus ja esitamine

Praktikumi lõpus kustutad kõik, mis tänase päeva jooksul lõid, sest klaster kulutab krediiti iga tunni eest. Kõik, mille lõi kood, kustutab ka kood ühe käsuga.

OpenTofu teab aga ainult neid asju, mis on tema state'is. Kui oled vahepeal midagi käsitsi teinud, näiteks osas 3 masina käskudega või midagi konsoolis, siis seda OpenTofu ei tea ega kustuta. Seepärast käivitad lõpus kontrollskripti, mis vaatab üle kogu konto ja ütleb, kas midagi jäi alles.

Töö käib control'is kaustas `~/kursus`. Osa on tehtud, kui koristusskript lõpeb reaga `TULEMUS: tasulisi jääke pole`, üheksa kontrolli annavad `OK` ja töö on esitatud.
{ .osa-algus }

4. kohtumisel Proxmoxis oli unustatud masin väike mure, sest kooli serverid on juba ostetud ja masin võttis ainult serveri mälu ja kettaruumi. Pilves maksad iga masina, ketta ja koormusjaoturi eest iga tunni eest, mil see olemas on, ka siis, kui keegi seda ei kasuta. Free planil läheb see krediidist maha.

<figure markdown="span">
  ![Kaks rida. Käsitsi: loo konsoolis, kasuta, otsi üles ja kustuta ükshaaval, midagi jääb ununema. Koodiga: apply, kasuta, destroy, state on tühi ja kõik on läinud](assets/k06_t_elutsykkel.png)
  <figcaption>Joonis 6.16. Koristamine käsitsi ja koodiga (Talvik, 2026).</figcaption>
</figure>

??? note "Tabel 6.2. Mis maksab Stockholmis umbes tunnis"

    | Ressurss | Hind | Märkus |
    |---|---:|---|
    | t3.small masin | ~2,2 senti | klastris on neli |
    | avalik IPv4-aadress | 0,5 senti | iga masin eraldi |
    | koormusjaotur | ~2,5 senti | lisaks liikluse tasu |
    | NAT gateway | ~4,6 senti | täna seda pole |
    | **klaster kokku** | **~13 senti** | ööpäevas umbes 3,2 eurot |

    Täpse hinna annab [AWS Pricing Calculator](https://calculator.aws/).

### 10.1 Kustuta kõik

Koristus käib kolmes järjekorras tehtavas sammus.

Esiteks kustutab Terragrunt kõik, mis kood lõi. `run --all` käivitab käsu kõigis kaustades, mis on kausta `live` all, ja `destroy` kustutab need vastupidises järjekorras ehk kõigepealt klaster, siis see, millest klaster sõltub. Terragrunt küsib enne kustutamist kinnitust, vasta `y`.

```bash
cd ~/kursus/k06-aws/live
terragrunt run --all destroy
```

Teiseks kustutad võtme, mille lõid osas 3 käsitsi. Seda ei tea ükski state, nii et kood seda ei kustuta.

```bash
aws ec2 delete-key-pair --key-name control
```

Kolmandaks vaatab koristusskript üle kogu konto ja kirjutab tulemuse faili `k06-aws/logid/koristus.txt`. Seda faili kontrollib hiljem ka Classroom 50.

```bash
cd ~/kursus
bash cloud/aws-leftovers.sh -r eu-north-1 | tee k06-aws/logid/koristus.txt
```

??? success "Oodatav tulemus"

    `destroy` lõpeb reaga `Destroy complete! Resources: 29 destroyed.` ja skripti viimane rida on `TULEMUS: tasulisi jääke pole`.

    Rida `INFO S3 bucket k06-state-…` jääb alles, sest state'i bucket maksab vähem kui sent kuus. Kursuse lõpus kustuta see käsuga `aws s3 rb s3://k06-state-<konto number> --force`.

??? warning "Kui skript näitab `KULU` rida"

    Midagi jäi alles. Rida ütleb ressursi tüübi ja ID. Kõige sagedamini on see osa 3 masin. Kustuta see ja käivita skript uuesti.

### 10.2 Kontrolli oma tööd enne esitamist

Classroom 50 kontrollib sinu tööd üheksa testiga. Samad testid saad enne esitamist ise käivitada, nii et näed vead kohe, mitte alles hinde juures. Esimene käsk toob testide skripti uusima versiooni, sest sinu repositooriumis olev koopia ei tunne veel testi `skann`. Tsükkel käivitab testid järjest ja iga test trükib `OK` või `FAIL` koos põhjusega.

```bash
cd ~/kursus
curl -fsSL https://raw.githubusercontent.com/hkhk-tk/is1-starter/main/autograde/check.sh -o autograde/check.sh
for t in files secrets fmt validate terragrunt klaster ci skann logid
do
  bash autograde/check.sh k06 "$t"
done
```

??? success "Oodatav tulemus"

    Üheksa rida, igaüks algab sõnaga `OK`. Kui mõni rida algab sõnaga `FAIL`, ütleb see, mis puudu on ja millises osas seda tehti.

??? warning "Kui tuleb `FAIL: tundmatu kontroll: k06/skann`"

    Testide skript on vana. Käivita uuesti selle sammu käsk `curl` ja siis tsükkel.

### 10.3 Esita

Lõpuks läheb töö GitHubi. Esmalt salvestad koristuse logi ja töövoo faili harusse `k06-aws`. See harus olev muudatustaotlus (osa 9.4) saab uue commit'i ja töövoog kontrollib selle uuesti.

```bash
git add k06-aws .github/workflows/k06-ci.yml autograde/check.sh
git commit -m "k06: koristus tehtud"
git push
```

Ava GitHubis oma muudatustaotlus. Oota, kuni kontrollid `tofu` ja `skann` on rohelised, ja vajuta **Merge pull request → Confirm merge**. Nüüd on töö harus `main`.

Viimaseks too ühendatud `main` control'i ja pane sellele tag `k06`. Tag on märk, mille järgi Classroom 50 teab, et töö on esitatud.

```bash
git switch main
git pull
git tag k06
git push origin k06
```

??? success "Oodatav tulemus"

    Mõne minuti pärast on Classroom 50-s K6 tulemus ja laboritahvlil on rida K6 roheline.

## Lisaülesanded

??? example "1 · Töövoog logib AWS-i sisse ilma võtmeta"

    Tee kaust `live/alus` ja moodul `moodulid/alus`, mis loob GitHubi OIDC provideri ja rolli, mida saab kasutada ainult sinu repositoorium. Lisa `live/klaster/terragrunt.hcl`-i `dependencies { paths = ["../alus"] }`. Töövoos kasuta `aws-actions/configure-aws-credentials` koos `role-to-assume` ja `permissions: id-token: write`, siis `terragrunt plan`. Kontrolli, et töövoo logis on plaan ja repositooriumi saladustes pole ühtegi AWS-i võtit. Juhend: [GitHubi OIDC AWS-iga](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws). Automaatkontroll `check.sh k06 alus`.

??? example "2 · Teine keskkond samast moodulist"

    Tee `live/klaster-prod` sama mooduliga, aga teiste nimedega (lisa moodulisse muutuja `nimi` ja kasuta seda ressursside nimedes). `terragrunt run --all plan` näitab kahte klastrit. See on Terragrunti tugevus, sest uus keskkond on üks fail. Pärast proovi kustuta.

??? example "3 · Kiirem taastumine"

    Rikkekatses ebaõnnestus kolm kontrolli 30-st. Muuda koormusjaoturi tervisekontrolli (`healthy_threshold`, `unhealthy_threshold`, `interval`) nii, et aeg lüheneb. Mõõda sama tsükliga nagu osas 8.2. Dokumentatsioon: [target group health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html).

??? example "4 · Teade Discordi"

    Lisa töövoogu töö `teata`, mis käivitub ka siis, kui `tofu` kukub (`if: always()`), ja saadab tulemuse Discordi. Webhook'i aadress on repositooriumi saladus `DISCORD_WEBHOOK`.

??? example "5 · Argo CD toob muudatused klastrisse"

    Töövoog kontrollib koodi, aga klastrisse viis selle seni `terragrunt apply`. GitOpsi tööriist **Argo CD** töötab klastri sees, loeb manifeste Gitist ja viib klastri nendega kooskõlla. Siis ei vaja töövoog klastri võtmeid.

    - Paigalda klastrisse Argo CD kergem versioon ilma veebiliideseta, sest t3.small masinas on vähe mälu, vaata [Argo CD core](https://argo-cd.readthedocs.io/en/stable/operator-manual/core/). Käsud käivitad serveris Session Manageri kaudu nagu osas 7. Kergemas versioonis ei teki projekti `default` ise. Loo see `AppProject`'ina, muidu jääb rakendus olekusse `Unknown` ja tingimustes on `Application referencing project default which does not exist`.
    - Tee repositooriumi kaust `k06-aws/k8s` ühe lihtsa Deployment'iga, näiteks `nginx` kahe koopiaga namespace'is `gitops`.
    - Sinu repositoorium on privaatne. Tee GitHubis fine-grained token, mis näeb ainult seda repositooriumi ja mille õigus on **Contents: Read-only**. Lisa see Argo CD-le Secret'ina ([Repositories](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/#repositories)). Tokenit Giti ei pane.
    - Tee `Application`, mis jälgib kausta `k06-aws/k8s` harus `main`, ja lülita sisse `automated` koos `selfHeal: true`.

    Kontrolliks muuda Gitis koopiate arv kolmeks, ühenda PR ja vaata mõne minuti pärast `kubectl get deploy -n gitops`. Siis muuda klastris koopiate arvu käsitsi (`kubectl scale`) ja vaata minuti pärast, kas Argo CD pööras selle tagasi. Argo CD kasutab klastris umbes 200 MB mälu.

??? example "6 · Kodutöö: rikke kirjeldus"

    Kirjuta oma repositooriumi issue, millel on pealkirjad **Mis juhtus** (ajajoon Headlampi Events järgi), **Juurpõhjus** ja **Mis seda edaspidi ära hoiab**. Kirjuta nii, et sellest saaks aru ka keegi, kes tunnis ei olnud. Ettevõttes nimetatakse sellist kirjeldust postmortem'iks. Tähtaja näed Classroom 50-s.
