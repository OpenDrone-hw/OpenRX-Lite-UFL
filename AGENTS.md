# OpenRX Lite-UFL

Open-source 2.4 GHz ExpressLRS receiver. An ESP32-C3 controls an SX1281 radio;
the ELRS link terminates in a U.FL connector, while a separate ceramic antenna
serves the ESP32-C3 Wi-Fi interface.

## Architecture

The ESP32-C3 (U1) runs ExpressLRS, communicates with the flight controller over
UART0/CRSF, and drives the WS2812B status LED (D1). The SX1281 (U3) uses SPI and
a 52 MHz TCXO. Its 2.4 GHz RFIO passes through the 2450FM07D0034T filter (FL1)
to U.FL connector J1; there is no PA, LNA or RF switch. The
2450AT18A100E antenna (AE1, net `WIFI`) belongs only to the ESP32-C3 Wi-Fi
interface used for flashing and configuration.

## Power

```text
5V pad (TP3)
└── TLV75533PDQNR (U2), 3.3 V
    ├── ESP32-C3 (U1) and status LED (D1)
    └── SX1281 (U3) and 52 MHz TCXO (OSC1)
```

## Key parts

| Function | Ref | Part | LCSC | Note |
|---|---|---|---|---|
| MCU | U1 | ESP32-C3 | | QFN-32 |
| 3.3 V LDO | U2 | TLV75533PDQNR | C2861882 | 500 mA |
| 2.4 GHz radio | U3 | SX1281IMLTRT | C2151551 | |
| 2.4 GHz filter | FL1 | 2450FM07D0034T | C2651081 | |
| ELRS connector | J1 | U.FL-R-SMT-1(80) | C88374 | 50 ohm |
| Wi-Fi antenna | AE1 | 2450AT18A100E | C89334 | ESP32-C3 only |
| Radio TCXO | OSC1 | OW7EL89CENUNFAYLC-52M | C22434896 | 52 MHz |
| MCU crystal | X1 | CJ17-400001010B20 | C2875272 | 40 MHz |
| Status LED | D1 | XL-1010RGBC-WS2812B | C5349953 | |

## Connectors and I/O

| Pad | Net | ESP32-C3 | Function |
|---|---|---|---|
| RX (TP1) | U0RXD | GPIO20 | CRSF telemetry from the controller |
| TX (TP2) | U0TXD | GPIO21 | CRSF channel data to the controller |
| 5V (TP3) | +5V | - | Supply input |
| GND (TP4) | GND | - | Ground |
| BOOT (TP5) | BOOT | GPIO9 | UART download mode when held low at power-up |

Radio SPI is SCK/MOSI/MISO on GPIO6/4/5; NSS/RST/BUSY/DIO1 are GPIO7/2/3/1.
The RGB status LED is GPIO8 in GRB order.

## Layout rules

Preserve the short 50-ohm SX1281-to-filter-to-U.FL path and its ground-via
fence. The Wi-Fi antenna AE1 has no copper keepout: the board is too small for
one, and Wi-Fi only serves configuration. Keep the external ELRS antenna away from the
on-board Wi-Fi antenna in the product installation.

## Firmware

ExpressLRS. Version, target and how to update: [README](README.md#firmware), the
one place. The target file is in
[OpenRX `firmware/`](https://github.com/OpenDrone-hw/OpenRX/tree/main/firmware): the
upstream layout `Generic C3 2400`, with pins and power. Regions:
[README](README.md#specifications).

## Repo

| | |
|---|---|
| Maintainer | @bastian2001 |
| KiCad project | `hardware/OpenRX-Lite-UFL.kicad_pro` |
| Root schematic | `hardware/OpenRX-Lite-UFL.kicad_sch`; radio/core sheet `hardware/esp32c3_sx1281_lite.kicad_sch` |
| Board | `hardware/OpenRX-Lite-UFL.kicad_pcb` |
| Local library | `hardware/lib.pretty/` and `hardware/lib.3dshapes/`, nickname `OpenRX-Shared`; `shared/libs/` keeps old model paths working |
| Shared library | `hardware/KiCad-Library/`, submodule of [OpenDrone-hw/KiCad-Library](https://github.com/OpenDrone-hw/KiCad-Library), nickname `OpenDrone`; exact component datasheets resolve through the project text variable `OPENDRONE_LIB` |
| Design rules | `hardware/OpenRX-Lite-UFL.kicad_dru` |
| Firmware target | [OpenDrone-hw/OpenRX `firmware/`](https://github.com/OpenDrone-hw/OpenRX/tree/main/firmware) |

## Environment

```sh
kicad-cli sch erc hardware/OpenRX-Lite-UFL.kicad_sch
kicad-cli pcb drc --schematic-parity --refill-zones hardware/OpenRX-Lite-UFL.kicad_pcb
kicad-cli sch export netlist --format kicadsexpr -o /tmp/OpenRX-Lite-UFL.net hardware/OpenRX-Lite-UFL.kicad_sch
```

## Rules

The [OpenDrone board rules](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#board-rules) apply. Only what differs for this board is listed here.

## Revisions

Per revision, with what changed: [releases](https://github.com/OpenDrone-hw/OpenRX-Lite-UFL/releases).
