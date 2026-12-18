# Technical Deep-Dive: `.UFF` Format, Batch Conversion & Signal Regeneration

**[English](#english) | [Italiano](#italiano)** | **[⬅️ Back to Main README](../README.md)**

---

<a name="english"></a>
## 🇬🇧 English

**FloppyDoctor & FloppyLab** goes beyond simple raw flux dumping. Unlike traditional flux copiers that passively record analog mechanical noise (spindle speed drift, motor jitter, head wear), FloppyDoctor operates as a **deterministic magnetic signal repeater** powered by the **RP2350 (REV ≥ 3) @ 150 MHz (6.67 ns resolution)**.

---

### 1. Universal Flux Format (`.UFF`): Lossless & Ultra-Compact
Traditional preservation formats force a compromise between fidelity and size:
* **Raw Analog Streams (`.SCP`, KryoFlux `.RAW`):** Huge multi-megabyte files that preserve uncalibrated drive jitter and RPM drift.
* **Bit-Level Containers (`.IPF`, `.HFE`, `.WOZ`):** Compact, but tied to specific platform decoders (e.g., `CAPSImg.dll`) or logical bitcell assumptions.

The **`.UFF` (Universal Flux Format)** operates directly in the **normalized magnetic flux domain (10 ns units)**, capturing exact transition timings without any dependency on host filesystems or encoding schemes (MFM, FM, Apple GCR, Commodore GCR, or custom protections).

#### Format Comparison Matrix

| Feature | Raw Captures (`.SCP` / `.RAW`) | Bit-Level Containers (`.IPF`) | Universal Flux Format (`.UFF`) |
| :--- | :--- | :--- | :--- |
| **Abstraction Layer** | Unfiltered hardware timer ticks (25 ns / 41.6 ns) | Logical MFM/GCR bitcells + timing descriptors | **Normalized Magnetic Flux Periods (10 ns units)** |
| **Platform Independence** | Universal, but noisy and uncalibrated | Primarily Amiga / Atari ST (requires `CAPSImg.dll`) | **100% Format-Agnostic** (Amiga, PC, C64, Apple II, Mac CLV, custom) |
| **Drive Fault & RPM Immunity** | None (accumulates spindle drift & motor jitter) | High (idealized cell timing) | **Complete** (RPM-normalized closed-ring synthesis) |
| **Copy Protection Fidelity** | Preserved, but degrades across generations | Excellent for supported SPS encoder types | **Adaptive 125/250 ns Grid + Dedicated Weak Flux** (Copylock, Long Tracks, Fuzzy Bits) |
| **Storage Efficiency** | Very large (multi-megabyte raw dumps) | Compact (~900 KB – 1.1 MB) | **Ultra-Compact** (2/3/4-bit local dictionary entropy packing) |
| **Data Integrity** | Global file checksum only (or none) | Per-record CRC32 | **Dual-Layer CRC32** (Global Header + Per-Track Decoded Payload) + Stream Cipher |

> 📸 *[Placeholder: Insert screenshot of `.UFF` file size comparison & CRC32 audit report here — e.g. `![UFF Compression](images/uff_compression.png)`]*

---

### 2. Single & Mass Batch Conversion Engine (`BatchConvertForm`)
FloppyDoctor includes an end-to-end normalization engine designed to consolidate heterogeneous legacy archives into self-verifying `.UFF` containers (or export back to `.SCP` and physical disks):

* **Supported Input Formats:** `.SCP`, KryoFlux `.RAW` sets, HxC `.HFE`, Apple `.WOZ`, SPS `.IPF`, `.FFF`, `.MFF`, and standard sector images.
* **Recursive Directory Scanning:** Automatically traverses entire folder trees, normalizing every disk through the shared mathematical engine (`ComputeAdaptiveGrid`).
* **Post-Write Cryptographic Verification:** Performs immediate Header + Per-Track CRC32 validation after conversion and generates a detailed UTF-8 audit report with compression metrics.

> 📸 *[Placeholder: Insert screenshot of the Batch Conversion interface & Audit Log here — e.g. `![Batch Converter](images/batch_converter.png)`]*

---

### 3. Signal Regeneration & The 10-Generation Stress Test
Both the batch serializer and the interactive **Floppy Regeneration Lab** (`AnalyzerLabForm`) share a unified signal reconstruction engine with three selectable modes:
* **Mode 0 — Lossless / Raw Capture:** Preserves exact hardware-captured intervals at 150 MHz (6.67 ns/tick) without quantization.
* **Mode 1 — Standard + Protection (Adaptive Fine Grid):** Automatically detects HD (`2/3/4 µs`) vs. DD (`4/6/8 µs`) media, maps pulses onto a high-resolution grid (**125 ns** for HD, **250 ns** for DD), selects the Top-15 populated timing nodes on the track, and isolates long fuzzy/non-flux intervals into a dedicated `UFF_DICT_WEAK_FLUX` symbol. **Preserves Rob Northen Copylock bit-shifts, variable-density sectors, and Long Tracks (>105,500 pulses/rev) while eliminating analog jitter.**
* **Mode 2 — Standard Clustering (Ignore Protection):** Snaps transitions to canonical MFM/FM/GCR standards (`1.0` to `12.0 µs`, including C64 GCR speed zones at `3.25/3.50/3.75 µs`).

#### Experimental Benchmark: Multi-Generation Physical Write/Read Loop
To empirically verify signal restoration, a controlled physical write/read loop was executed starting from the exact same baseline `.SCP` image, with output signal integrity inspected independently via the **HxC Floppy Emulator** visual flux analyzer:

| Benchmark Metric | Test A: Raw Flux Loop (`.SCP` / Greaseweazle) | Test B: Regenerated Loop (`.UFF` / FloppyDoctor) |
| :--- | :--- | :--- |
| **Workflow Protocol** | Write baseline `.SCP` to physical floppy → read back to new `.SCP` → rewrite from newly read `.SCP`. | Start from identical baseline `.SCP` → convert/write via FloppyDoctor → read back into `.UFF` → rewrite. |
| **Generations Tested** | **3 Write/Read Cycles** | **10 Write/Read Cycles** |
| **Physical Signal Behavior** | **Cumulative analog generational loss:** each pass compounds spindle RPM drift, magnetic hysteresis, head noise, and phase jitter. | **Zero-drift digital clock regeneration:** each pass re-locks flux intervals to adaptive grid nodes and closes the 300 RPM timing ring. |
| **Independent HxC Analysis** | **Severe Signal Degradation:** By Generation 3, timing bands smear across bitcell thresholds, causing heavy dispersion and read instability. | **Superior to Baseline Original:** Even after **10 full physical write/read generations**, resulting flux bands in HxC are sharper and cleaner than the initial baseline `.SCP`. |

> 📸 *[Placeholder: Insert HxC Flux Analyzer side-by-side comparison & FloppyLab Polar Map / Scatter Plot screenshots here — e.g. `![FloppyLab Microscope](images/floppylab_microscope.png)`]*

---

### 4. Hardware & Drive Validation Matrix
Verified across standard PC and native Amiga hardware (RP2350 `REV ≥ 3`, 15-wire component-less interface):

| Drive Model / Type | Target Platform | Signal Quality (S0 / S1) | Measured RPM / Jitter | Verification Result |
| :--- | :--- | :--- | :--- | :--- |
| **Chinon FZ-354** | Amiga DD (Native DS0) | `99% / 98%` | `300.1 RPM / 0.04%` | ✅ Boot on real Amiga 1200 + WinUAE `FloppyBridge` DLL |
| **PC 3.5" HD/DD Drive** | IBM PC (DS1 - Pin 12) | `>95% / >95%` | `~300.0 RPM` | ✅ Full TRK0, INDEX, Write Protect, HD (`2/3/4 µs`) & DD (`4/6/8 µs`) |
| **PC 5.25" Drive** | IBM PC (DS0 - Pin 14) | `>90% / >90%` | `~300.0 RPM` | ✅ Slow step (`8 ms`), full 40-track read/write verification |

---
---

<a name="italiano"></a>
## 🇮🇹 Italiano

**FloppyDoctor & FloppyLab** va oltre la semplice acquisizione grezza (*raw dump*). A differenza dei tradizionali copiatori di flusso che registrano passivamente anche i difetti meccanici del drive (variazioni di velocità del motore, jitter, usura delle testine), FloppyDoctor opera come un **ripetitore deterministico di segnale magnetico** basato su **RP2350 (REV ≥ 3) @ 150 MHz (risoluzione 6.67 ns)**.

---

### 1. Universal Flux Format (`.UFF`): Lossless e Ultra-Compatto
I formati di preservazione tradizionali impongono un compromesso tra fedeltà e dimensione:
* **Flussi Analogici Grezzi (`.SCP`, KryoFlux `.RAW`):** File molto pesanti (diversi megabyte) che conservano il jitter e le derive di velocità del drive originale.
* **Contenitori Bit-Level (`.IPF`, `.HFE`, `.WOZ`):** Compatti, ma vincolati a decoder proprietari (es. `CAPSImg.dll`) o alla decodifica logica delle bitcell.

Il formato **`.UFF` (Universal Flux Format)** opera direttamente nel **dominio normalizzato del flusso magnetico (unità da 10 ns)**, catturando gli intervalli esatti tra le transizioni senza alcuna dipendenza dal filesystem o dalla codifica (MFM, FM, Apple GCR, Commodore GCR o protezioni custom).

#### Tabella Comparativa dei Formati

| Caratteristica | Catture Raw (`.SCP` / `.RAW`) | Contenitori Bit-Level (`.IPF`) | Universal Flux Format (`.UFF`) |
| :--- | :--- | :--- | :--- |
| **Livello di Astrazione** | Tick timer hardware non filtrati (25 ns / 41.6 ns) | Bitcell logiche MFM/GCR + descrittori temporali | **Periodi di Flusso Magnetico Normalizzati (unità 10 ns)** |
| **Indipendenza Piattaforma** | Universale, ma rumoroso e non calibrato | Principalmente Amiga / Atari ST (richiede `CAPSImg.dll`) | **100% Agnostico** (Amiga, PC, C64, Apple II, Mac CLV, custom) |
| **Immunità a Drift & RPM** | Nessuna (accumula derive RPM e jitter motore) | Alta (tempi cella idealizzati) | **Completa** (sintesi ad anello chiuso normalizzata sugli RPM) |
| **Fedeltà Protezioni Anticopia** | Preservata, ma degrada tra le generazioni | Ottima per i tipi di encoder SPS supportati | **Griglia Adattiva 125/250 ns + Weak Flux dedicato** (Copylock, Long Tracks, Fuzzy Bits) |
| **Efficienza Spazio** | Molto pesante (dump raw da diversi MB) | Compatto (~900 KB – 1.1 MB) | **Ultra-Compatto** (impacchettamento entropico a dizionario locale 2/3/4-bit) |
| **Integrità Dati** | Solo checksum globale (o assente) | CRC32 per record | **Doppio Livello CRC32** (Header Globale + Payload singola traccia) + Cifratura Stream |

> 📸 *[Segnaposto: Inserisci qui lo screenshot del confronto dimensioni `.UFF` e report CRC32 — es. `![Compressione UFF](images/uff_compression.png)`]*

---

### 2. Conversione Puntuale e di Massa (`BatchConvertForm`)
FloppyDoctor integra un motore di normalizzazione completo per consolidare archivi eterogenei in contenitori `.UFF` auto-verificanti (oppure esportare verso `.SCP` e floppy fisici):

* **Formati in Ingresso Supportati:** `.SCP`, set KryoFlux `.RAW`, HxC `.HFE`, Apple `.WOZ`, SPS `.IPF`, `.FFF`, `.MFF` e immagini settore standard.
* **Scansione Ricorsiva Cartelle:** Analizza interi alberi di directory, normalizzando ogni disco tramite il motore matematico condiviso (`ComputeAdaptiveGrid`).
* **Verifica Crittografica Post-Scrittura:** Esegue immediatamente il controllo CRC32 su Header e singole tracce e genera un report UTF-8 dettagliato con le metriche di compressione.

> 📸 *[Segnaposto: Inserisci qui lo screenshot della schermata di Conversione Batch — es. `![Conversione Batch](images/batch_converter.png)`]*

---

### 3. Rigenerazione del Segnale e Stress Test a 10 Generazioni
Sia il serializzatore batch che il laboratorio interattivo **Floppy Regeneration Lab** (`AnalyzerLabForm`) condividono un motore di ricostruzione con tre modalità selezionabili:
* **Mode 0 — Lossless / Raw Capture:** Mantiene gli intervalli esatti acquisiti a 150 MHz (6.67 ns/tick) senza quantizzazione.
* **Mode 1 — Standard + Protection (Adaptive Fine Grid):** Rileva automaticamente supporti HD (`2/3/4 µs`) vs DD (`4/6/8 µs`), mappa gli impulsi su una griglia ad alta risoluzione (**125 ns** per HD, **250 ns** per DD), seleziona i 15 nodi temporali più popolati sulla traccia e isola gli intervalli fuzzy/non-flux in un simbolo dedicato `UFF_DICT_WEAK_FLUX`. **Preserva bit-shift Rob Northen Copylock, settori a densità variabile e Long Tracks (>105.500 impulsi/giro) eliminando il jitter analogico.**
* **Mode 2 — Standard Clustering (Ignore Protection):** Aggancia le transizioni agli standard canonici MFM/FM/GCR (`1.0` – `12.0 µs`, incluse le zone di velocità GCR del Commodore 64 a `3.25/3.50/3.75 µs`).

#### Benchmark Sperimentale: Ciclo Fisico di Scrittura/Lettura Multi-Generazione
Per verificare empiricamente il ripristino del segnale, è stato eseguito un test controllato partendo dalla medesima immagine `.SCP` di riferimento, analizzando i risultati in modo indipendente tramite l'analizzatore visivo **HxC Floppy Emulator**:

| Metrica Benchmark | Test A: Loop Flusso Raw (`.SCP` / Greaseweazle) | Test B: Loop Rigenerato (`.UFF` / FloppyDoctor) |
| :--- | :--- | :--- |
| **Protocollo di Test** | Scrittura `.SCP` base su floppy fisico → rilettura in nuovo `.SCP` → riscrittura dal nuovo `.SCP`. | Partenza dallo stesso `.SCP` base → conversione/scrittura via FloppyDoctor → rilettura in `.UFF` → riscrittura. |
| **Generazioni Testate** | **3 Cicli di Scrittura/Lettura** | **10 Cicli di Scrittura/Lettura** |
| **Comportamento Segnale** | **Perdita generazionale cumulativa:** ogni passaggio somma deriva RPM, isteresi magnetica, rumore testina e jitter di fase. | **Rigenerazione digitale a deriva zero:** ogni passaggio riaggancia gli intervalli ai nodi della griglia adattiva e chiude l'anello a 300 RPM. |
| **Analisi Indipendente HxC** | **Grave Degrado del Segnale:** Alla 3ª generazione le bande temporali sbavano oltre le soglie bitcell, causando instabilità di lettura. | **Superiore all'Originale di Partenza:** Anche dopo **10 generazioni fisiche complete**, le bande di flusso in HxC risultano più nitide e pulite rispetto al `.SCP` iniziale. |

> 📸 *[Segnaposto: Inserisci qui il confronto affiancato HxC Flux Analyzer e la Mappa Polare / Scatter Plot di FloppyLab — es. `![Microscopio FloppyLab](images/floppylab_microscope.png)`]*

---

### 4. Matrice di Validazione Hardware & Drive
Testato su hardware PC standard e Amiga nativo (RP2350 `REV ≥ 3`, interfaccia component-less a 15 fili):

| Modello Drive / Tipo | Piattaforma | Qualità Segnale (S0 / S1) | RPM / Jitter Misurati | Esito Verifica |
| :--- | :--- | :--- | :--- | :--- |
| **Chinon FZ-354** | Amiga DD (DS0 Nativo) | `99% / 98%` | `300.1 RPM / 0.04%` | ✅ Boot su Amiga 1200 reale + DLL WinUAE `FloppyBridge` |
| **Drive PC 3.5" HD/DD** | IBM PC (DS1 - Pin 12) | `>95% / >95%` | `~300.0 RPM` | ✅ TRK0, INDEX, Write Protect, picchi HD (`2/3/4 µs`) e DD (`4/6/8 µs`) |
| **Drive PC 5.25"** | IBM PC (DS0 - Pin 14) | `>90% / >90%` | `~300.0 RPM` | ✅ Step lento (`8 ms`), verifica completa lettura/scrittura su 40 tracce |
