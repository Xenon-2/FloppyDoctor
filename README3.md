> **Disclaimer & Trademark Notice:** FloppyDoctor is a completely independent project. It is **not affiliated with, endorsed by, or connected to** KryoFlux (Software Preservation Society), SuperCard Pro (Jim Drew), Greaseweazle (Keir Fraser), HxC Floppy Emulator (Jean-François Del Nero), or WinUAE. All firmware and software components are written **100% from scratch** based solely on publicly available protocol specifications and documentation for interoperability and preservation purposes. KryoFlux support is strictly limited to importing standard `.raw` stream files. All product names, file extensions, and trademarks belong to their respective owners.
>
> **Avviso di Indipendenza e Marchi:** FloppyDoctor è un progetto completamente indipendente e **non è affiliato, approvato o collegato** a KryoFlux (Software Preservation Society), SuperCard Pro, Greaseweazle, HxC Floppy Emulator o WinUAE. Tutto il codice firmware e software è stato scritto **interamente da zero** facendo esclusivo riferimento alle specifiche dei protocolli pubblicate sul web, ai soli fini di interoperabilità e preservazione. Il supporto a KryoFlux è strettamente limitato all'importazione dei file stream standard `.raw`. Tutti i nomi di prodotti e i marchi citati appartengono ai rispettivi proprietari.


Documents:
- 👉 **[Read the Technical Deep-Dive: .UFF Format, Batch Conversion & 10-Generation Regeneration Benchmarks](docs/ARCHITECTURE_AND_TESTS.md)**
- 👉 **[Hardware Wiring & Pinout Guide (RP2350 ↔ 34-Pin Floppy)](docs/WIRING_PINOUT.md)**

# FloppyDoctor (RP2350 Edition)

