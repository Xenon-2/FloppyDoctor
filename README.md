> **Disclaimer & Trademark Notice:** FloppyDoctor & FloppyLab is a completely independent project. It is **not affiliated with, endorsed by, or connected to** KryoFlux (Software Preservation Society), SuperCard Pro (Jim Drew), Greaseweazle (Keir Fraser), HxC Floppy Emulator (Jean-François Del Nero), or WinUAE. All firmware and software components are written **100% from scratch** based solely on publicly available protocol specifications and documentation for interoperability and preservation purposes. All product names, file extensions, and trademarks belong to their respective owners.
>
> **Avviso di Indipendenza e Marchi:** FloppyDoctor & FloppyLab è un progetto completamente indipendente e **non è affiliato, approvato o collegato** a KryoFlux (Software Preservation Society), SuperCard Pro, Greaseweazle, HxC Floppy Emulator o WinUAE. Tutto il codice firmware e software è stato scritto **interamente da zero** facendo esclusivo riferimento alle specifiche dei protocolli pubblicate sul web, ai soli fini di interoperabilità e preservazione. Tutti i nomi di prodotti e i marchi citati appartengono ai rispettivi proprietari.


Documents:
- 👉 **[Read the Technical Deep-Dive: .UFF Format, Batch Conversion & 10-Generation Regeneration Benchmarks](docs/ARCHITECTURE_AND_TESTS.md)**
- 👉 **[Hardware Wiring & Pinout Guide (RP2350 ↔ 34-Pin Floppy)](docs/WIRING_PINOUT.md)**

# FloppyDoctor & FloppyLab (RP2350 Edition)

