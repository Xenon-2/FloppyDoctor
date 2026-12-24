# FloppyDoctor (RP2350 DIY Device)

**FloppyDoctor** is a deterministic, hardware-accurate magnetic flux preservation, diagnostics, and disk restoration suite powered by the **Raspberry Pi RP2350** (running at 150 MHz, 6.67 ns timing resolution).

Designed with a **component-less** hardware architecture (just 15 direct solder connections between any RP2350 board and a standard 34-pin floppy edge connector), it combines a surgical visual flux microscope (**FloppyLab**) with a **lossless, RPM-normalized archival engine** (**FloppyDoctor** and the **Universal Flux Format `.UFF`**) that operates as a **deterministic magnetic signal repeater**.

## Goals

1. **Beginner-friendly DIY build:** Only 15 solder joints on large pins.
2. **Fast assembly:** Requires only an RP2350 board, a 34-pin floppy connector, and a power supply (a standard PC power supply can also be used).
3. **Inexpensive components:** No custom PCBs or external level shifters required.
4. **Built-in hardware verification:** Includes dedicated test software to verify system integrity before regular use.
5. **Controlled format integrity with free rollback:** `.UFF` creation is restricted to FloppyDoctor to guarantee format consistency, while exporting `.UFF` back to standard `.SCP` is always available for free.
6. **Desktop GUI:** Windows application to operate the device without command-line tools.

## DIY Build & Quick Start

### Guides & Resources

* **[Hardware Wiring & Pinout Guide (RP2350 <-> 34-Pin Floppy)](docs/WIRING_PINOUT.md)**
* **[Reference DIY Build Photo](docs/board.png)**
* **[Windows Verification Tool (`FloppyDoctor_Tester.exe`)](docs/floppydoctor_tester.png)**
* **[Technical Deep-Dive: `.UFF` Format, Batch Conversion & 10-Generation Regeneration Benchmarks](docs/ARCHITECTURE_AND_TESTS.md)**

> [!WARNING]
> **Important power supply notice!**
> Power the **RP2350** from the same power supply used for the floppy drive. To prevent back-powering and parasitic currents, modify the USB cable by cutting the positive (`+5V` / red) wire while leaving `D+`, `D-`, and `GND` connected.

### Setup & Verification Steps

1. Assemble the hardware following the **[Hardware Wiring & Pinout Guide](docs/WIRING_PINOUT.md)**.
2. Put the RP2350 into `BOOTSEL` mode and copy `floppydoctor_provisioner.uf2` onto the drive. This firmware runs in RAM only and is cleared after reboot.
3. Run `FloppyDoctor_Tester.exe` on Windows.
4. Launch **Full disk write and verify test**. This writes a DD floppy disk that you can read back on a PC.
5. Inspect the floppy disk with a hex editor such as HxD and compare its contents against the **[reference written floppy image](docs/floppy_disk_test_dos_dd.png)**.
6. Once verified, put the RP2350 into `BOOTSEL` mode again and copy `floppydoctor_CE_XX.uf2` onto the device.
7. Launch `FloppyDoctor_CE_XX.exe` to start using FloppyDoctor (see screenshots in the `docs` folder).

## Key Features

