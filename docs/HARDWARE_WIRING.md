# FloppyDoctor — DIY Hardware Wiring Guide

This guide covers the wiring between the microcontroller and the 34-pin floppy drive IDC connector for building a DIY FloppyDoctor interface.

## Overview

All floppy control and data signals use the **even-numbered pins** on the standard 34-pin IDC header. Directions in the table below are from the **microcontroller's perspective**:

* **Output**: driven by the microcontroller to the floppy drive.
* **Input**: read by the microcontroller from the floppy drive.

## Pinout Mapping

| **Signal Name** | **MCU Pin** | **IDC Pin** | **Direction** |
| :--- | :---: | :---: | :--- |
| `DENSITY_PIN` | 14 | 2 | Output |
| `INDEX_PIN` | 13 | 8 | Input |
| `MOTOR_A_PIN` | 12 | 10 | Output |
| `SELECT_B_PIN` | 11 | 12 | Output |
| `SELECT_A_PIN` | 10 | 14 | Output |
| `MOTOR_B_PIN` | 9 | 16 | Output |
| `DIR_PIN` | 8 | 18 | Output |
| `STEP_PIN` | 7 | 20 | Output |
| `WRDATA_PIN` | 6 | 22 | Output |
| `WRGATE_PIN` | 5 | 24 | Output |
| `TRK0_PIN` | 4 | 26 | Input |
| `PROT_PIN` | 3 | 28 | Input |
| `READ_PIN` | 2 | 30 | Input |
| `SIDE_PIN` | 1 | 32 | Output |
| `READY_PIN` | 0 | 34 | Input |

## Ground & Assembly Notes

* Tie the **odd-numbered pins** on the 34-pin IDC header to the common ground (`GND`) shared with the microcontroller.
* Double-check pin 1 orientation on the IDC header (marked by the red stripe on the ribbon cable) before powering up the drive.
* Use a dedicated power supply suited for your floppy drive rather than powering the drive motor from the microcontroller board.

## Firmware Reference

```cpp
// --- Pinout Hardware Floppy ---
#define DENSITY_PIN  14 //- IDC 2  (output)
#define INDEX_PIN    13 //- IDC 8  (input)
#define MOTOR_A_PIN  12 //- IDC 10 (output)
#define SELECT_B_PIN 11 //- IDC 12 (output)
#define SELECT_A_PIN 10 //- IDC 14 (output)
#define MOTOR_B_PIN  9  //- IDC 16 (output)
#define DIR_PIN      8  //- IDC 18 (output)
#define STEP_PIN     7  //- IDC 20 (output)
#define WRDATA_PIN   6  //- IDC 22 (output)
#define WRGATE_PIN   5  //- IDC 24 (output)
#define TRK0_PIN     4  //- IDC 26 (input)
#define PROT_PIN     3  //- IDC 28 (input)
#define READ_PIN     2  //- IDC 30 (input)
#define SIDE_PIN     1  //- IDC 32 (output)
#define READY_PIN    0  //- IDC 34 (input)
```

## Build Photos

![Top view of the microcontroller wired to the 34-pin IDC header](images/wiring-overview.jpg)
*Top view of the microcontroller wired to the 34-pin IDC header.*

![Close-up of the soldered connections on the IDC connector](images/idc-solder-closeup.jpg)
*Close-up of the soldered connections on the IDC connector.*
