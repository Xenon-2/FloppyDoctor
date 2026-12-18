# Hardware Wiring & Pinout Guide (RP2350 ↔ 34-Pin Floppy)

**[English](#english) | [Italiano](#italiano)** | **[⬅️ Back to Main README](../README.md)**

---

<a name="english"></a>
## 🇬🇧 English

**FloppyDoctor & FloppyLab** uses a **component-less** hardware interface: no external PCB, buffer ICs, or pull-up resistor arrays are required. You only need **15 direct GPIO signal wires + 1 Ground connection** between any **Raspberry Pi RP2350** board (`REV ≥ 3`, e.g., Raspberry Pi Pico 2) and a standard 34-pin IDC floppy drive connector.

Notice how cleanly the GPIOs map sequentially from **`GP14` down to `GP0`** directly across the even pins (`Pin 2` to `Pin 34`) of the floppy IDC header!

### 1. Definitive RP2350 ↔ 34-Pin Floppy Pinout Table

| # | RP2350 GPIO | Pico 2 Physical Pin | Floppy 34-Pin | Firmware Define | Direction | Function & Notes |
| :---: | :---: | :---: | :---: | :--- | :---: | :--- |
| **1** | `GP14` | Pin 19 | `IDC Pin 2` | `DENSITY_PIN` | Output | Density Select / Disk Change (`/DENSEL` / `/DCHG`) |
| **2** | `GP13` | Pin 17 | `IDC Pin 8` | `INDEX_PIN` | Input | Index hole pulse (1 pulse per revolution, ~200 ms @ 300 RPM) |
| **3** | `GP12` | Pin 16 | `IDC Pin 10` | `MOTOR_A_PIN` | Output | Motor Enable A (PC) / Drive Select 0 (Amiga native / PC 5.25") |
| **4** | `GP11` | Pin 15 | `IDC Pin 12` | `SELECT_B_PIN` | Output | Drive Select B (`DS1` — standard PC 3.5" drive on straight cable) |
| **5** | `GP10` | Pin 14 | `IDC Pin 14` | `SELECT_A_PIN` | Output | Drive Select A (`DS0` — PC 5.25" or twisted-cable PC 3.5" drive) |
| **6** | `GP9` | Pin 12 | `IDC Pin 16` | `MOTOR_B_PIN` | Output | Motor Enable B (PC) / Motor Latch (`MTR0` on native Amiga drives) |
| **7** | `GP8` | Pin 11 | `IDC Pin 18` | `DIR_PIN` | Output | Head Step Direction (`LOW` = Step In / track 79, `HIGH` = Step Out) |
| **8** | `GP7` | Pin 10 | `IDC Pin 20` | `STEP_PIN` | Output | Head Step Pulse (`3 ms` for 3.5" drives, `8 ms` for 5.25" drives) |
| **9** | `GP6` | Pin 9 | `IDC Pin 22` | `WRDATA_PIN` | Output | Write Data magnetic flux transitions |
| **10** | `GP5` | Pin 7 | `IDC Pin 24` | `WRGATE_PIN` | Output | Write Gate (`LOW` enables magnetic write head) |
| **11** | `GP4` | Pin 6 | `IDC Pin 26` | `TRK0_PIN` | Input | Track 0 sensor (`LOW` when head is over cylinder 0) |
| **12** | `GP3` | Pin 5 | `IDC Pin 28` | `PROT_PIN` | Input | Write Protect sensor (`LOW` when write-protect tab is open) |
| **13** | `GP2` | Pin 4 | `IDC Pin 30` | `READ_PIN` | Input | Read Data raw magnetic flux pulses (sampled @ 150 MHz / 6.67 ns) |
| **14** | `GP1` | Pin 2 | `IDC Pin 32` | `SIDE_PIN` | Output | Side / Head Select (`HIGH` = Side 0 / Bottom, `LOW` = Side 1 / Top) |
| **15** | `GP0` | Pin 1 | `IDC Pin 34` | `READY_PIN` | Input | Drive Ready signal (`/RDY`, used on native Amiga 3.5" drives) |
| **GND** | `GND` | Pin 3 / 8 / 13 / 18 | `Odd Pins (1–33)` | `COMMON_GND` | Common | Common Ground reference (connect to any odd IDC pin, e.g., Pin 15 or 19) |

> 📸 *[Placeholder: Insert high-resolution wiring diagram / photo of the soldered RP2350 board here — e.g. `![RP2350 Wiring Diagram](images/wiring_diagram.png)`]*

---

### 2. Electrical & Cabling Guidelines
* **5V-Tolerant Inputs on RP2350:** The RP2350 features 5V-tolerant GPIO pads (when powered at 3.3V), allowing direct connection to standard 5V TTL open-collector floppy signals without external level shifters.
* **Internal Pull-Ups:** Floppy outputs (`GP13`, `GP4`, `GP3`, `GP2`, `GP0`) are open-collector; the firmware enables internal RP2350 pull-ups automatically.
* **Straight vs. Twisted Floppy Cable:**
  * Use a **straight (untwisted) 34-pin ribbon cable** whenever possible.
  * On a **straight cable**: standard PC 3.5" drives respond on **`GP11` (`IDC Pin 12` / DS1)**; native Amiga 3.5" and PC 5.25" drives respond on **`GP12` / `GP10` (`IDC Pin 10` / `IDC Pin 14` / DS0)**.
  * If using a **PC twisted cable** (pins 10–16 twisted before the end connector), drive select and motor lines are swapped accordingly.
* **External Drive Power Supply:** Never power the floppy drive motor from the RP2350 `3V3` or `VBUS` pin! Always use a dedicated external **+5V** (and **+12V** for 5.25" or older 3.5" drives) power supply, sharing only the **GND** wire with the RP2350.

---
---

<a name="italiano"></a>
## 🇮🇹 Italiano

**FloppyDoctor & FloppyLab** utilizza un'interfaccia hardware **"component-less"**: non richiede alcun PCB esterno, integrati buffer o reti di resistenze di pull-up. Sono sufficienti **15 collegamenti GPIO diretti + 1 filo di Massa (GND)** tra una qualsiasi scheda **Raspberry Pi RP2350** (`REV ≥ 3`, es. Raspberry Pi Pico 2) e un connettore floppy standard IDC a 34 pin.

La mappatura segue un ordine lineare da **`GP14` a scendere fino a `GP0`** direttamente sui pin pari (`IDC Pin 2` → `IDC Pin 34`) del connettore floppy, rendendo la saldatura estremamente ordinata e priva di incroci.

### 1. Tabella Definitiva dei Collegamenti RP2350 ↔ Floppy 34-Pin

| # | GPIO RP2350 | Pin Fisico Pico 2 | Pin Floppy 34-Pin | Define Firmware | Direzione | Funzione e Note |
| :---: | :---: | :---: | :---: | :--- | :---: | :--- |
| **1** | `GP14` | Pin 19 | `IDC Pin 2` | `DENSITY_PIN` | Output | Density Select / Disk Change (`/DENSEL` / `/DCHG`) |
| **2** | `GP13` | Pin 17 | `IDC Pin 8` | `INDEX_PIN` | Input | Impulso foro indice (1 impulso per giro, ~200 ms @ 300 RPM) |
| **3** | `GP12` | Pin 16 | `IDC Pin 10` | `MOTOR_A_PIN` | Output | Motor Enable A (PC) / Drive Select 0 (Amiga nativo / PC 5.25") |
| **4** | `GP11` | Pin 15 | `IDC Pin 12` | `SELECT_B_PIN` | Output | Drive Select B (`DS1` — selezione standard drive PC 3.5" su cavo diritto) |
| **5** | `GP10` | Pin 14 | `IDC Pin 14` | `SELECT_A_PIN` | Output | Drive Select A (`DS0` — drive PC 5.25" o drive PC 3.5" su cavo twistato) |
| **6** | `GP9` | Pin 12 | `IDC Pin 16` | `MOTOR_B_PIN` | Output | Motor Enable B (PC) / Latch Motore (`MTR0` su drive Amiga nativi) |
| **7** | `GP8` | Pin 11 | `IDC Pin 18` | `DIR_PIN` | Output | Direzione Step testina (`LOW` = verso traccia 79, `HIGH` = verso traccia 0) |
| **8** | `GP7` | Pin 10 | `IDC Pin 20` | `STEP_PIN` | Output | Impulso spostamento testina (`3 ms` per drive 3.5", `8 ms` per 5.25") |
| **9** | `GP6` | Pin 9 | `IDC Pin 22` | `WRDATA_PIN` | Output | Impulsi magnetici di scrittura (`/WDATA`) |
| **10** | `GP5` | Pin 7 | `IDC Pin 24` | `WRGATE_PIN` | Output | Write Gate (`LOW` abilita la testina di scrittura) |
| **11** | `GP4` | Pin 6 | `IDC Pin 26` | `TRK0_PIN` | Input | Sensore Traccia 0 (`LOW` quando la testina è sul cilindro 0) |
| **12** | `GP3` | Pin 5 | `IDC Pin 28` | `PROT_PIN` | Input | Sensore Write Protect (`LOW` se la linguetta di protezione è aperta) |
| **13** | `GP2` | Pin 4 | `IDC Pin 30` | `READ_PIN` | Input | Impulsi grezzi di lettura (`/RDATA`, campionati @ 150 MHz / 6.67 ns) |
| **14** | `GP1` | Pin 2 | `IDC Pin 32` | `SIDE_PIN` | Output | Selezione Testina (`HIGH` = Lato 0 / Inferiore, `LOW` = Lato 1 / Superiore) |
| **15** | `GP0` | Pin 1 | `IDC Pin 34` | `READY_PIN` | Input | Segnale Drive Ready (`/RDY`, usato sui drive Amiga 3.5" nativi) |
| **GND** | `GND` | Pin 3 / 8 / 13 / 18 | `Pin Dispari (1–33)` | `COMMON_GND` | Comune | Massa comune (collegare a qualsiasi pin IDC dispari, es. Pin 15 o 19) |

> 📸 *[Segnaposto: Inserisci qui lo schema elettrico / foto delle saldature sulla scheda RP2350 — es. `![Schema Cablaggio RP2350](images/wiring_diagram.png)`]*

---

### 2. Note Elettriche e di Cablaggio
* **Ingressi 5V-Tolerant su RP2350:** L'RP2350 dispone di GPIO tolleranti ai 5V (quando alimentato a 3.3V), permettendo il collegamento diretto ai segnali TTL 5V open-collector dei drive floppy senza traslatori di livello esterni.
* **Pull-Up Interni:** Le uscite del drive (`GP13`, `GP4`, `GP3`, `GP2`, `GP0`) sono open-collector; il firmware attiva automaticamente i resistori di pull-up interni dell'RP2350.
* **Cavo Floppy Diritto vs. Twistato:**
  * Utilizza preferibilmente un **cavo flat a 34 poli diritto (non twistato)**.
  * Su **cavo diritto**: i normali drive PC 3.5" rispondono su **`GP11` (`IDC Pin 12` / DS1)**; i drive Amiga nativi e PC 5.25" rispondono su **`GP12` / `GP10` (`IDC Pin 10` / `IDC Pin 14` / DS0)**.
  * Se usi un **cavo PC con twist** (fili 10–16 incrociati prima del connettore finale), i segnali di selezione drive e motore risultano invertiti.
* **Alimentazione Esterna del Drive:** Non alimentare mai il motore del floppy drive tramite i pin `3V3` o `VBUS` dell'RP2350! Usa sempre un alimentatore esterno dedicato a **+5V** (e **+12V** per drive da 5.25" o 3.5" datati), collegando in comune con l'RP2350 **esclusivamente il cavo GND**.
