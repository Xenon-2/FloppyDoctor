# Technical Deep-Dive: `.UFF` Format, Batch Conversion & Signal Regeneration

**[⬅️ Back to Main README](../README.md)**

---


**FloppyDoctor** goes beyond simple raw flux dumping. Unlike traditional flux copiers that passively record analog mechanical noise (spindle speed drift, motor jitter, head wear), FloppyDoctor operates as a **deterministic magnetic signal repeater** powered by the **RP2350 (REV ≥ 3) @ 150 MHz (6.67 ns resolution)**.

---

### 1. Universal Flux Format (`.UFF`): Lossless & Ultra-Compact
Traditional preservation formats force a compromise between fidelity and size:
* **Raw Analog Streams (`.SCP`, KryoFlux `.RAW`):** Huge multi-megabyte files that preserve uncalibrated drive jitter and RPM drift.
* **Bit-Level Containers (`.IPF`, `.HFE`, `.WOZ`):** Compact, but tied to specific platform decoders or logical bitcell assumptions.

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

> 📸 *[Placeholder: Insert screenshot of the Batch Conversion interface & Audit Log here — e.g. `![Batch Converter](images/batch_converter.png)`]*

---

### 3. Signal Regeneration & The 10-Generation Stress Test
Both the batch serializer and the interactive **Floppy Regeneration Lab** (`AnalyzerLabForm`) share a unified signal reconstruction engine with many selectable modes:
* **Mode 0 — Lossless / Raw Capture:** Preserves exact hardware-captured intervals at 150 MHz (6.67 ns/tick) without quantization.
* **Mode 1 — Standard + Protection (Adaptive Fine Grid):** Automatically detects HD (`2/3/4 µs`) vs. DD (`4/6/8 µs`) media, maps pulses onto a high-resolution grid (**125 ns** for HD, **250 ns** for DD), selects the Top-15 populated timing nodes on the track, and isolates long fuzzy/non-flux intervals into a dedicated `UFF_DICT_WEAK_FLUX` symbol. **Preserves Rob Northen Copylock bit-shifts, variable-density sectors, and Long Tracks (>105,500 pulses/rev) while eliminating analog jitter.**
* **Mode 2 — Standard Clustering (Ignore Protection):** Snaps transitions to canonical MFM/FM/GCR standards (`1.0` to `12.0 µs`, including C64 GCR speed zones at `3.25/3.50/3.75 µs`).
* **Mode 3 — Personal table):** 
* **Mode 4 — Automatic mode selection):** <br>
Mode 1 is the default.
  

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

