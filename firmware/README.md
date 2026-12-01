# Firmware

**English** · [Română](#română)

| File | Version | Board | Notes |
|------|---------|-------|-------|
| [**`esp8266.esp8266.d1_mini_v2.3.bin`**](https://github.com/TeamDigitalEQ/RelayScheduler8_v2.3-Sequence/blob/main/esp8266.esp8266.d1_mini_v2.3.bin) | **2.3** | Wemos D1 mini, 4 MB | Switch-on / switch-off sequence, Home Assistant buttons, Alexa sequence device |

Open the file link and press **Download raw file** (the download icon at the top right).
The same file is also attached to the release on the [Releases](../../../releases) page.

---

## Which way to install?

| Situation | Method |
|-----------|--------|
| **New board**, never programmed, or a board with other firmware | [USB: Espressif Flash Download Tool](#usb-espressif-flash-download-tool-windows) or [USB: esptool](#usb-esptool-windows-macos-linux) |
| **Device already running Relay Scheduler** | [Update over WiFi](#update-over-wifi) from the web page. Settings, schedule, IR buttons and licence are kept |

> **Before any USB flashing, disconnect the relay board** (or its supply) from the D1 mini. Relays 7 and 8 sit on D3 and
> RX, which the USB programming uses, so they may click.

---

## USB: Espressif Flash Download Tool (Windows)

Download: <https://dl.espressif.com/public/flash_download_tool.zip>
([user guide](https://docs.espressif.com/projects/esp-test-tools/en/latest/esp32/production_stage/tools/flash_download_tool.html)).
You also need a USB **data** cable (not charge-only) and, if no COM port appears, the CH340 USB driver.

1. Unzip the tool and start the `.exe`.
2. Choose **ChipType: ESP8266**, **WorkMode: Develop**, **LoadMode: UART**, then **OK**.
3. Connect the D1 mini. In the **SPIDownload** tab choose its **COM** port (see *Device Manager*) and **BAUD 115200**
   (460800 or 921600 only if the transfer stays stable).
4. Press **ERASE** and wait for **FINISH**.
   *This deletes everything stored in the device (settings, schedule, IR buttons, licence record). The activation key of
   a licensed device stays valid and is simply entered again.*
5. In the first line of *Download Path Config* tick the box, choose the `.bin` file and type the address **`0x0`**.
6. *SPI Flash Config*: leave the defaults. If the fields can be edited: **SPI SPEED 40 MHz**, **SPI MODE DIO**,
   flash size **32 Mbit (4 MB)**. Tick **DoNotChgBin** if shown.
7. Press **START** and wait for **FINISH**.
8. Unplug and plug the USB cable again (or press **RST**). The device starts and opens its WiFi.
9. Reconnect the relay board.

## USB: esptool (Windows, macOS, Linux)

With Python installed:

```bash
pip install esptool
esptool --chip esp8266 --port COM5 erase_flash
esptool --chip esp8266 --port COM5 --baud 460800 write_flash 0x0 esp8266.esp8266.d1_mini_v2.3.bin
```

Replace `COM5` with your port (`/dev/ttyUSB0` on Linux, `/dev/cu.usbserial-…` on macOS). If the transfer fails, use `--baud 115200`.
On older esptool versions the commands are written `esptool.py`, `erase_flash`, `write_flash`.

## Update over WiFi

1. Sign in to the device and open **Settings → Device → Firmware**.
2. Choose the new `.bin` file and press **Install update**.
3. When the upload is finished the device restarts by itself.

* Updates are accepted only after the default password has been changed.
* Settings, schedule, learned IR buttons and the licence are kept.
* All relays are switched off during the update and follow the schedule again after the restart.

## After installing

The device opens the WiFi **`RelayScheduler-XXXXXX`** (password **`relay12345`**). Connect, open **http://192.168.4.1**,
sign in with **`admin` / `admin`** and follow the [first start](../docs/user-manual.md#first-start).

## Problems

| Problem | What to do |
|---------|------------|
| No COM port | Use a USB data cable, try another USB port, install the CH340 driver |
| The tool cannot connect | Close other programs that use the port (serial monitors), lower BAUD to 115200, disconnect the relay board. Still nothing: hold **D3** to **GND**, press **RST**, release, then START |
| The device does not start after flashing | Erase first, write only the `.bin` at `0x0`, power the board again. If it still does not start, try SPI MODE **DOUT** |
| Update over WiFi does not start | Change the default password first. Use [`esp8266.esp8266.d1_mini_v2.3.bin`](https://github.com/TeamDigitalEQ/RelayScheduler8_v2.3-Sequence/blob/main/esp8266.esp8266.d1_mini_v2.3.bin) |

---

## Română

| Situație | Metodă |
|----------|--------|
| **Fișierul** | [`esp8266.esp8266.d1_mini_v2.3.bin`](https://github.com/TeamDigitalEQ/RelayScheduler8_v2.3-Sequence/blob/main/esp8266.esp8266.d1_mini_v2.3.bin): îl deschizi și apeși **Download raw file** |
| **Placă nouă** sau cu alt firmware | Prin USB, cu **Espressif Flash Download Tool** sau **esptool** (pașii de mai sus) |
| **Dispozitiv care rulează deja Relay Scheduler** | **Setări → Dispozitiv → Firmware**, alegi fișierul `.bin`, **Instalează actualizarea**. Setările, programul, butoanele IR și licența se păstrează |

Pe scurt, cu Flash Download Tool:

1. **Deconectează placa de relee** de la D1 mini.
2. ChipType **ESP8266**, WorkMode **Develop**, LoadMode **UART** → OK.
3. Alegi portul **COM**, BAUD **115200**, apeși **ERASE** și aștepți **FINISH**.
4. Bifezi prima linie, alegi fișierul `.bin`, adresa **`0x0`**, apeși **START** până la **FINISH**.
5. Scoți și reintroduci cablul USB. Dispozitivul deschide rețeaua **`RelayScheduler-XXXXXX`**, parola **`relay12345`**.
6. Deschizi **http://192.168.4.1**, utilizator **`admin`**, parola **`admin`**, apoi alegi o parolă nouă.

