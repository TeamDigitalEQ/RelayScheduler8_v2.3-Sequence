# Ce mai trebuie completat înainte de publicare

Folderul de publicat pe GitHub este `RelayScheduler8/`. Fișierul acesta nu se urcă.

## 1. Firmware v2.3
* Exportă binarul v2.3 și copiază-l în `RelayScheduler8/firmware/` cu numele exact:
  `RelayScheduler8_v2.3_d1mini_4MB.bin`
* Calculează SHA-256 (Windows, în folderul cu fișierul):
  `certutil -hashfile RelayScheduler8_v2.3_d1mini_4MB.bin SHA256`
  și înlocuiește `{{SHA256_V23}}` în `firmware/README.md`.

## 2. Poze (înlocuiești fișierele, același nume)
| Fișier | Ce pui |
|---|---|
| `images/product/product-1.jpg` | Poza principală a produsului (apare sus în README) |
| `images/product/product-2.jpg` | A doua poză a produsului (rezervă) |
| `images/product/product-installed.jpg` | Produsul montat / în funcțiune |
| `images/pcb/pcb-top.jpg` | PCB fața de sus |
| `images/pcb/pcb-bottom.jpg` | PCB fața de jos |
| `images/pcb/pcb-assembled.jpg` | PCB cu componentele montate |

Recomandat: JPG, lățime 1200–1600 px, sub 500 KB fiecare. Dacă vrei alt nume sau PNG, schimbă și linkul în README.

## 3. Link JLCPCB
Caută `{{JLCPCB_LINK}}` și înlocuiește cu linkul tău (apare în `README.md`, `README.ro.md`, `hardware/README.md`).

## 4. Datele plăcii (`hardware/README.md`)
`{{RELAY_TYPE}}`, `{{RELAY_RATING}}`, `{{SUPPLY_INPUT}}`, `{{PCB_SIZE}}`, `{{PCB_LAYERS}}`, `{{TERMINALS}}`
(ex.: SRD-05VDC-SL-C, 10 A / 250 V AC; 5 V DC prin bornă; 100 × 80 mm; 2 straturi, 1,6 mm; borne cu șurub 5 mm).
Gerber în `hardware/gerber/`, BOM și CPL în `hardware/bom/` (opțional, dacă le publici).

## 5. Verifică LICENSE.md
Este scris după termenii din pagina dispozitivului (30 de zile, 10 EUR, cheie legată de MAC). Citește-l și ajustează.

## 6. Urcare pe GitHub
1. github.com → **New repository** → nume `RelayScheduler8`, Public, fără README (îl ai deja).
2. **uploading an existing file** → tragi tot conținutul folderului `RelayScheduler8/` → **Commit changes**.
3. **Releases → Draft a new release** → tag `v2.3` → atașezi `RelayScheduler8_v2.3_d1mini_4MB.bin` → textul din `CHANGELOG.md` → **Publish**.
4. În pagina repo-ului, la **About** (rotița): descriere scurtă + topics: `esp8266`, `wemos-d1-mini`, `relay`, `timer`, `home-assistant`, `alexa`, `mqtt`, `ir-remote`.
