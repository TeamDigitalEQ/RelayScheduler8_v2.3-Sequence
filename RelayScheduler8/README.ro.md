<div align="center">

# Relay Scheduler 8

**Temporizator inteligent cu 8 relee, interfață web proprie, telecomandă IR, Home Assistant și Alexa.**
Funcționează local, în WiFi-ul de acasă. Fără cloud, fără aplicație, fără abonament.

![Versiune](https://img.shields.io/badge/firmware-v2.3-4d83ff)
![Platformă](https://img.shields.io/badge/platform%C4%83-ESP8266%20·%20Wemos%20D1%20mini-1fc99a)
![Limbi](https://img.shields.io/badge/interfa%C8%9B%C4%83-8%20limbi-b784ff)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-MQTT%20discovery-41bdf5)
![Alexa](https://img.shields.io/badge/Alexa-local-00caff)

[English](README.md) · **Română**

<img src="images/product/product-1.jpg" alt="Relay Scheduler 8" width="720">

[**Comandă PCB-ul pe JLCPCB**]({{JLCPCB_LINK}}) · [**Descarcă firmware-ul**](firmware/) · [**Manual de utilizare (EN)**](docs/user-manual.md)

</div>

---

## 🆕 Ce e nou în v2.3

| | |
|---|---|
| 🔀 **Secvență de pornire / oprire** | Releele comută unul după altul, cu pauză (0–3600 s), ca sarcinile mari să nu pornească toate deodată |
| 🎯 **Ordine liberă a pașilor** | 8 pași: atingi un pas și alegi releul 1–8 într-o fereastră mică. Sens 1 → 8 sau 8 → 1, separat la pornire și la oprire |
| 📅 **Programul secvenței** | Până la 8 intervale săptămânale: secvența pornește la ora de pornire și se oprește la ora de oprire |
| 🎛️ **Panou** | *Secvență pornire*, *Secvență oprire*, *Stop* și progresul pas cu pas |
| 📺 **Telecomandă IR** | 13 butoane: s-au adăugat *Secvență pornire* și *Secvență oprire* |
| 🏠 **Home Assistant** | Comutator *Sequence*, senzor *Sequence progress*, butoanele *Sequence stop*, *All on* și *All off* |
| 🗣️ **Alexa** | Dispozitiv opțional *Sequence*: „Alexa, turn on Sequence” |
| ♻️ **Actualizare simplă** | Se instalează prin WiFi; setările, butoanele IR și licența se păstrează |

Lista completă: [CHANGELOG.md](CHANGELOG.md)

---

## Ce face

Relay Scheduler 8 pornește și oprește până la **opt consumatori** (lumini, pompe, încălzitoare, ventilatoare, electrovalve
de irigat, echipamente de acvariu...) la orele alese de tine. Totul se configurează dintr-o pagină web modernă, de pe
telefon, tabletă sau PC. Dispozitivul lucrează singur, chiar și fără internet.

<table>
<tr>
<td width="50%"><img src="images/screenshots/02-dashboard.png" alt="Panou"></td>
<td width="50%"><img src="images/screenshots/18-sequence.png" alt="Secvență de pornire"></td>
</tr>
<tr>
<td align="center"><b>Panou</b>: ceas, următorul eveniment, programul zilei, ieșiri</td>
<td align="center"><b>Secvență</b>: releele comută unul după altul</td>
</tr>
</table>

## Pe scurt

| | |
|---|---|
| ⏱️ **Program săptămânal** | Până la **24 de intervale pornit/oprit pe releu**, fiecare cu zilele lui. Intervalele pot trece de miezul nopții (22:00 → 02:00) |
| 🔀 **Secvență de pornire / oprire** *(nou în v2.3)* | Releele comută **unul după altul**, cu pauză reglabilă, ca sarcinile mari să nu pornească toate deodată. Ordine liberă a pașilor, sens **1 → 8** sau **8 → 1**, program propriu |
| 📱 **Interfață web** | Merge în orice browser, pe telefon sau PC. 8 limbi, 18 teme de culoare, fundaluri animate. Nimic de instalat |
| 🎛️ **Comandă manuală** | Atingi o ieșire, *Pornește tot*, *Oprește tot*, *Secvență pornire*, *Secvență oprire*. O comandă manuală rămâne până la următoarea comutare din program |
| 📺 **Orice telecomandă IR** | Înveți orice telecomandă de TV/LED: 13 butoane (fiecare releu, toate pornite/oprite, program pornit/oprit, secvență pornire/oprire) |
| 🏠 **Home Assistant** | MQTT cu descoperire automată: releele, programul, secvența și butoanele *Pornește tot / Oprește tot* apar singure |
| 🗣️ **Amazon Alexa** | Emulare Hue locală, fără cont sau skill: „Alexa, turn on *Garden*”, „Alexa, turn on *Sequence*” |
| 🕒 **Ceas precis** | Ora de pe internet (NTP) cu fus orar și oră de vară, sau ora browserului când nu e internet |
| 🔒 **Acces securizat** | Autentificare cu parolă (SHA-256 cu salt), schimbarea obligatorie a parolei la prima folosire, blocare după încercări greșite |
| 🌐 **Acces de la distanță** | Port suplimentar și nume DNS opționale, pentru acces de pe date mobile |
| ♻️ **Actualizări prin WiFi** | Firmware-ul nou se instalează din pagina web. Setările, programul și licența se păstrează |
| 🛡️ **Pornire sigură** | După o pană de curent toate releele pornesc OPRITE, apoi urmează programul imediat ce ora este cunoscută |

## Secvența (nou în v2.3)

Opt încălzitoare sau pompe pornite deodată pot declanșa siguranța. **Secvența** le pornește pe rând.

* **8 pași**, fiecare cu releul ales de tine: atingi pasul și alegi releul 1–8 într-o fereastră mică.
* **Sens** 1 → 8 sau 8 → 1, separat pentru pornire și oprire (implicit: ultimul pornit e primul oprit).
* **Pauză** între relee de la 0 la 3600 s, separat pentru pornire și oprire.
* **O pornești** din panou, telecomanda IR, Home Assistant, Alexa sau din **programul ei săptămânal**.
* Un releu care este deja în starea dorită este sărit fără așteptare.

<table>
<tr>
<td width="62%"><img src="images/screenshots/19-sequence-step-picker.png" alt="Alegerea releului pentru un pas"></td>
<td width="38%"><img src="images/screenshots/mobile-sequence.png" alt="Secvența pe telefon"></td>
</tr>
</table>

## Cum îl obții

### 1. Placa

<table>
<tr>
<td width="50%"><img src="images/pcb/pcb-top.jpg" alt="PCB fața de sus"></td>
<td width="50%"><img src="images/pcb/pcb-assembled.jpg" alt="PCB asamblat"></td>
</tr>
</table>

PCB-ul se poate comanda gata făcut de la JLCPCB:

> ### 👉 [Comandă PCB-ul Relay Scheduler 8 pe JLCPCB]({{JLCPCB_LINK}})

Detalii, lista de componente și note de asamblare: [hardware/](hardware/README.md).

Se poate construi și din module standard: un **Wemos D1 mini**, o **placă cu 8 relee de 5 V (activă pe LOW)** și un
**receptor IR VS1838B**. Vezi [Conectare](docs/user-manual.md#wiring).

### 2. Firmware-ul

Descarcă ultimul fișier `.bin` din [firmware/](firmware/) sau de pe pagina [Releases](../../releases) și scrie-l cu
programul gratuit Espressif Flash Download Tool (Windows) sau cu `esptool`. Pașii: [firmware/README.md](firmware/README.md).
Actualizările următoare se instalează prin WiFi, din pagina web.

### 3. Prima pornire

1. Alimentează dispozitivul. Deschide propria rețea WiFi **`RelayScheduler-XXXXXX`**, parola **`relay12345`**.
2. Conectează-te la ea și deschide **http://192.168.4.1**. Autentifică-te cu **`admin` / `admin`** și alege o parolă nouă.
3. Deschide **Rețea**, caută rețelele, alege WiFi-ul tău și apasă **Salvează și repornește**.
4. De acum dispozitivul este la **http://relayscheduler.local** (sau la adresa dată de router).

## Capturi de ecran

| Relee și program | Rețea, Home Assistant, Alexa |
|---|---|
| ![Relee](images/screenshots/03-relays.png) | ![Rețea](images/screenshots/04-network.png) |
| **Telecomandă IR** | **Setări** |
| ![Telecomandă IR](images/screenshots/06-settings-ir-remote.png) | ![Setări](images/screenshots/05-settings-general.png) |
| **Informații dispozitiv și actualizare** | **Schema de conectare, inclusă în dispozitiv** |
| ![Dispozitiv](images/screenshots/08-settings-device.png) | ![Conectare](images/screenshots/07-settings-wiring.png) |

**Pe telefon**

| Panou | Relee | Secvență |
|---|---|---|
| ![Panou](images/screenshots/mobile-dashboard.png) | ![Relee](images/screenshots/mobile-relays.png) | ![Secvență](images/screenshots/mobile-sequence.png) |

## Date tehnice

| | |
|---|---|
| Controler | ESP8266 (Wemos D1 mini), 4 MB flash |
| Ieșiri | 8 relee, semnale logice 3,3 V, active pe LOW |
| Program | 24 de intervale pe releu, rezoluție un minut, zile pe interval; programul secvenței are 8 intervale |
| IR | Receptor 38 kHz (VS1838B / TSOP), 13 butoane învățabile, NEC, Sony, RC5, RC6, Samsung, LG și altele |
| Rețea | WiFi 2,4 GHz, DHCP sau IP fix, punct de acces de rezervă, `relayscheduler.local` |
| Integrări | MQTT 3.1.1 cu descoperire Home Assistant, Alexa (emulare Hue, local) |
| Interfață | Pagina web este stocată în dispozitiv, merge fără internet, 8 limbi |
| Alimentare | 5 V, 2 A sau mai mult (inclusiv bobinele releelor) |

## Licență și preț

Firmware-ul funcționează **gratuit 30 de zile** (timp de funcționare). După aceea este nevoie de o licență unică de
**10 EUR** pe dispozitiv. Trimite **ID-ul hardware** (afișat în *Setări → Licență*, și ca cod QR) la
**[contact@digital250v.eu](mailto:contact@digital250v.eu)** și primești cheia de activare.
Cheia este permanentă și legată de acel dispozitiv. Temele de culoare se deblochează pe dispozitivele activate.

Termenii completi: [LICENSE.md](LICENSE.md).

## Siguranță

Releele comută adesea **tensiunea rețelei (230 V)**. Conectarea pe partea consumatorilor trebuie făcută de o persoană
calificată, cu alimentarea deconectată. Dispozitivul nu este un echipament de siguranță: nu îl folosi pentru susținerea
vieții, protecție la incendiu, alarme sau funcții de urgență.

## Documentație

* 📘 [Manual de utilizare](docs/user-manual.md) (engleză): conectare, interfață web, secvență, telecomandă IR, Home Assistant, Alexa, probleme
* 💾 [Firmware și programare](firmware/README.md)
* 🔧 [Hardware și PCB](hardware/README.md)
* 📝 [Istoric versiuni](CHANGELOG.md)

## Contact

**Team DigitalEQ** · [contact@digital250v.eu](mailto:contact@digital250v.eu)

Relay Scheduler este un proiect independent. Amazon, Alexa și Echo sunt mărci Amazon.com, Inc. Philips și Hue sunt mărci
Signify. Home Assistant este marca deținătorilor săi. Numele sunt folosite doar pentru a descrie compatibilitatea.