* **Component-Less RP2350 Controller:** Works with any RP2350 board (`REV >= 3`). No external level shifters or complex PCBs required—just 15 GPIO wires.
* **150 MHz Flux Acquisition & Deterministic Regeneration:** 6.67 ns hardware sampling resolution with zero-drift closed-ring RPM normalization.
* **True Lossless Regeneration (Physical & Image Import):** Every acquisition—whether captured directly from a **physical floppy disk** or imported from an **existing legacy image** (`.SCP`, `.RAW`, `.HFE`, `.WOZ`, `.IPF`)—passes through the same adaptive mathematical engine (`ComputeAdaptiveGrid`), eliminating spindle speed drift, motor jitter, and head alignment noise while keeping copy protections 100% intact.
* **Zero Generational Loss (10-Generation Verified Repeatability):** Unlike raw flux copiers that accumulate analog noise on every write/read pass, FloppyDoctor re-locks flux intervals to adaptive grid nodes and closes the 300 RPM timing ring at every boundary—guaranteeing identical, pristine signal quality even after **10 consecutive physical write/read generations**.
* **Universal Flux Format (`.UFF`):** Ultra-compact, format-agnostic container with Dual-Layer CRC32 integrity (frozen header format for long-term archival stability), supporting MFM, FM, Apple/C64 GCR, and complex copy protections (Rob Northen Copylock, Long Tracks, Weak/Fuzzy Bits).
* **Media Format Selector with Automatic Density & Precompensation:** User-friendly format selection (`5.25" 1.2MB`, `5.25" 360KB`, `3.5" 720KB`, `3.5" 1.44MB`) decouples physical drive routing (`Drive A:` / `Drive B:`) from DD/HD density selection and RP2350 hardware write precompensation profiles (`UFF_PRECOMP_525` starting at track 20: 250 ns DD / 85 ns HD; `UFF_PRECOMP_35` starting at track 40: 150 ns DD / 65 ns HD).
* **FloppyLab Visual Microscope (Pro):** Real-time oscilloscope/histogram (50 ns bins), interactive Polar Disk Map, scatter plot zoom, and scoped track regeneration.
* **Broad Ecosystem Compatibility:**
  * Supports PC 3.5" (DD/HD), PC 5.25", and native Amiga 3.5" drives.
  * Batch conversion & normalization from `.SCP`, KryoFlux `.RAW`, `.IPF`, `.HFE`, and `.WOZ`, plus direct export from `.UFF` back to `.SCP`.
  * **Multi-Protocol Hardware Modes (`RealFloppy` Menu):** Supports native `FLOPPYDOC` / `REALFLOPPY` protocols, **Greaseweazle Emulation (`MODE:GW`)**, and **SuperCard Pro (`SCP MODE`)** based on public specifications, provided strictly for convenience without certification or compliance guarantees.
  * **WinUAE Integration:** Native `FloppyBridge` DLL (inspired by **RobSmith / `rbsmith`**) for direct, zero-latency boot from physical floppy disks (including protected originals).

## Lossless Signal Repeatability: 10-Generation Physical Stress Test

Traditional raw flux tools (`.SCP` / Greaseweazle) behave like analog tape duplicators: each physical write/read cycle compounds spindle RPM variance, magnetic hysteresis, and phase jitter. **FloppyDoctor acts as a deterministic digital signal repeater**, actively restoring degraded media instead of replicating analog imperfections *(independently verified via HxC Floppy Emulator visual flux analysis)*:

| Benchmark Metric | Raw Flux Loop (`.SCP` / Greaseweazle) | Regenerated Loop (`.UFF` / FloppyDoctor) |
| :--- | :--- | :--- |
| **Workflow Protocol** | Baseline `.SCP` -> physical floppy -> new `.SCP` -> rewrite across cycles | Baseline `.SCP` -> FloppyDoctor `.UFF` -> physical floppy -> re-read `.UFF` across cycles |
| **Physical Cycles Tested** | **3 Write/Read Generations** | **10 Write/Read Generations** |
| **Signal Behavior** | Cumulative analog loss: RPM drift and phase jitter compound at every pass | **Zero-drift digital regeneration**: adaptive grid re-lock + 300 RPM closed timing ring |
| **Independent HxC Analysis** | **Severe Signal Degradation:** By Generation 3, timing bands smear across bitcell thresholds with heavy read instability | **Superior to Baseline Original:** Even after **10 full physical generations**, flux bands remain sharper and cleaner than the initial baseline `.SCP` |

Full methodology and benchmark logs are documented in **[`docs/ARCHITECTURE_AND_TESTS.md`](docs/ARCHITECTURE_AND_TESTS.md)**.

## CE V2.1 Release Notes: Per-Track Turn Duration Telemetry & High-Density Long Tracks

### Why `.IPF` Imports Need Real-Signal Awareness