**[English](#english) | [Italiano](#italiano)**

---

<a name="english"></a>
## 🇬🇧 English

**FloppyDoctor** is a deterministic, hardware-accurate magnetic flux preservation, diagnostics, and disk restoration suite powered by the **Raspberry Pi RP2350** (Pico 2 @ 150 MHz, 6.67 ns timing resolution).

Designed with a **component-less** hardware architecture (just 15 direct solder connections between any RP2350 board and a standard 34-pin floppy edge connector), it combines a surgical visual flux microscope (**FloppyLab**) with a **lossless, RPM-normalized archival engine** (**FloppyDoctor** and the **Universal Flux Format `.UFF`**) that operates as a **deterministic magnetic signal repeater**.

### ✨ Key Features
* **Component-Less RP2350 Controller:** Works with any RP2350 board (REV ≥ 3). No external level shifters or complex PCBs required—just 15 GPIO wires.
* **150 MHz Flux Acquisition & Deterministic Regeneration:** 6.67 ns hardware sampling resolution with zero-drift closed-ring RPM normalization.
* **True Lossless Regeneration (Physical & Image Import):** Every acquisition—whether captured directly from a **physical floppy disk** or imported from an **existing legacy image** (`.SCP`, `.RAW`, `.HFE`, `.WOZ`, `.IPF`)—passes through the same adaptive mathematical engine (`ComputeAdaptiveGrid`), eliminating spindle speed drift, motor jitter, and head alignment noise while keeping copy protections 100% intact.
* **Zero Generational Loss (10-Generation Verified Repeatability):** Unlike raw flux copiers that accumulate analog noise on every write/read pass, FloppyDoctor re-locks flux intervals to adaptive grid nodes and closes the 300 RPM timing ring at every boundary—guaranteeing identical, pristine signal quality even after **10 consecutive physical write/read generations**.
* **Universal Flux Format (`.UFF`):** Ultra-compact, format-agnostic container with Dual-Layer CRC32 integrity, supporting MFM, FM, Apple/C64 GCR, and complex copy protections (Rob Northen Copylock, Long Tracks, Weak/Fuzzy Bits).
* **FloppyLab Visual Microscope (Pro):** Real-time oscilloscope/histogram (50 ns bins), interactive Polar Disk Map, scatter plot zoom, and scoped track regeneration.
* **Broad Ecosystem Compatibility:**
  * Supports PC 3.5" (DD/HD), PC 5.25", and native Amiga 3.5" drives.
  * Batch conversion & normalization from `.SCP`, KryoFlux `.RAW`, `.IPF`, `.HFE`, and `.WOZ`, plus direct export from `.UFF` back to `.SCP`.
  * **Multi-Protocol Hardware Modes:** Supports native `FLOPPYDOC` / `REALFLOPPY` protocols, **Greaseweazle Emulation (`MODE:GW`)**, and **SuperCard Pro (`SCP MODE`)** based on public specifications.
  * **WinUAE Integration:** Native `FloppyBridge` DLL for direct, zero-latency boot from physical floppy disks (including protected originals).

### 🔬 Lossless Signal Repeatability: 10-Generation Physical Stress Test
Traditional raw flux tools (`.SCP` / Greaseweazle) behave like analog tape duplicators: each physical write/read cycle compounds spindle RPM variance, magnetic hysteresis, and phase jitter. **FloppyDoctor acts as a deterministic digital signal repeater**, actively restoring degraded media instead of replicating analog imperfections *(independently verified via HxC Floppy Emulator visual flux analysis)*:

| Benchmark Metric | Raw Flux Loop (`.SCP` / Greaseweazle) | Regenerated Loop (`.UFF` / FloppyDoctor) |
| :--- | :--- | :--- |
| **Workflow Protocol** | Baseline `.SCP` → physical floppy → new `.SCP` → rewrite across cycles | Baseline `.SCP` → FloppyDoctor `.UFF` → physical floppy → re-read `.UFF` across cycles |
| **Physical Cycles Tested** | **3 Write/Read Generations** | **10 Write/Read Generations** |
| **Signal Behavior** | Cumulative analog loss: RPM drift and phase jitter compound at every pass | **Zero-drift digital regeneration**: adaptive grid re-lock + 300 RPM closed timing ring |
| **Independent HxC Analysis** | **Severe Signal Degradation:** By Generation 3, timing bands smear across bitcell thresholds with heavy read instability | **Superior to Baseline Original:** Even after **10 full physical generations**, flux bands remain sharper and cleaner than the initial baseline `.SCP` |

### 💾 Why `.UFF`? Unmatched Archival Compression (Zero Lock-In)
Raw flux dumps consume massive amounts of storage, making large-scale preservation expensive and slow. **`.UFF` reduces file sizes by over 95% while preserving copy protections intact**, and you can export your `.UFF` files back to standard `.SCP` at any time—**completely free**.

| Benchmark Reference (*Zak McKracken* `zakmckrk_de`) | File Size (Single Disk) | Space Saved | 20,000-Disk Archive Footprint |
| :--- | :---: | :---: | :---: |
| **Original KryoFlux Stream (`.RAW`)** | 33,681,843 bytes (~33.7 MB) | — | **~673.6 GB** |
| **`.UFF` (Protected + Non-Standard Pulses)** | **1,562,883 bytes (~1.56 MB)** | **95.36%** (~1/21) | **~31.3 GB** *(saves >642 GB)* |
| **`.UFF` (Protected + Standard Pulses)** | **727,957 bytes (~728 KB)** | **97.84%** (~1/46) | **~14.5 GB** *(saves >659 GB)* |

### 🆓 Standard (Free Forever) vs. Pro / Enterprise Edition
To ensure anyone can test the `.UFF` format, convert large archives safely, and operate their RP2350 hardware without barriers, **all core reading, writing, and conversion features are 100% free with no expiration**:

| Feature / Module | Standard Edition (Free) | Pro / Enterprise Edition |
| :--- | :---: | :---: |
| **Read Physical Floppy → `.UFF` (with Lossless Regeneration)** | ✅ Unlimited | ✅ Unlimited |
| **Write `.UFF` → Physical Floppy (Zero-Drift Synthesis)** | ✅ Unlimited | ✅ Unlimited |
| **Lossless Regeneration from Existing Images (`→ .UFF`)** | ✅ Included | ✅ Included |
| **Multi-Format Import (`.SCP`, `.RAW`, `.HFE`, `.WOZ`, `.IPF`)** | ✅ Included | ✅ Included |
| **Export `.UFF` → `.SCP` (Zero Vendor Lock-In)** | ✅ Included | ✅ Included |
| **Mass Batch Conversion (Folders / Subfolders)** | ✅ Included | ✅ Included |
| **Drive Calibrator (RPM & Head Alignment Diagnostics)** | 🔒 Pro Only | ✅ Included |
| **FloppyLab Regeneration Lab (Oscilloscope & Polar Map)** | 🔒 Pro Only | ✅ Included |
| **Deep Flux Inspector & Scoped Track Repair** | 🔒 Pro Only | ✅ Included |

### 🛠️ How It Works (Test First, Activate Later)
You can download the Standard software, build the hardware, test your floppy drives, and convert your libraries **for free** before requesting a permanent Pro activation:

1. **Build the Hardware:** Wire the 15 GPIOs from your RP2350 board to the floppy drive connector following the pinout guide in `/docs`.
2. **Run the Free Tester (`provisioner.uf2`):** Put your RP2350 in `BOOTSEL` mode, drag-and-drop `provisioner.uf2`, and launch **FloppyDoctor Tester** on Windows.
3. **Verify & Generate Request (`.fdreq`):** Test your drive's read/write capabilities and RPM stability. Once verified, click to generate your encrypted hardware request file: `FloppyDoctor_<ChipID>.fdreq` (80 hex characters).
4. **Permanent Pro Activation (`.lic`):**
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

**FloppyDoctor** è una suite deterministica per la preservazione del flusso magnetico, la diagnostica meccanica/elettrica e il ripristino di floppy disk, basata su microcontrollore **Raspberry Pi RP2350** (Pico 2 @ 150 MHz, risoluzione 6.67 ns).

Progettato con un'architettura hardware **"component-less"** (sono sufficienti 15 saldature dirette tra una qualsiasi scheda RP2350 e un connettore floppy standard a 34 pin), unisce un microscopio visivo dei flussi magnetici (**FloppyLab**) a un **motore di archiviazione lossless normalizzato sugli RPM** (**FloppyDoctor** e il formato **Universal Flux Format `.UFF`**) che opera come un vero **ripetitore deterministico del segnale magnetico**.

### ✨ Caratteristiche Principali
* **Controller RP2350 "Component-Less":** Compatibile con qualsiasi scheda RP2350 (REV ≥ 3). Nessun PCB complesso o componente esterno richiesto: bastano 15 collegamenti GPIO.
* **Acquisizione a 150 MHz e Rigenerazione Deterministica:** Risoluzione temporale di 6.67 ns con normalizzazione ad anello chiuso della velocità di rotazione (eliminazione di drift e jitter).
* **Rigenerazione Lossless Universale (da Disco Fisico e da Immagine):** Ogni acquisizione — sia letta direttamente da un **floppy disk fisico** sia importata da un'**immagine esistente** (`.SCP`, `.RAW`, `.HFE`, `.WOZ`, `.IPF`) — viene elaborata dallo stesso motore matematico adattivo (`ComputeAdaptiveGrid`), eliminando variazioni di RPM, jitter del motore e rumore delle testine mantenendo intatte al 100% le protezioni anticopia.
* **Zero Degrado Generazionale (Ripetibilità Verificata su 10 Generazioni):** A differenza dei copiatori di flusso grezzo che accumulano rumore analogico a ogni copia, FloppyDoctor riaggancia gli intervalli magnetici alla griglia adattiva e richiude l'anello temporale a 300 RPM a ogni passaggio, garantendo una qualità identica e cristallina anche dopo **10 cicli fisici consecutivi di scrittura e lettura**.
* **Universal Flux Format (`.UFF`):** Contenitore ultra-compatto e indipendente dal formato con doppio livello di verifica CRC32. Supporta MFM, FM, GCR (Apple/C64) e protezioni anticopia complesse (Rob Northen Copylock, Long Tracks, Weak/Fuzzy Bits).
* **Microscopio Visivo FloppyLab (Pro):** Istogramma/oscilloscopio in tempo reale (bin da 50 ns), mappa polare interattiva delle tracce, zoom sugli impulsi e rigenerazione mirata.
* **Ampia Compatibilità:**
  * Supporta drive PC 3.5" (DD/HD), PC 5.25" e drive nativi Amiga 3.5".
  * Conversione batch e normalizzazione da `.SCP`, KryoFlux `.RAW`, `.IPF`, `.HFE` e `.WOZ`, con esportazione diretta da `.UFF` verso `.SCP`.
  * **Modalità Protocollo Multiple:** Supporta i protocolli nativi `FLOPPYDOC` / `REALFLOPPY`, l'**Emulazione Greaseweazle (`MODE:GW`)** e **SuperCard Pro (`SCP MODE`)** basati sulle specifiche pubbliche.
  * **Integrazione WinUAE:** DLL nativa `FloppyBridge` per l'avvio diretto da floppy fisico (inclusi titoli originali protetti) senza errori di latenza USB.

### 🔬 Ripetibilità Lossless del Segnale: Stress Test su 10 Generazioni Fisiche
I tradizionali tool di flusso grezzo (`.SCP` / Greaseweazle) si comportano come duplicatori analogici a nastro: ogni ciclo fisico di scrittura/lettura somma deriva degli RPM, isteresi magnetica e jitter di fase. **FloppyDoctor agisce come un ripetitore digitale deterministico**, rigenerando attivamente il supporto invece di replicarne i difetti *(verificato indipendentemente tramite l'analizzatore visivo HxC Floppy Emulator)*:

| Metrica di Benchmark | Loop Flusso Grezzo (`.SCP` / Greaseweazle) | Loop Rigenerato (`.UFF` / FloppyDoctor) |
| :--- | :--- | :--- |
| **Protocollo di Test** | `.SCP` base → floppy fisico → nuovo `.SCP` → riscrittura nei cicli successivi | `.SCP` base → `.UFF` FloppyDoctor → floppy fisico → rilettura `.UFF` nei cicli successivi |
| **Cicli Fisici Testati** | **3 Generazioni Scrittura/Lettura** | **10 Generazioni Scrittura/Lettura** |
| **Comportamento Segnale** | Perdita generazionale cumulativa: deriva RPM e jitter aumentano a ogni passaggio | **Rigenerazione digitale zero-drift**: riaggancio alla griglia adattiva e chiusura anello 300 RPM |
| **Analisi Indipendente HxC** | **Grave Degrado del Segnale:** Già alla 3ª generazione le bande si impastano oltre le soglie di bitcell con instabilità di lettura | **Superiore all'Originale Base:** Anche dopo **10 generazioni fisiche complete**, le bande di flusso risultano più nitide e pulite rispetto al file `.SCP` iniziale |

### 💾 Perché `.UFF`? Compressione d'Archivio Senza Precedenti (Zero Lock-In)
I dump grezzi del flusso magnetico occupano enormi quantità di spazio, rendendo costosa e lenta la conservazione di grandi collezioni. **Il formato `.UFF` riduce le dimensioni dei file di oltre il 95% mantenendo intatte le protezioni anticopia**, ed è sempre possibile riconvertire i file `.UFF` nel formato standard `.SCP` **in modo completamente gratuito**.

| Benchmark di Riferimento (*Zak McKracken* `zakmckrk_de`) | Dimensione File (Singolo Disco) | Spazio Risparmiato | Spazio per 20.000 Dischi |
| :--- | :---: | :---: | :---: |
| **Stream KryoFlux Originale (`.RAW`)** | 33.681.843 byte (~33,7 MB) | — | **~673,6 GB** |
| **`.UFF` (Protetto + Impulsi Non Standard)** | **1.562.883 byte (~1,56 MB)** | **95,36%** (~1/21) | **~31,3 GB** *(risparmio >642 GB)* |
| **`.UFF` (Protetto + Impulsi Standard)** | **727.957 byte (~728 KB)** | **97,84%** (~1/46) | **~14,5 GB** *(risparmio >659 GB)* |

### 🆓 Versione Standard (Gratuita per Sempre) vs. Edizione Pro / Enterprise
Per permettere a chiunque di provare il formato `.UFF`, convertire intere librerie in sicurezza e utilizzare il proprio hardware RP2350 senza vincoli, **tutte le funzioni principali di lettura, scrittura e conversione sono 100% gratuite e senza scadenza**:

| Funzionalità / Modulo | Edizione Standard (Gratuita) | Edizione Pro / Enterprise |
| :--- | :---: | :---: |
| **Lettura Floppy Fisico → `.UFF` (con Rigenerazione Lossless)** | ✅ Illimitata | ✅ Illimitata |
| **Scrittura `.UFF` → Floppy Fisico (Sintesi Zero-Drift)** | ✅ Illimitata | ✅ Illimitata |
| **Rigenerazione Lossless da Immagini Esistenti (`→ .UFF`)** | ✅ Inclusa | ✅ Inclusa |
| **Importazione Multi-Formato (`.SCP`, `.RAW`, `.HFE`, `.WOZ`, `.IPF`)** | ✅ Inclusa | ✅ Inclusa |
| **Esportazione `.UFF` → `.SCP` (Zero Vendor Lock-In)** | ✅ Inclusa | ✅ Inclusa |
| **Conversione Massiva Batch (Cartelle / Sottocartelle)** | ✅ Inclusa | ✅ Inclusa |
| **Drive Calibrator (Diagnostica RPM e Allineamento Testine)** | 🔒 Solo Pro | ✅ Incluso |
| **FloppyLab Regeneration Lab (Oscilloscopio e Mappa Polare)** | 🔒 Solo Pro | ✅ Incluso |
| **Deep Flux Inspector e Riparazione Mirata Tracce** | 🔒 Solo Pro | ✅ Incluso |

### 🛠️ Come Funziona (Prima Provi, Poi Attivi)
Puoi scaricare il software Standard, costruire l'hardware, testare i tuoi drive e convertire le tue librerie **gratuitamente** prima di richiedere l'attivazione permanente Pro:

1. **Costruisci l'Hardware:** Collega i 15 GPIO della tua scheda RP2350 al connettore floppy seguendo lo schema nella cartella `/docs`.
2. **Avvia il Tester Gratuito (`provisioner.uf2`):** Collega l'RP2350 in modalità `BOOTSEL`, copia il file `provisioner.uf2` e avvia **FloppyDoctor Tester** su Windows.
3. **Verifica e Genera la Richiesta (`.fdreq`):** Esegui i test di lettura/scrittura e stabilità RPM sul tuo drive. Una volta superato il test, genera il file di richiesta cifrato `FloppyDoctor_<ChipID>.fdreq` (80 caratteri hex).
4. **Attivazione Permanente Pro (`.lic`):**
   * Invia il file `FloppyDoctor_<ChipID>.fdreq` via email a **[INSERISCI LA TUA EMAIL]** per richiedere l'attivazione permanente (contributo minimo una tantum: **30 €** tramite PayPal Beni e Servizi o bonifico SEPA).
   * Riceverai il file `FloppyDoctor_<ChipID>.lic` (1104 caratteri hex), vincolato crittograficamente al singolo Chip ID del tuo RP2350.
   * Completa la procedura di sigillatura OTP in 2 step nell'app Tester (Step 1: chiusura debug `0x5A5A`; Step 2: scrittura chiavi ECDSA Slot 0 + AES-256 e Hard Lock) e carica `floppydoctor_release.uf2`.
   * Una volta attivato, **tutti gli aggiornamenti futuri del firmware e del software saranno gratuiti** per quel dispositivo.

### ⚠️ Clausola di Esclusione di Responsabilità ("AS-IS")
Il software, il firmware e le istruzioni di cablaggio sono forniti **"così come sono" ("AS-IS")**, senza alcuna garanzia esplicita o implicita di funzionamento o idoneità a scopi specifici.

L'utente assembla autonomamente l'hardware e ne verifica il corretto funzionamento tramite il tool gratuito `FloppyDoctor Tester` (`provisioner.uf2`) prima di richiedere l'attivazione. Il contributo una tantum sblocca l'esecuzione permanente del firmware cifrato sul singolo chip RP2350 certificato e include gli eventuali aggiornamenti futuri, **senza alcun obbligo di assistenza tecnica individuale o manutenzione personalizzata**.
