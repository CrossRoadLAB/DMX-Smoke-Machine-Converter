# DMX Smoke Machine Converter

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg) ![Platform](https://img.shields.io/badge/platform-ESP32--C3-lightgrey.svg) ![License](https://img.shields.io/badge/license-MIT-green.svg)

**Add a DMX512 input to a low-cost RF-controlled smoke machine.**

This open-source board replaces the machine's internal RF receiver. It reads six DMX channels and sends the machine the same codes its remote control would, so smoke, RGB LEDs and strobe can be run from any lighting console. The DMX side is galvanically isolated from the machine's electronics.

![3D render of the converter board](docs/images/render.jpg)

> [!CAUTION]
> A smoke machine contains **230 V mains voltage** and parts that stay hot after use. Unplug it, let it cool and wait at least 5 minutes before opening it. If you are not experienced with mains-powered equipment, ask a qualified technician. You carry out this modification at your own risk.

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Compatibility](#compatibility)
- [DMX channels](#dmx-channels)
- [Installation](#installation)
- [Firmware](#firmware)
- [Configuration](#configuration)
- [Adapting the RF codes](#adapting-the-rf-codes)
- [Hardware](#hardware)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Features

- **Isolated DMX input.** A B0505S-1WL DC-DC converter and a 6N137 optocoupler keep the DMX ground separate from the machine's ground.
- **Six DMX channels** for smoke, lights off, red, green, blue and strobe.
- **Signal-loss protection.** If DMX is lost for more than one second while smoke is active, the firmware sends the smoke-off command.
- **Browser-based setup.** The board creates its own Wi-Fi network with a captive portal, in English and Italian.
- **Persistent settings.** DMX address, Wi-Fi credentials and language are stored in flash memory.
- **Switchable 120 Ω termination** through an onboard jumper.
- **Reversible installation.** The converter plugs in where the RF receiver was connected and reuses its cable.

## How it works

```mermaid
flowchart LR
    C[DMX console] -->|XLR| R[MAX3485<br/>RS-485 transceiver]
    R --> E[ESP32-C3]
    E --> O[6N137<br/>optocoupler]
    O -->|DATA| M[Smoke machine<br/>main board]
    M -->|12 V| B[CN3903<br/>5 V buck]
    B --> I[B0505S<br/>isolated DC-DC]
    I -->|isolated 5 V| E
```

The original RF receiver only passes the remote control's decoded signal to the main board over one data wire. The converter generates that signal directly, so nothing is transmitted over the air to control the machine.

## Compatibility

Developed and tested on a **"Fogger 1200W" RGB smoke machine** with a `CDY RGB YJ V4.0` main board and a separate `JS V3.0` RF receiver module.

<img src="mounting_steps/smoke_machine.jpg" alt="Smoke machine used for this project" width="360">

Other machines may work if they have:

- a **separate RF receiver module** connected with GND, DATA and +5 V wires;
- an accessible **12 V DC** supply on the main board;
- the **original RF remote**, which you need to read its codes.

## DMX channels

Channel numbers are relative to the start address, which can be set from 1 to 507. A channel is **on** above 128 and **off** at 128 or below.

| Channel | Function | Behaviour |
| :---: | :--- | :--- |
| 1 | Smoke | Active while the value stays above 128 |
| 2 | Lights off | Sends the lights-off command once each time it is raised |
| 3 | Red | On / off |
| 4 | Green | On / off |
| 5 | Blue | On / off |
| 6 | Strobe | On / off |

The machine has no separate off command for each colour. When a colour or strobe channel is lowered, the firmware turns all lights off and then turns the remaining active ones back on.

## Installation

### Wiring diagram

![Wiring diagram](docs/wiring-diagram.png)

[SVG version](docs/wiring-diagram.svg) · [Versione italiana](docs/schema-collegamento.png)

| Main board | Converter | Signal |
| :--- | :--- | :--- |
| P2 `+` | U6 pin 1 (square pad) | +12 V |
| P2 `-` | U6 pin 2 | GND |
| P6 centre pin (`DO`) | U7 pin 2 | DATA |
| P6 outer pins (`+5V`, `GND`) | U7 pins 1 and 3 | Not connected on the converter |

### 1. Record the remote control codes

Do this **before** removing the RF receiver. See [Adapting the RF codes](#adapting-the-rf-codes).

### 2. Locate the connectors on the main board

Unplug the machine and open it. The connectors you need are **P6** (marked 无线接收, "wireless receiver") and **P2** (`12V`). Keep clear of the mains section.

![Main board with P2 and P6 highlighted](docs/images/01-main-board.jpg)

### 3. Remove the RF receiver

Unplug the 3-wire cable from the RF receiver module and remove the module. Leave the other end of the cable connected to P6: it will carry the data signal to the converter.

<img src="docs/images/02-rf-receiver.jpg" alt="RF receiver module to remove" width="480">

### 4. Fit the 12 V connector

On the tested board, P2 is supplied without a connector. Solder a 2-pin JST XH header to it, following the outline printed on the board.

### 5. Connect the converter

1. Plug the 3-wire cable from P6 into **U7**. Check that the centre wire is the one marked `DO` on the RF receiver.
2. Make a 2-wire cable from **P2** to **U6**.
3. **With the machine unplugged**, check the cable with a multimeter in continuity mode: P2 `+` must reach U6 pin 1 and P2 `-` must reach U6 pin 2.

> [!WARNING]
> Reversing the 12 V supply can destroy the converter. Pre-made JST cables do not all use the same wire order.

![Converter connectors](docs/images/03-converter.jpg)

### 6. Mount the board

Fix the XLR connector to the enclosure. Keep the board and its cables away from the heater, the pump and the mains wiring, and make sure the underside cannot touch metal. If you use an ESP32-C3 module with an antenna connector, an external antenna improves Wi-Fi range from inside the metal case.

![XLR connector mounted on the smoke machine](docs/images/04-xlr-mounted.jpg)

### 7. Set the termination

Fit the jumper on **P1** only if the machine is the last fixture on the DMX line.

## Firmware

### Requirements

- Arduino IDE
- **ESP32 core by Espressif Systems, version `2.0.17`**. Newer versions are not compatible with the DMX library used here.

| Library | Author |
| :--- | :--- |
| `esp_dmx` 4.1 | Mitch Weisbrod (someweisguy) |
| `ESPAsyncWebServer` | me-no-dev |
| `rc-switch` | sui77 |

`Preferences`, `DNSServer` and `WiFi` are included in the ESP32 core.

### Upload

1. Open the `.ino` file in [`src/`](src/).
2. Enter your remote control codes, as described in [Adapting the RF codes](#adapting-the-rf-codes).
3. Select **ESP32C3 Dev Module** and set these options:

   | Option | Value |
   | :--- | :--- |
   | USB CDC On Boot | Enabled |
   | Flash Size | 4MB |
   | Partition Scheme | Default 4MB with spiffs |

4. Connect the board by USB and upload.

> [!IMPORTANT]
> Program the board with U6 disconnected and outside the machine. Do not power it from USB and from the smoke machine at the same time.

## Configuration

1. Connect a phone or computer to the board's Wi-Fi network.

   | Setting | Default |
   | :--- | :--- |
   | SSID | `SMOKE_MACHINE` |
   | Password | `smoke123` |

2. The setup page opens automatically. If it does not, go to `http://192.168.4.1`.
3. Set the DMX start address.
4. Change the default password before using the machine in public. It must have at least 8 characters.

<img src="docs/Settings.png" alt="Web configuration page" width="320">

## Adapting the RF codes

The codes below belong to the remote used during development. Yours may be different.

| Command | Code | Constant in the sketch |
| :--- | :--- | :--- |
| Smoke on | `1469186558` | `CODICE_FUMO` |
| Smoke off | `1469187068` | `CODICE_FUMO_OFF` |
| Red | `1469187323` | `CODICE_ROSSO` |
| Green | `1469187578` | `CODICE_VERDE` |
| Blue | `1469187833` | `CODICE_BLU` |
| Strobe | `1469190383` | `CODICE_STROBO` |
| Lights off | `1469195483` | `CODICE_LIGHT_OFF` |

The codes use `rc-switch` protocol 1 with a length of 32 bits. To read them from your remote, use an RF sniffer such as [RF-Sniffer-Replayer](https://github.com/bocaletto-luca/RF-Sniffer-Replayer) by Luca Bocaletto. Then replace the constants at the top of the sketch. If your remote uses a different protocol or length, also change `PROTOCOLO` and `BIT_LENGTH`.

## Hardware

### Schematic

![Schematic](docs/Smoke-machine-DMX-Converter.png)

### Production files

| File | Contents |
| :--- | :--- |
| [`PCB/PCB_Smoke-machine-DMX-converter.zip`](PCB/PCB_Smoke-machine-DMX-converter.zip) | Gerber and drill files |
| [`PCB/Smoke-machine-DMX-converter.csv`](PCB/Smoke-machine-DMX-converter.csv) | Bill of materials |
| [`docs/3d/Smoke_Machine_DMX_Converter.glb`](docs/3d/Smoke_Machine_DMX_Converter.glb) | 3D model |

The board has two layers and measures 50.3 × 66 mm.

| Top | Bottom |
| :---: | :---: |
| ![Top view](docs/images/render-top.jpg) | ![Bottom view](docs/images/render-bottom.jpg) |

### Bill of materials

| Ref. | Component | Qty | Function |
| :--- | :--- | :---: | :--- |
| U1 | ESP32-C3 SuperMini | 1 | Microcontroller and Wi-Fi |
| U2 | XLR-09W-P, 3-pin male, PCB mount | 1 | DMX input |
| U3 | MAX3485 (DIP-8) | 1 | 3.3 V RS-485 transceiver |
| U4 | HT-6N137 (DIP-8) | 1 | Data signal isolation |
| U5 | B0505S-1WL | 1 | Isolated 5 V supply |
| U6 | JST XH, 2-pin, 2.54 mm | 1 | 12 V input |
| U7 | JST XH, 3-pin, 2.54 mm | 1 | Data output |
| U8 | CN3903 5 V buck module | 1 | 12 V to 5 V conversion |
| P1 | 1×2 pin header, 2.54 mm, with jumper | 1 | Termination selector |
| R1 | 1 kΩ | 1 | Series resistor, DMX receive line |
| R2 | 220 Ω | 1 | Optocoupler LED current limiting |
| R3 | 4.7 kΩ | 1 | Data output pull-up |
| R4 | 120 Ω | 1 | DMX termination |
| C1, C2 | 100 nF | 2 | Decoupling |

You also need a 2-pin JST XH header for P2 on the main board and a 2-wire JST XH cable.

> [!NOTE]
> The isolation separates the DMX line from the machine's low-voltage electronics. It is not certified as protection against mains voltage.

## Troubleshooting

| Problem | What to check |
| :--- | :--- |
| No Wi-Fi network | Polarity and continuity of the P2 to U6 cable |
| Machine ignores DMX | Start address, XLR wiring (1 GND, 2 Data −, 3 Data +), RF codes in the sketch |
| Intermittent response | P1 jumper: fitted on the last fixture only |
| Sketch does not compile | ESP32 core version must be `2.0.17` |

The serial monitor at 115200 baud shows every command that is sent.

## License

Released under the [MIT License](LICENSE).

Designed by **CrossRoad LAB**
