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

3. Put the RP2350 into `BOOTSEL` mode, copy `floppydoctor_provisioner.uf2`, then flash `FloppyDoctor_CE_XX.uf2`.
4. Run `FloppyDoctor_Tester.exe` to verify every signal line and drive response.

![FloppyDoctor Hardware and Drive Tester](docs/floppydoctor_tester.png)

5. Launch `FloppyDoctor_CE_XX.exe` to archive disks to `.UFF`, regenerate `.UFF` images losslessly, or export `.UFF` to `.SCP`.

![FloppyDoctor CE Hardware Control Console](docs/console_read.png)

## Key Features & Modes

- **Flux archiving & conversion:** Read disks to `.UFF`, regenerate `.UFF` archives losslessly, export `.UFF -> .SCP`, and run batch folder conversions.
- **RealFloppy mode:** Use a real floppy drive directly from Amiga tools such as X-Copy.

![X-Copy running with RealFloppy virtual display](docs/realfloppy_xcopy.png)

- **WinUAE integration:** Load `.UFF`, `.FFF`, and `.MFF` profiles directly through the FloppyDoctor driver.

![FloppyDoctor Edit Profile dialog for WinUAE](docs/floppybridge.png)

Additional screenshots and technical benchmarks (including 10-generation tests, `.UFF` vs. `.RAW` comparisons, and CE vs. Pro details) are available in [`docs/`](docs/) and [`docs/ARCHITECTURE_AND_TESTS.md`](docs/ARCHITECTURE_AND_TESTS.md).

## Acknowledgments

Thanks to RobSmith for FloppyBridge / DrawBridge inspiration and emulator driver interoperability.

## Disclaimer & License ("AS-IS")

All product names, logos, and trademarks mentioned in this repository belong to their respective owners and are used strictly for identification and compatibility purposes. Third-party protocol compatibility modes are provided independently without endorsement.

This hardware guide, firmware, and Community Edition software are provided **"AS-IS"**, without warranty of any kind. You build, power, and connect hardware to your drives and computers at your own risk.
