# Hardware Wiring & Pinout Guide (RP2350 ↔ 34-Pin Floppy)

**[English](#english) | [Italiano](#italiano)** | **[⬅️ Back to Main README](../README.md)**

---

<a name="english"></a>
## 🇬🇧 English

**FloppyDoctor & FloppyLab** uses a **component-less** hardware interface: no external PCB, buffer ICs, or pull-up resistor arrays are required. You only need **15 direct wire connections** (14 GPIO signals + 1 Ground) between any **Raspberry Pi RP2350** board (`REV ≥ 3`, e.g., Raspberry Pi Pico 2) and a standard 34-pin IDC floppy drive connector.

> ⚠️ **Important Note:** Before soldering, replace the `[GPIO_xx]` placeholders in the table below with the exact GPIO numbers defined in your firmware (`pins.h` / `main.cpp`).

### 1. 15-Wire Connection Table

| # | RP2350 Pin | Floppy 34-Pin | Signal Name | Direction | Function & Notes |
| :---: | :---: | :---: | :--- | :---: | :--- |
| **1** | `GND` | `Odd Pins (1–33)` | **GND** | Common | Common ground reference (connect to any odd pin, e.g., Pin 15 or 19) |
| **2** | `[GPIO_xx]` | `Pin 2` | **`/DCHG` / `/DENSEL`** | In / Out | Disk Change (Amiga / PC HD) or Density Select |
| **3** | `[GPIO_xx]` | `Pin 8` | **`/INDEX`** | Drive → RP2350 | Index hole pulse (once per revolution, ~200 ms @ 300 RPM) |
| **4** | `[GPIO_xx]` | `Pin 10` | **`/MOTEA` / `/DS0`** | RP2350 → Drive | Motor Enable A (PC) or Drive Select 0 (Amiga native / PC 5.25") |
| **5** | `[GPIO_xx]` | `Pin 12` | **`/DRVSB` / `/DS1`** | RP2350 → Drive | Drive Select B (Standard PC 3.5" drive select on straight cable) |
| **6** | `[GPIO_xx]` | `Pin 14` | **`/DRVSA` / `/DS0`** | RP2350 → Drive | Drive Select A (PC 5.25" or twisted-cable PC 3.5" drive) |
| **7** | `[GPIO_xx]` | `Pin 16` | **`/MOTEB` / `/MTR0`** | RP2350 → Drive | Motor Enable B (PC) or Motor Latch (Amiga native drive) |
| **8** | `[GPIO_xx]` | `Pin 18` | **`/DIR`** | RP2350 → Drive | Step Direction (`LOW` = Step In / towards track 79, `HIGH` = Step Out) |
| **9** | `[GPIO_xx]` | `Pin 20` | **`/STEP`** | RP2350 → Drive | Head Step pulse (3 ms for 3.5" drives, 8 ms for 5.25" drives) |
| **10** | `[GPIO_xx]` | `Pin 22` | **`/WDATA`** | RP2350 → Drive | Write Data flux transitions (open-drain output from RP2350) |
| **11** | `[GPIO_xx]` | `Pin 24` | **`/WGATE`** | RP2350 → Drive | Write Gate (`LOW` enables magnetic write head) |
| **12** | `[GPIO_xx]` | `Pin 26` | **`/TRK00`** | Drive → RP2350 | Track 0 sensor (`LOW` when head is positioned over cylinder 0) |
| **13** | `[GPIO_xx]` | `Pin 28` | **`/WPT`** | Drive → RP2350 | Write Protect sensor (`LOW` when disk write-protect tab is open) |
| **14** | `[GPIO_xx]` | `Pin 30` | **`/RDATA`** | Drive → RP2350 | Read Data raw flux pulses (sampled at 150 MHz / 6.67 ns) |
| **15** | `[GPIO_xx]` | `Pin 32` | **`/SIDE1`** | RP2350 → Drive | Side Select (`HIGH` = Side 0 / Bottom, `LOW` = Side 1 / Top) |
| *(Opt)* | `[GPIO_xx]` | `Pin 34` | **`/RDY`** | Drive → RP2350 | Drive Ready signal (used on native Amiga 3.5" drives) |

> 📸 *[Placeholder: Insert high-resolution wiring diagram / photo of the soldered RP2350 board here — e.g. `![RP2350 Wiring Diagram](images/wiring_diagram.png)`]*

---

### 2. Electrical & Cabling Notes
* **5V-Tolerant Inputs on RP2350:** The RP2350 features 5V-tolerant GPIO pads (when powered at 3.3V), allowing direct connection to standard 5V TTL open-collector floppy signals without external level shifters.
* **Internal Pull-Ups:** Floppy outputs (`/RDATA`, `/INDEX`, `/TRK00`, `/WPT`, `/RDY`, `/DCHG`) are open-collector; the firmware enables internal RP2350 pull-ups automatically.
* **Straight vs. Twisted Floppy Cable:**
  * Use a **straight (untwisted) 34-pin ribbon cable** whenever possible.
  * On a **straight cable**: standard PC 3.5" drives respond as **DS1 (Pin 12)**; native Amiga 3.5" and PC 5.25" drives respond as **DS0 (Pin 10 / Pin 14)**.
  * If using a **PC twisted cable** (pins 10–16 twisted before the end connector), drive select and motor lines are swapped accordingly.
* **Drive Power Supply:** Never power the floppy drive motor from the RP2350 `3V3` or `VBUS` pin! Always use a dedicated external **+5V** (and **+12V** for 5.25" or older 3.5" drives) power supply, sharing only the **GND** wire with the RP2350.

---
---

<a name="italiano"></a>
## 🇮🇹 Italiano

**FloppyDoctor & FloppyLab** utilizza un'interfaccia hardware **"component-less"**: non richiede alcun PCB esterno, integrati buffer o reti di resistenze di pull-up. Sono sufficienti **15 collegamenti diretti** (14 segnali GPIO + 1 Massa) tra una qualsiasi scheda **Raspberry Pi RP2350** (`REV ≥ 3`, es. Raspberry Pi Pico 2) e un connettore floppy standard IDC a 34 pin.

> ⚠️ **Nota Importante:** Prima di saldare, sostituisci i segnaposto `[GPIO_xx]` nella tabella sottostante con i numeri esatti dei GPIO configurati nel tuo firmware (`pins.h` / `main.cpp`).

### 1. Tabella dei 15 Collegamenti

| # | Pin RP2350 | Pin Floppy 34-Pin | Nome Segnale | Direzione | Funzione e Note |
| :---: | :---: | :---: | :--- | :---: | :--- |
| **1** | `GND` | `Pin Dispari (1–33)` | **GND** | Comune | Massa comune (collegare a qualsiasi pin dispari, es. Pin 15 o 19) |
| **2** | `[GPIO_xx]` | `Pin 2` | **`/DCHG` / `/DENSEL`** | In / Out | Disk Change (Amiga / PC HD) o Density Select |
| **3** | `[GPIO_xx]` | `Pin 8` | **`/INDEX`** | Drive → RP2350 | Impulso foro indice (1 per giro, ~200 ms @ 300 RPM) |
| **4** | `[GPIO_xx]` | `Pin 10` | **`/MOTEA` / `/DS0`** | RP2350 → Drive | Motor Enable A (PC) o Drive Select 0 (Amiga nativo / PC 5.25") |
| **5** | `[GPIO_xx]` | `Pin 12` | **`/DRVSB` / `/DS1`** | RP2350 → Drive | Drive Select B (Selezione standard drive PC 3.5" su cavo diritto) |
| **6** | `[GPIO_xx]` | `Pin 14` | **`/DRVSA` / `/DS0`** | RP2350 → Drive | Drive Select A (Drive PC 5.25" o drive PC 3.5" su cavo twistato) |
| **7** | `[GPIO_xx]` | `Pin 16` | **`/MOTEB` / `/MTR0`** | RP2350 → Drive | Motor Enable B (PC) o Latch Motore (drive Amiga nativo) |
| **8** | `[GPIO_xx]` | `Pin 18` | **`/DIR`** | RP2350 → Drive | Direzione Step (`LOW` = verso traccia 79, `HIGH` = verso traccia 0) |
| **9** | `[GPIO_xx]` | `Pin 20` | **`/STEP`** | RP2350 → Drive | Impulso spostamento testina (3 ms per drive 3.5", 8 ms per 5.25") |
| **10** | `[GPIO_xx]` | `Pin 22` | **`/WDATA`** | RP2350 → Drive | Impulsi magnetici di scrittura (uscita open-drain da RP2350) |
| **11** | `[GPIO_xx]` | `Pin 24` | **`/WGATE`** | RP2350 → Drive | Write Gate (`LOW` abilita la testina di scrittura) |
| **12** | `[GPIO_xx]` | `Pin 26` | **`/TRK00`** | Drive → RP2350 | Sensore Traccia 0 (`LOW` quando la testina è sul cilindro 0) |
| **13** | `[GPIO_xx]` | `Pin 28` | **`/WPT`** | Drive → RP2350 | Sensore Write Protect (`LOW` se la linguetta di protezione è aperta) |
| **14** | `[GPIO_xx]` | `Pin 30` | **`/RDATA`** | Drive → RP2350 | Impulsi grezzi di lettura (campionati a 150 MHz / 6.67 ns) |
| **15** | `[GPIO_xx]` | `Pin 32` | **`/SIDE1`** | RP2350 → Drive | Selezione Testina (`HIGH` = Lato 0 / Inferiore, `LOW` = Lato 1 / Superiore) |
| *(Opz)* | `[GPIO_xx]` | `Pin 34` | **`/RDY`** | Drive → RP2350 | Segnale Drive Ready (utilizzato sui drive Amiga 3.5" nativi) |

> 📸 *[Segnaposto: Inserisci qui lo schema elettrico / foto delle saldature sulla scheda RP2350 — es. `![Schema Cablaggio RP2350](images/wiring_diagram.png)`]*

---

### 2. Note Elettriche e di Cablaggio
* **Ingressi 5V-Tolerant su RP2350:** L'RP2350 dispone di GPIO tolleranti ai 5V (quando alimentato a 3.3V), permettendo il collegamento diretto ai segnali TTL 5V open-collector dei drive floppy senza traslatori di livello esterni.
* **Pull-Up Interni:** Le uscite del drive (`/RDATA`, `/INDEX`, `/TRK00`, `/WPT`, `/RDY`, `/DCHG`) sono open-collector; il firmware attiva automaticamente i resistori di pull-up interni dell'RP2350.
* **Cavo Floppy Diritto vs. Twistato:**
  * Utilizza preferibilmente un **cavo flat a 34 poli diritto (non twistato)**.
  * Su **cavo diritto**: i normali drive PC 3.5" rispondono su **DS1 (Pin 12)**; i drive Amiga nativi e PC 5.25" rispondono su **DS0 (Pin 10 / Pin 14)**.
  * Se usi un **cavo PC con twist** (fili 10–16 incrociati prima del connettore finale), i segnali di selezione drive e motore risultano invertiti.
* **Alimentazione del Drive:** Non alimentare mai il motore del floppy drive tramite i pin `3V3` o `VBUS` dell'RP2350! Usa sempre un alimentatore esterno dedicato a **+5V** (e **+12V** per drive da 5.25" o 3.5" datati), collegando in comune con l'RP2350 **esclusivamente il cavo GND**.