**[English](#english) | [Italiano](#italiano)**

---

<a name="english"></a>
## 🇬🇧 English

**FloppyDoctor & FloppyLab** is a deterministic, hardware-accurate magnetic flux preservation, diagnostics, and disk restoration suite powered by the **Raspberry Pi RP2350** (Pico 2 @ 150 MHz, 6.67 ns timing resolution).

Designed with a **component-less** hardware architecture (just 15 direct solder connections between any RP2350 board and a standard 34-pin floppy edge connector), it combines a surgical visual flux microscope (**FloppyLab**) with a lossless, RPM-normalized archival engine (**FloppyDoctor** and the **Universal Flux Format `.UFF`**).

### ✨ Key Features
* **Component-Less RP2350 Controller:** Works with any RP2350 board (REV ≥ 3). No external level shifters or complex PCBs required—just 15 GPIO wires.
* **150 MHz Flux Acquisition & Regeneration:** 6.67 ns hardware sampling resolution with zero-drift closed-ring RPM normalization.
* **Universal Flux Format (`.UFF`):** Ultra-compact, format-agnostic container with Dual-Layer CRC32 integrity, supporting MFM, FM, Apple/C64 GCR, and complex copy protections (Rob Northen Copylock, Long Tracks, Weak/Fuzzy Bits).
* **FloppyLab Visual Microscope:** Real-time oscilloscope/histogram (50 ns bins), interactive Polar Disk Map, scatter plot zoom, and scoped track regeneration.
* **Broad Ecosystem Compatibility:**
  * Supports PC 3.5" (DD/HD), PC 5.25", and native Amiga 3.5" drives.
  * Batch conversion & normalization from/to `.SCP`, KryoFlux `.RAW`, `.IPF`, `.HFE`, and `.WOZ`.
  * **Greaseweazle Emulation (`MODE:GW`):** Compatible with `gw info`, `gw read`, `gw write`, `gw erase`, and Ferrite.
  * **WinUAE Integration:** Native `FloppyBridge` DLL for direct, zero-latency boot from physical floppy disks (including protected originals).

### 🛠️ How It Works (Test First, Activate Later)
You can build the hardware, test your floppy drives, and verify everything **for free** before requesting a permanent activation:

1. **Build the Hardware:** Wire the 15 GPIOs from your RP2350 board to the floppy drive connector following the pinout guide in `/docs`.
2. **Run the Free Tester (`provisioner.uf2`):** Put your RP2350 in `BOOTSEL` mode, drag-and-drop `provisioner.uf2`, and launch **FloppyDoctor Tester** on Windows.
3. **Verify & Generate Request (`.fdreq`):** Test your drive's read/write capabilities and RPM stability. Once verified, click to generate your encrypted hardware request file: `FloppyDoctor_<ChipID>.fdreq` (80 hex characters).
4. **Permanent Activation (`.lic`):**
   * Send your `FloppyDoctor_<ChipID>.fdreq` file via email to **[INSERT YOUR EMAIL]** to request a permanent device activation (minimum one-time contribution: **€30** via PayPal Goods & Services or SEPA bank transfer).
   * You will receive your unique `FloppyDoctor_<ChipID>.lic` file (1104 hex characters), cryptographically bound to your RP2350 Chip ID.
   * Follow the 2-step OTP sealing procedure in the Tester app (Step 1: Debug Disable `0x5A5A`; Step 2: ECDSA Slot 0 + AES-256 Hard Lock) and flash `floppydoctor_release.uf2`.
   * Once activated, **all future firmware and software updates are free forever** for that device.

### ⚠️ Disclaimer & License ("AS-IS")
The software, firmware, and hardware wiring instructions are provided **"AS-IS"**, without warranty of any kind, express or implied, including but not limited to fitness for a particular purpose or compatibility with specific vintage drives. 

The user independently builds the hardware and validates its operation using the free `FloppyDoctor Tester` (`provisioner.uf2`) prior to requesting activation. The one-time contribution unlocks permanent execution of the encrypted firmware on the single certified RP2350 chip and includes future software updates, with **no obligation of individual technical support or custom maintenance**.

---

<a name="italiano"></a>
## 🇮🇹 Italiano

**FloppyDoctor & FloppyLab** è una suite deterministica per la preservazione del flusso magnetico, la diagnostica meccanica/elettrica e il ripristino di floppy disk, basata su microcontrollore **Raspberry Pi RP2350** (Pico 2 @ 150 MHz, risoluzione 6.67 ns).

Progettato con un'architettura hardware **"component-less"** (sono sufficienti 15 saldature dirette tra una qualsiasi scheda RP2350 e un connettore floppy standard a 34 pin), unisce un microscopio visivo dei flussi magnetici (**FloppyLab**) a un motore di archiviazione lossless normalizzato sugli RPM (**FloppyDoctor** e il formato **Universal Flux Format `.UFF`**).

### ✨ Caratteristiche Principali
* **Controller RP2350 "Component-Less":** Compatibile con qualsiasi scheda RP2350 (REV ≥ 3). Nessun PCB complesso o componente esterno richiesto: bastano 15 collegamenti GPIO.
* **Acquisizione e Rigenerazione a 150 MHz:** Risoluzione temporale di 6.67 ns con normalizzazione ad anello chiuso della velocità di rotazione (eliminazione di drift e jitter).
* **Universal Flux Format (`.UFF`):** Contenitore ultra-compatto e indipendente dal formato con doppio livello di verifica CRC32. Supporta MFM, FM, GCR (Apple/C64) e protezioni anticopia complesse (Rob Northen Copylock, Long Tracks, Weak/Fuzzy Bits).
* **Microscopio Visivo FloppyLab:** Istogramma/oscilloscopio in tempo reale (bin da 50 ns), mappa polare interattiva delle tracce, zoom sugli impulsi e rigenerazione mirata.
* **Ampia Compatibilità:**
  * Supporta drive PC 3.5" (DD/HD), PC 5.25" e drive nativi Amiga 3.5".
  * Conversione batch e normalizzazione da/verso `.SCP`, KryoFlux `.RAW`, `.IPF`, `.HFE` e `.WOZ`.
  * **Emulazione Greaseweazle (`MODE:GW`):** Compatibile con `gw info`, `gw read`, `gw write`, `gw erase` e Ferrite.
  * **Integrazione WinUAE:** DLL nativa `FloppyBridge` per l'avvio diretto da floppy fisico (inclusi titoli originali protetti) senza errori di latenza USB.

### 🛠️ Come Funziona (Prima Provi, Poi Attivi)
Puoi costruire l'hardware, testare i tuoi drive e verificare il corretto funzionamento **gratuitamente** prima di richiedere l'attivazione permanente:

1. **Costruisci l'Hardware:** Collega i 15 GPIO della tua scheda RP2350 al connettore floppy seguendo lo schema nella cartella `/docs`.
2. **Avvia il Tester Gratuito (`provisioner.uf2`):** Collega l'RP2350 in modalità `BOOTSEL`, copia il file `provisioner.uf2` e avvia **FloppyDoctor Tester** su Windows.
3. **Verifica e Genera la Richiesta (`.fdreq`):** Esegui i test di lettura/scrittura e stabilità RPM sul tuo drive. Una volta superato il test, genera il file di richiesta cifrato `FloppyDoctor_<ChipID>.fdreq` (80 caratteri hex).
4. **Attivazione Permanente (`.lic`):**
   * Invia il file `FloppyDoctor_<ChipID>.fdreq` via email a **[INSERISCI LA TUA EMAIL]** per richiedere l'attivazione permanente (contributo minimo una tantum: **30 €** tramite PayPal Beni e Servizi o bonifico SEPA).
   * Riceverai il file `FloppyDoctor_<ChipID>.lic` (1104 caratteri hex), vincolato crittograficamente al singolo Chip ID del tuo RP2350.
   * Completa la procedura di sigillatura OTP in 2 step nell'app Tester (Step 1: chiusura debug `0x5A5A`; Step 2: scrittura chiavi ECDSA Slot 0 + AES-256 e Hard Lock) e carica `floppydoctor_release.uf2`.
   * Una volta attivato, **tutti gli aggiornamenti futuri del firmware e del software saranno gratuiti** per quel dispositivo.

### ⚠️ Clausola di Esclusione di Responsabilità ("AS-IS")
Il software, il firmware e le istruzioni di cablaggio sono forniti **"così come sono" ("AS-IS")**, senza alcuna garanzia esplicita o implicita di funzionamento o idoneità a scopi specifici.

L'utente assembla autonomamente l'hardware e ne verifica il corretto funzionamento tramite il tool gratuito `FloppyDoctor Tester` (`provisioner.uf2`) prima di richiedere l'attivazione. Il contributo una tantum sblocca l'esecuzione permanente del firmware cifrato sul singolo chip RP2350 certificato e include gli eventuali aggiornamenti futuri, **senza alcun obbligo di assistenza tecnica individuale o manutenzione personalizzata**.


