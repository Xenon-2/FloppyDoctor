# FloppyDoctor (RP2350 DIY Device)

**FloppyDoctor** is a beginner-friendly DIY floppy flux reader/writer built around an **RP2350** microcontroller board (such as the **RP2350-Zero**), paired with a free Windows Community Edition suite (`FloppyDoctor_CE_XX.exe`).

![FloppyDoctor DIY RP2350-Zero board](docs/board.png)

## Goals

1. Beginner-friendly DIY build: only 15 solder joints on large pins.
2. Inexpensive, easy-to-source components.
3. Guided setup without command-line tools.
4. Built-in hardware verification before reading or writing real disks.
5. Proprietary `.UFF` write specification to preserve archive integrity, while exporting from `.UFF` to `.SCP` remains free and unrestricted.

## Quick Start Steps

1. Assemble the RP2350 board and 34-pin IDC header following [`docs/WIRING_PINOUT.md`](docs/WIRING_PINOUT.md).
2. Power the floppy drive with a dedicated power supply (a standard PC power supply can also be used).

> [!WARNING]
> **Important power supply notice!**
> Power the **RP2350** from the same power supply used for the floppy drive. To prevent back-powering and parasitic currents, modify the USB cable by cutting the positive (`+5V` / red) wire while leaving `D+`, `D-`, and `GND` connected.

3. Put the RP2350 into `BOOTSEL` mode and then flash `floppydoctor_provisioner.uf2`.
4. Run `FloppyDoctor_Tester.exe` to verify every signal line and drive response.

![FloppyDoctor Hardware and Drive Tester](docs/floppydoctor_tester.png)

5. Run the **full disk write and verify test**, which writes a special MFM floppy disk that you can inspect on a PC with the **HxD** hex editor and verify that it matches `docs/floppy_disk_test_dos_dd.png`.

![Special MFM test disk verified in HxD](docs/floppy_disk_test_dos_dd.png)

6. Once the floppy test passes, put the RP2350 back into `BOOTSEL` mode and flash `floppydoctor_CE_21.uf2`.
7. Launch `floppydoctor_ce_21.exe` to archive disks to `.UFF`, regenerate `.UFF` images losslessly, or export `.UFF` to `.SCP`.

![FloppyDoctor CE Hardware Control Console](docs/console_read.png)

## Key Features & Modes

- **Flux archiving & conversion:** Read disks to `.UFF`, regenerate `.UFF` archives losslessly, export `.UFF -> .SCP`, and run batch folder conversions.
- **RealFloppy mode:** Use a real floppy drive directly from Amiga tools such as X-Copy.

![X-Copy running with RealFloppy virtual display](docs/realfloppy_xcopy.png)

- **WinUAE integration:** Load `.UFF`, `.FFF`, and `.MFF` profiles directly through the FloppyDoctor driver.

![FloppyDoctor Edit Profile dialog for WinUAE](docs/floppybridge.png)

Additional screenshots and technical benchmarks (including 10-generation tests, `.UFF` vs. `.RAW` comparisons, and CE vs. Pro details) are available in [`docs/`](docs/) and [`docs/ARCHITECTURE_AND_TESTS.md`](docs/ARCHITECTURE_AND_TESTS.md).


## Questions & Community Discussion

For technical or operational questions, please open a thread in the repository's **GitHub Discussions** tab (`Q&A` category).

## Acknowledgments, Disclaimers & License ("AS-IS")

* **WinUAE Driver Acknowledgments:** Special thanks to **RobSmith** for **[FloppyBridge for FloppyDoctor](docs/floppybridge.png)**, which inspired the WinUAE driver integration. The WinUAE driver can mount `.UFF`, `.FFF`, and `.MFF` images and run protected floppy disks.
* **Disclaimer & Trademark Notice:** FloppyDoctor is a completely independent project. It is **not affiliated with, endorsed by, or connected to** KryoFlux (Software Preservation Society), SuperCard Pro (Jim Drew), Greaseweazle (Keir Fraser), HxC Floppy Emulator (Jean-François Del Nero), or WinUAE. All firmware and software components are written **100% from scratch** based solely on publicly available protocol specifications and documentation for interoperability and preservation purposes. KryoFlux support is strictly limited to importing standard `.raw` stream files. All product names, file extensions, and trademarks belong to their respective owners.
* **Third-Party Protocol Modes Notice (`RealFloppy` Menu):** FloppyDoctor offers compatibility modes for other hardware/software protocols (accessible via the `RealFloppy` menu) strictly as a convenience and **is not intended to be a certified replacement** for those original boards or software tools. Users are free to use them at their own discretion, with **no express or implied guarantee** that these protocol implementations conform to the originals, as all firmware and software code has been written completely from scratch.
* **License ("AS-IS"):** The software, firmware, and hardware wiring instructions are provided **"AS-IS"**, without warranty of any kind, express or implied, including but not limited to fitness for a particular purpose or compatibility with specific vintage drives. Users independently build the hardware and validate its operation using the free `FloppyDoctor_Tester.exe` (`floppydoctor_provisioner.uf2`). All software and firmware components are provided with **no obligation of individual technical support or custom maintenance**.


