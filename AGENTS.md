# OpenRX Lite-UFL

Open-source 2.4 GHz ExpressLRS receiver. An ESP32-C3 controls an SX1281 radio;
the ELRS link terminates in a U.FL connector, while a separate ceramic antenna
serves the ESP32-C3 Wi-Fi interface.

Incutec team agents: read `~/Incutec/AGENTS.md` (or `$INCUTEC_WORKSPACE/AGENTS.md`) first.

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

Preserve the short 50-ohm SX1281-to-filter-to-U.FL path, its ground-via fence,
and the Wi-Fi antenna keepout. Keep the external ELRS antenna away from the
on-board Wi-Fi antenna in the product installation.

## Firmware

ExpressLRS target `opendrone.rx_2400.lite_ufl` (firmware
`Unified_ESP32C3_2400_RX`, platform `esp32-c3`, minimum version 4.1.0): the
`Generic C3 2400` layout. Upload methods are UART, Wi-Fi and Betaflight
passthrough. The definition lives in [OpenDrone-hw/OpenRX
`firmware/`](https://github.com/OpenDrone-hw/OpenRX/tree/main/firmware), the
one source for all OpenRX boards; this repository keeps no copy.

The standard layout lists a 13 dBm SX1281 setting. The
[EU target](https://github.com/OpenDrone-hw/OpenRX/blob/main/firmware/targets-incutec.json)
(`lite_ufl_eu`, Incutec releases only) uses 5 dBm with
`Regulatory_Domain_EU_CE_2400`.

The [Lite with an on-board ELRS antenna](https://github.com/OpenDrone-hw/OpenRX-Lite) uses
`opendrone.rx_2400.lite`. Both standard layouts share the same pins. ExpressLRS
[writes the product and Lua names](https://github.com/ExpressLRS/ExpressLRS/blob/4.1.0/src/python/UnifiedConfiguration.py#L38-L46)
from the selected target into the image.

## Repo

| | |
|---|---|
| Maintainer | @bastian2001 |
| KiCad project | `hardware/OpenRX-Lite-UFL.kicad_pro` |
| Root schematic | `hardware/OpenRX-Lite-UFL.kicad_sch`; radio/core sheet `hardware/esp32c3_sx1281_lite.kicad_sch` |
| Board | `hardware/OpenRX-Lite-UFL.kicad_pcb`, 6 layers, 1.0 mm |
| Local library | `hardware/lib.pretty/` and `hardware/lib.3dshapes/`, nickname `OpenRX-Shared` retained by the design; `shared/libs/OpenRX-Shared.3dshapes` is a compatibility link for embedded legacy model paths |
| Shared library | `hardware/KiCad-Library/`, submodule of [OpenDrone-hw/KiCad-Library](https://github.com/OpenDrone-hw/KiCad-Library), nickname `OpenDrone`; exact component datasheets resolve through the project text variable `OPENDRONE_LIB` |
| Design rules | `hardware/OpenRX-Lite-UFL.kicad_dru` |
| Board setup | 0.09 mm clearance and track, via 0.35 on 0.20 drill |
| Firmware target | [OpenDrone-hw/OpenRX `firmware/`](https://github.com/OpenDrone-hw/OpenRX/tree/main/firmware) |

## Parts and datasheets

- **Per-repository part index:** `hardware/OpenRX-Lite-UFL.kicad_sch` and its
  listed sub-sheet are authoritative for what this board fits. Export the
  netlist with the command below when a script-readable board index is needed;
  do not maintain a second hand-written BOM.
- **Proven shared parts:**
  `hardware/KiCad-Library/PARTS-USED.md` is the catalogue index. Its `Boards`
  column identifies every repository using each LCSC part; filter it for
  `OpenRX-Lite-UFL` to get this repository's proven shared-part view.
- **Local-only parts:** inspect `hardware/lib.pretty/` and
  `hardware/lib.3dshapes/`, then verify supplier fields in the board
  schematic. Do not duplicate a shared part or datasheet.

## Environment

```sh
kicad-cli sch erc hardware/OpenRX-Lite-UFL.kicad_sch
kicad-cli pcb drc --schematic-parity --refill-zones hardware/OpenRX-Lite-UFL.kicad_pcb
kicad-cli sch export netlist --format kicadsexpr -o /tmp/OpenRX-Lite-UFL.net hardware/OpenRX-Lite-UFL.kicad_sch
```

This board has no board-specific scripts; any it gets go in a `tools` folder under `hardware`.

## Rules

The [Board rules](#board-rules) at the end of this file apply, a CI-checked copy of the [hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules) section. Only what differs for this board is listed here.

## Revisions

| Rev | Date | Change |
|---|---|---|
| rev2.4 | 2026-12-20 | Tied U3 pin 5 (GND) to GND. Outline 10.6 x 11.8 mm: 0.3 mm added on the top, left and right edges, the castellated edge unchanged. Removed footprint silkscreen except the D1 pin-1 dot. |
| rev2.3 | 2026-11-12 | Removed ground connections on U1 GPIO10 and OSC1 DNC. Assigned the castellated pad segments to their nets. |
| rev2.2 | 2026-09-15 | Added LCSC fields for placed parts. The PCB title block reads `rev2`. |
| rev2.1 | 2026-08-14 | Fab set re-exported. Corrected the J1 LCSC field. Updated renders and schematic PDF. |
| rev2 | 2026-08-12 | Updated routing. |
| rev1 | 2026-03-23 | First released OpenRX Lite-UFL design. |

## By task

- Render the board for the README: `$KPY <hardware-tooling>/hardware/kicad/render_board.py hardware/OpenRX-Lite-UFL.kicad_pcb --outdir images`, KiCad closed.

## Board rules

The same in every board repository, checked in CI. Edit only in
[hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules).

- **Never text-edit** `.kicad_sch`, `.kicad_pcb` or `.kicad_dru`. Use KiCad or
  the pcbnew API. kicad-skip loses KiCad 10 content: use a full S-expression
  parser, `kicad-cli sch upgrade --force`, then an ERC and netlist diff.
- **Close KiCad** before a script writes: it overwrites files on save and
  reads the library tables only at start.
- **Agents edit metadata only** (part numbers, datasheet links, text
  variables). They never change nets, wiring, routing, placement, footprints
  or a value that changes the circuit: a person does that by hand.
- **One person holds a layout at a time.** KiCad files do not merge: claim it
  on Discord first.
- **Run ERC and DRC** before every pull request, DRC with
  `--schematic-parity --refill-zones`. A new finding type or a higher count
  needs review before merge.
- **Project-local libraries only.** Place parts from `hardware/KiCad-Library`
  first (`PARTS-USED.md`), else import into `hardware/lib` with
  `<hardware-tooling>/hardware/kicad/import_part.py`, never raw `easyeda2kicad` output. A library update is its own reviewed commit, then DRC.
- **No suppliers, prices or quotes** in a repository.

On macOS `kicad-cli` is in `/Applications/KiCad/KiCad.app/Contents/MacOS/` and
`KPY`, KiCad's Python, is
`/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3`.
`<hardware-tooling>` is a checkout of Incutec hardware tooling.
Full guide: [CONTRIBUTING](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md).