Logical preservation images such as `.IPF` reconstruct track bitstreams using nominal bitcell timing rather than physical spindle constraints. When a game packs extra bits into each revolution (for example, Factor 5 or Digital Illusions custom formats), multiplying bit counts by nominal `2.0 us` bitcells produces a logical turn duration longer than a physical 300 RPM revolution (`200.00 ms`).

During conversion to `.UFF`, FloppyDoctor CE V2.1 logs the measured revolution duration and equivalent RPM for every track (`Txx.y | turn duration: ... ms (equiv. ... RPM)`) while keeping the `.UFF` archive strictly lossless and its binary header frozen. In the public CE V2.1 UI, proportional turn-duration rescaling (`Fix turn duration` / target RPM) is kept disabled and hidden by default so timing-sensitive protections are never altered unexpectedly, while remaining available in the engine (`RescaleCyclesToTargetTurn` with safety guards excluding tracks within `+/-0.5 ms` of target and multi-revolution/empty tracks above `1.30x` target duration, such as `400.00 ms` tracks) for internal and Pro/Enterprise builds.

### Verified Protected Amiga Title Benchmarks

| Title | Measured Turn Duration | Equivalent RPM | Observed Hardware & Master Behavior |
| :--- | :---: | :---: | :--- |
| **MiG-29** | `200.31-200.57 ms` | `299.14-299.54 RPM` | Nominal single-turn timing; boots cleanly on real Amiga 1200 (including protection check) and WinUAE with no rescaling. |
| **Pinball Dreams** (`Disk 1`) | `200.43 ms` (`T00`), `211.01 ms` (`T01-T69`, `T78`), `400.00 ms` (`T70-T77`, `T79-T83`) | `299.36 RPM` / `284.35 RPM` / `150.00 RPM` | Mixed-layout disk; original timing boots cleanly on both real Amiga 1200 and WinUAE without rescaling. |
| **Pinball Fantasies** | `211.01 ms` | `284.35 RPM` | Same logical density as *Pinball Dreams*; original timing boots on real Amiga 1200, while 300 RPM rescaled output passes on WinUAE. |
| **Turrican 2** | `221.85-221.89 ms` (`T00-T79`), `400.00 ms` (`T80-T83`) | `270.41-270.45 RPM` / `150.00 RPM` | ~10% denser tracks (`43,570` pulses on `T01.0`, `10,017` bytes at 3 bit/symbol); boots cleanly on real Amiga and WinUAE once fitted to a 300 RPM turn. |

### Building a Repeatable 3-Symbol Master for Compacted Long Tracks (`3 - Range Table`)

When re-capturing a physical floppy whose DD transitions were compacted by ~10% to fit inside a 300 RPM revolution (`~3.61 / 5.41 / 7.21 us` instead of `4.00 / 6.00 / 8.00 us`), a fixed `250 ns` grid splits each peak across multiple adjacent bins (`15` dictionary symbols on `T01.0`, growing wider on subsequent physical copies).

Selecting **`3 - Range Table`** in FloppyDoctor collapses each transition cloud directly back onto its clean `2 : 3 : 4` cluster center with zero random walk across generations:

```text
# min:max=target (DD -10% for ~222 ms long tracks such as Turrican 2)
2700:4500=3600
4501:6300=5400
6301:8500=7200
```

Pulses above `8500 ns` remain untouched. On `Turrican 2` (`Track 1 - Side 0`), this produces a clean 3-symbol master (`2 bit/symbol`, `7,573` bytes vs. `10,017` bytes from the raw `.IPF` import, preserving the exact `56.30% / 32.71% / 10.99%` symbol ratios) that boots reliably on real Amiga hardware.

## Why `.UFF`? Archival Compression Without Lock-In

Raw flux dumps consume massive amounts of storage, making large-scale preservation expensive and slow. **`.UFF` reduces file sizes by over 95% while preserving copy protections intact**, and you can export your `.UFF` files back to standard `.SCP` at any time—**completely free**.

