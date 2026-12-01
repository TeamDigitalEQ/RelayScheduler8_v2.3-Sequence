# Hardware

**English** · [Română](#română)

## Relay Scheduler 8 PCB

<table>
<tr>
<td colspan="2"><img src="../images/pcb/pcb-top.jpg" alt="PCB top and bottom side"></td>
</tr>
<tr>
<td colspan="2" align="center">Top and bottom side</td>
</tr>
<tr>
<td width="50%"><img src="../images/pcb/pcb-assembled.jpg" alt="Assembled PCB"></td>
<td width="50%"><img src="../images/product/product-installed.jpg" alt="Installed device"></td>
</tr>
<tr>
<td align="center">Assembled board</td>
<td align="center">Installed</td>
</tr>
</table>

### Order

> ### 👉 [Order the PCB on JLCPCB](https://jlcpcb.com/)

1. Download the PCB file [`schedule_relay_PCB1_20261117_223607.zip_Y4`](schedule_relay_PCB1_20261117_223607.zip_Y4).
2. Open [jlcpcb.com](https://jlcpcb.com/), press **Order now** and upload the file (**Add gerber file**).
3. Choose the quantity, check the options and order.

### Board data

| | |
|---|---|
| Controller | Wemos D1 mini (ESP8266, 4 MB flash) |
| Relays | 8 × {{RELAY_TYPE}}, {{RELAY_RATING}} |
| Relay drive | active LOW |
| IR receiver | VS1838B (38 kHz) on D4 |
| Supply | {{SUPPLY_INPUT}} |
| Board size | {{PCB_SIZE}} |
| Layers / thickness | {{PCB_LAYERS}} |
| Load terminals | {{TERMINALS}} |

### PCB file

📦 [**`schedule_relay_PCB1_20261117_223607.zip_Y4`**](schedule_relay_PCB1_20261117_223607.zip_Y4)

Open the link and press **Download raw file** (the download icon at the top right).

### Pin assignment

| Function | D1 mini pin | GPIO |
|----------|:-----------:|:----:|
| Relay 1 | D1 | 5 |
| Relay 2 | D2 | 4 |
| Relay 3 | D5 | 14 |
| Relay 4 | D6 | 12 |
| Relay 5 | D7 | 13 |
| Relay 6 | D0 | 16 |
| Relay 7 | D3 | 0 |
| Relay 8 | RX | 3 |
| IR receiver, data | D4 | 2 |

These pins keep a safe level while the module starts, so **the relays do not click at power-up**.

![Pin usage on the Wemos D1 mini](../images/wiring/wemos_d1_mini_pinout_relay_scheduler.png)

---

## Build it from modules (DIY)

Without the PCB, the same firmware runs on standard modules.

| Qty | Part | Notes |
|----:|------|-------|
| 1 | Wemos D1 mini (ESP8266, 4 MB flash) | LOLIN / WEMOS D1 mini or a compatible clone |
| 1 | 8-channel relay board, 5 V, optocoupler inputs, **active LOW** | The most common type |
| 1 | IR receiver, 3.3 V compatible, 38 kHz | VS1838B, TSOP38238, TSOP4838 or similar |
| 1 | Any infrared remote | TV, DVD or LED remotes all work |
| 1 | 5 V power supply, 2 A or more | Eight relay coils can draw more than 0.5 A |

<table>
<tr>
<td width="60%"><img src="../images/wiring/8-relay-board.png" alt="8-channel relay board"></td>
<td width="40%"><img src="../images/wiring/ir-receiver-vs1838b.png" alt="VS1838B IR receiver"></td>
</tr>
</table>

![Wiring diagram](../images/wiring/wiring.svg)

* **Relay board power.** Remove the jumper between *VCC* and *JD-VCC*. *VCC* to the **3V3** pin of the D1 mini (optocoupler
  inputs only), *JD-VCC* to the **5 V supply** (relay coils). Connect all grounds together.
* **Relay signals.** IN1 to IN8 to D1, D2, D5, D6, D7, D0, D3 and RX, in this order.
* **IR receiver.** Data to **D4**, supply to **3V3**, ground to **G**. The pin order differs between modules: check yours.
* **USB flashing.** Disconnect the relay board for the first USB flash (relays 7 and 8 may click). Later updates go over WiFi.

> **Mains voltage is dangerous.** Wiring on the load side of the relays must be done by a qualified person with the supply
> disconnected. Use relays, wires and fuses rated for the load.

---

## Română

* **Comanda PCB-ului:** descarci fișierul [`schedule_relay_PCB1_20261117_223607.zip_Y4`](schedule_relay_PCB1_20261117_223607.zip_Y4), intri pe [jlcpcb.com](https://jlcpcb.com/), apeși **Order now**, încarci fișierul (**Add gerber file**), alegi cantitatea și comanzi.
  fabricație; alegi cantitatea și comanzi.
* Fișierul PCB: [`schedule_relay_PCB1_20261117_223607.zip_Y4`](schedule_relay_PCB1_20261117_223607.zip_Y4). Îl deschizi și apeși **Download raw file** (iconița de descărcare, sus în dreapta).
* **Varianta din module:** Wemos D1 mini + placă cu 8 relee de 5 V **activă pe LOW** + receptor IR VS1838B + sursă de 5 V,
  minimum 2 A. Conexiunile sunt în tabelul și schema de mai sus.
* Scoate jumperul VCC/JD-VCC de pe placa de relee: VCC la **3V3**, JD-VCC la **5 V**, toate masele împreună.
* La prima programare prin USB deconectează placa de relee.
* **Tensiunea rețelei este periculoasă.** Conectarea consumatorilor se face de o persoană calificată, cu alimentarea oprită.
