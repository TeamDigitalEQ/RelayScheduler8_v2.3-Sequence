<div align="center">

# Relay Scheduler 8

**Smart 8-channel relay timer with a built-in web interface, infrared remote, Home Assistant and Alexa.**
Runs locally in your home WiFi. No cloud, no app, no subscription.

![Version](https://img.shields.io/badge/firmware-v2.3-4d83ff)
![Platform](https://img.shields.io/badge/platform-ESP8266%20·%20Wemos%20D1%20mini-1fc99a)
![Languages](https://img.shields.io/badge/interface-8%20languages-b784ff)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-MQTT%20discovery-41bdf5)
![Alexa](https://img.shields.io/badge/Alexa-local-00caff)

**English** · [Română](README.ro.md)

<img src="images/product/product-1.jpg" alt="Relay Scheduler 8" width="720">

[**Order the PCB on JLCPCB**]({{JLCPCB_LINK}}) · [**Download the firmware**](firmware/) · [**User manual**](docs/user-manual.md)

</div>

---

## 🆕 What's new in v2.3

| | |
|---|---|
| 🔀 **Switch-on / switch-off sequence** | Relays switch one after the other with a pause (0–3600 s), so big loads never start at the same moment |
| 🎯 **Free step order** | 8 steps, tap a step and pick relay 1–8 in a small window. Direction 1 → 8 or 8 → 1, separately for on and off |
| 📅 **Sequence schedule** | Up to 8 weekly periods: the sequence switches on at the on time and off at the off time |
| 🎛️ **Dashboard** | *Sequence on*, *Sequence off*, *Stop* and live progress, step by step |
| 📺 **IR remote** | 13 buttons: *Sequence on* and *Sequence off* added |
| 🏠 **Home Assistant** | New *Sequence* switch, *Sequence progress* sensor, *Sequence stop*, *All on* and *All off* buttons |
| 🗣️ **Alexa** | Optional *Sequence* device: "Alexa, turn on Sequence" |
| ♻️ **Easy update** | Install over WiFi; all settings, IR buttons and the licence are kept |

Full list: [CHANGELOG.md](CHANGELOG.md)

---

## What it does

Relay Scheduler 8 switches up to **eight loads** (lights, pumps, heaters, fans, irrigation valves, aquarium equipment...)
on and off at the times you choose. You set everything up from a modern web page on your phone, tablet or PC.
The device keeps working on its own, even when the internet is down.

<table>
<tr>
<td width="50%"><img src="images/screenshots/02-dashboard.png" alt="Dashboard"></td>
<td width="50%"><img src="images/screenshots/18-sequence.png" alt="Switch-on sequence"></td>
</tr>
<tr>
<td align="center"><b>Dashboard</b>: clock, next event, today's timeline, outputs</td>
<td align="center"><b>Sequence</b>: relays switch one after the other</td>
</tr>
</table>

## Highlights

| | |
|---|---|
| ⏱️ **Weekly scheduler** | Up to **24 on/off periods per relay**, each with its own weekdays. Periods can run past midnight (22:00 → 02:00) |
| 🔀 **Switch-on / switch-off sequence** *(new in v2.3)* | The relays switch **one after the other** with an adjustable pause, so big loads never start at the same moment. Free order of the steps, direction **1 → 8** or **8 → 1**, its own schedule |
| 📱 **Web interface** | Works in any browser, phone or PC. 8 languages, 18 colour themes, animated backgrounds. Nothing to install |
| 🎛️ **Manual control** | Tap an output, *All on*, *All off*, *Sequence on*, *Sequence off*. A manual change lasts until the next scheduled change |
| 📺 **Any IR remote** | Teach any TV/LED remote: 13 buttons (each relay, all on/off, schedule on/off, sequence on/off) |
| 🏠 **Home Assistant** | MQTT with automatic discovery: relays, schedule, sequence, *All on / All off* buttons appear by themselves |
| 🗣️ **Amazon Alexa** | Local Hue emulation, no account or skill: "Alexa, turn on *Garden*", "Alexa, turn on *Sequence*" |
| 🕒 **Accurate clock** | Internet time (NTP) with time zone and daylight saving, or the time of your browser when offline |
| 🔒 **Secure access** | Password login (salted SHA-256), forced password change on first use, lock-out after failed attempts |
| 🌐 **Remote access** | Optional extra port and DNS name for access from mobile data |
| ♻️ **Updates over WiFi** | New firmware is installed from the web page. Settings, schedule and licence are kept |
| 🛡️ **Safe start** | All relays start OFF after a power cut, then follow the schedule as soon as the clock is known |

## The sequence (new in v2.3)

Switching eight heaters or pumps at once can trip a breaker. The **sequence** starts them one by one.

* **8 steps**, each step a relay of your choice: tap a step and pick relay 1 to 8 in a small window.
* **Direction** 1 → 8 or 8 → 1, chosen separately for switching on and off (default: the last relay on is the first off).
* **Pause** between relays from 0 to 3600 s, separately for on and off.
* **Start it** from the dashboard, the IR remote, Home Assistant, Alexa or its **own weekly schedule**.
* A relay that is already in the wanted state is skipped without waiting.

<table>
<tr>
<td width="62%"><img src="images/screenshots/19-sequence-step-picker.png" alt="Choosing the relay of a step"></td>
<td width="38%"><img src="images/screenshots/mobile-sequence.png" alt="Sequence on a phone"></td>
</tr>
</table>

## Get one

### 1. The board

<table>
<tr>
<td width="50%"><img src="images/pcb/pcb-top.jpg" alt="PCB top side"></td>
<td width="50%"><img src="images/pcb/pcb-assembled.jpg" alt="Assembled PCB"></td>
</tr>
</table>

The PCB can be ordered ready-made from JLCPCB:

> ### 👉 [Order the Relay Scheduler 8 PCB on JLCPCB]({{JLCPCB_LINK}})

Details, parts list and assembly notes: [hardware/](hardware/README.md).

You can also build it from standard modules: a **Wemos D1 mini**, an **8-channel 5 V relay board (active LOW)** and a
**VS1838B IR receiver**. See [Wiring](docs/user-manual.md#wiring).

### 2. The firmware

Download the latest `.bin` from [firmware/](firmware/) or from the [Releases](../../releases) page and write it with the
free Espressif Flash Download Tool (Windows) or `esptool`. Step-by-step instructions: [firmware/README.md](firmware/README.md).
Later updates are installed over WiFi from the web page.

### 3. First start

1. Power the device. It opens its own WiFi **`RelayScheduler-XXXXXX`**, password **`relay12345`**.
2. Connect to it and open **http://192.168.4.1**. Sign in with **`admin` / `admin`** and choose a new password.
3. Open **Network**, scan, choose your WiFi and press **Save and restart**.
4. From now on the device is at **http://relayscheduler.local** (or the address your router gives it).

## Screenshots

| Relays and schedule | Network, Home Assistant, Alexa |
|---|---|
| ![Relays](images/screenshots/03-relays.png) | ![Network](images/screenshots/04-network.png) |
| **IR remote** | **Settings** |
| ![IR remote](images/screenshots/06-settings-ir-remote.png) | ![Settings](images/screenshots/05-settings-general.png) |
| **Device information and update** | **Wiring, built into the device** |
| ![Device](images/screenshots/08-settings-device.png) | ![Wiring](images/screenshots/07-settings-wiring.png) |

**On a phone**

| Dashboard | Relays | Sequence |
|---|---|---|
| ![Mobile dashboard](images/screenshots/mobile-dashboard.png) | ![Mobile relays](images/screenshots/mobile-relays.png) | ![Mobile sequence](images/screenshots/mobile-sequence.png) |

## Technical data

| | |
|---|---|
| Controller | ESP8266 (Wemos D1 mini), 4 MB flash |
| Outputs | 8 relays, 3.3 V logic signals, active LOW |
| Scheduler | 24 periods per relay, minute resolution, weekdays per period; sequence schedule with 8 periods |
| IR | 38 kHz receiver (VS1838B / TSOP), 13 learnable buttons, NEC, Sony, RC5, RC6, Samsung, LG and others |
| Network | WiFi 2.4 GHz, DHCP or fixed IP, fallback access point, `relayscheduler.local` |
| Integrations | MQTT 3.1.1 with Home Assistant discovery, Alexa (Hue emulation, local) |
| Interface | Web page stored in the device, works without internet, 8 languages |
| Power | 5 V, 2 A or more (relay coils included) |

## Licence and price

The firmware runs **free for 30 days** (operating time). After that a one-time licence of **10 EUR** per device is
needed. Send the **hardware ID** (shown in *Settings → Licence*, also as a QR code) to
**[contact@digital250v.eu](mailto:contact@digital250v.eu)** and you receive your activation key.
The key is permanent and bound to that device. Colour themes are unlocked on activated devices.

Full terms: [LICENSE.md](LICENSE.md).

## Safety

Relays often switch **mains voltage**. Wiring on the load side must be done by a qualified person with the supply
disconnected. This device is not a safety device: do not use it for life support, fire protection, alarms or emergency
functions. More in the [user manual](docs/user-manual.md#safety).

## Documentation

* 📘 [User manual](docs/user-manual.md): wiring, web interface, sequence, IR remote, Home Assistant, Alexa, troubleshooting
* 💾 [Firmware and flashing](firmware/README.md)
* 🔧 [Hardware and PCB](hardware/README.md)
* 📝 [Changelog](CHANGELOG.md)

## Contact

**Team DigitalEQ** · [contact@digital250v.eu](mailto:contact@digital250v.eu)

Relay Scheduler is an independent project. Amazon, Alexa and Echo are trademarks of Amazon.com, Inc. Philips and Hue are
trademarks of Signify. Home Assistant is a trademark of its owners. The names are used only to describe compatibility.