| Benchmark Reference (*Zak McKracken* `zakmckrk_de`) | File Size (Single Disk) | Space Saved | 20,000-Disk Archive Footprint |
| :--- | :---: | :---: | :--- |
| **Original KryoFlux Stream (`.RAW`)** | 33,681,843 bytes (~33.7 MB) | — | **~673.6 GB** |
| **`.UFF` (Protected + Non-Standard Pulses)** | **1,562,883 bytes (~1.56 MB)** | **95.36%** (~1/21) | **~31.3 GB** *(saves >642 GB)* |
| **`.UFF` (Protected + Standard Pulses)** | **727,957 bytes (~728 KB)** | **97.84%** (~1/46) | **~14.5 GB** *(saves >659 GB)* |

See **[`docs/ARCHITECTURE_AND_TESTS.md`](docs/ARCHITECTURE_AND_TESTS.md)** for full archive benchmark details.

## Standard / CE (Free Forever) vs. Pro / Enterprise Edition

To ensure anyone can test the `.UFF` format, convert large archives safely, and operate their RP2350 hardware without barriers, **all core reading, writing, and conversion features are 100% free with no expiration**:

| Feature / Module | Standard / CE (Free) | Pro / Enterprise Edition |
| :--- | :---: | :---: |
| **Read Physical Floppy -> `.UFF` (with Lossless Regeneration)** | Included (Unlimited) | Included (Unlimited) |
| **Write `.UFF` -> Physical Floppy (Zero-Drift Synthesis)** | Included (Unlimited) | Included (Unlimited) |
| **Lossless Regeneration from Existing Images (`-> .UFF`)** | Included | Included |
| **Multi-Format Import (`.SCP`, `.RAW`, `.HFE`, `.WOZ`, `.IPF`)** | Included | Included |
| **Export `.UFF` -> `.SCP` (Zero Vendor Lock-In)** | Included | Included |
| **Mass Batch Conversion (Folders / Subfolders)** | Included | Included |
| **Drive Calibrator (RPM & Head Alignment Diagnostics)** | Pro Only | Included |
| **FloppyLab Regeneration Lab (Oscilloscope & Polar Map)** | Pro Only | Included |
| **Deep Flux Inspector & Scoped Track Repair** | Pro Only | Included |

## Questions & Community Discussion

For technical or operational questions, please open a thread in the repository's **GitHub Discussions** tab (`Q&A` or `General` category).

## Acknowledgments, Disclaimers & License ("AS-IS")

* **WinUAE Driver Acknowledgments:** Special thanks to **RobSmith** for **[FloppyBridge for FloppyDoctor](docs/floppybridge.png)**, which inspired the WinUAE driver integration. The WinUAE driver can mount `.UFF`, `.FFF`, and `.MFF` images and run protected floppy disks.
* **Disclaimer & Trademark Notice:** FloppyDoctor is a completely independent project. It is **not affiliated with, endorsed by, or connected to** KryoFlux (Software Preservation Society), SuperCard Pro (Jim Drew), Greaseweazle (Keir Fraser), HxC Floppy Emulator (Jean-François Del Nero), or WinUAE. All firmware and software components are written **100% from scratch** based solely on publicly available protocol specifications and documentation for interoperability and preservation purposes. KryoFlux support is strictly limited to importing standard `.raw` stream files. All product names, file extensions, and trademarks belong to their respective owners.
* **Third-Party Protocol Modes Notice (`RealFloppy` Menu):** FloppyDoctor offers compatibility modes for other hardware/software protocols (accessible via the `RealFloppy` menu) strictly as a convenience and **is not intended to be a certified replacement** for those original boards or software tools. Users are free to use them at their own discretion, with **no express or implied guarantee** that these protocol implementations conform to the originals, as all firmware and software code has been written completely from scratch.
* **License ("AS-IS"):** The software, firmware, and hardware wiring instructions are provided **"AS-IS"**, without warranty of any kind, express or implied, including but not limited to fitness for a particular purpose or compatibility with specific vintage drives. Users independently build the hardware and validate its operation using the free `FloppyDoctor_Tester.exe` (`floppydoctor_provisioner.uf2`). All software and firmware components are provided with **no obligation of individual technical support or custom maintenance**.
