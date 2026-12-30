# ESP32 SUNLU S2 Filament Scale

[![CI](https://github.com/fabianwimberger/esp32-sunlu-s2-scale/actions/workflows/ci.yml/badge.svg)](https://github.com/fabianwimberger/esp32-sunlu-s2-scale/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Printed scale for the SUNLU S2 filament dryer that reports the filament left to Home Assistant through ESPHome, using an ESP32-C3 and an HX711.

**[Build guide](docs/build.md)** · [Design notes](docs/design.md) · [Releases](https://github.com/fabianwimberger/esp32-sunlu-s2-scale/releases)

<img src="docs/assembly.gif" width="100%" alt="Render of the scale: the printed parts, load cell, boards and M3 hardware move together from an exploded view, then the assembled scale turns">

> [!WARNING]
> Power the HX711 from **3V3, never 5 V**: at 5 V its data line drives 5 V into the ESP32. There are no overload stops: do not lean on the top, and keep the total load below 4 kg.

## Background

A filament dryer hides the spool, so the only way to know whether a roll will last for the next print is to open the lid and guess. Weighing the whole dryer answers that without opening it: capture the weight once with a fresh spool inside, and everything that disappears afterwards is filament.

The scale is a 180 × 80 mm floating top on a 180 × 100 mm base, 34 mm tall, built around one 5 kg bar load cell. It carries the S2's feet inside a low rim; the dryer's body overhangs it.

## Features

- **Filament remaining** — in grams and percent, counted down from the spool you loaded
- **Calibration from Home Assistant** — three buttons, no reflashing
- **Saved calibration** — zero, gain and spool capture survive reboots and OTA updates; there is no startup tare
- **Stability gate** — captures are rejected while the reading moves over a five-second window
- **Four printed parts, M3 only** — base, top and two click-in board caps; four M3 × 20 screws clamp the cell
- **Parametric CAD** — one OpenSCAD file with assertions for every screw length and clearance
- **Diagnostics** — raw counts, noise range, saved calibration, chip temperature and Wi-Fi signal

## Quick Start

Requirements:

- a SUNLU S2 dryer and Home Assistant
- ESP32-C3 "super mini", one 5 kg bar load cell, one HX711 board, M3 hardware: see the [parts list](docs/build.md#1-parts)
- a 3D printer; PETG
- Python on the computer that flashes the board

1. Print the files in [`printable/`](printable/).
2. [Wire](docs/build.md#3-wire) and [assemble](docs/build.md#4-assemble) the scale.
3. Flash over USB:

```bash
git clone https://github.com/fabianwimberger/esp32-sunlu-s2-scale.git
cd esp32-sunlu-s2-scale

python -m venv .venv
.venv/bin/pip install esphome

.venv/bin/esphome run firmware/scale.yaml
```

4. Join the **Filament Scale Setup** access point, enter your Wi-Fi, then add the discovered device in Home Assistant.
5. [Calibrate](#calibration).

Later updates go over the air:

```bash
.venv/bin/esphome run firmware/scale.yaml --device filament-scale.local
```

## How It Works

```mermaid
flowchart LR
  D([Dryer<br/>and spool]):::ext --> C[Load cell<br/>5 kg bar]
  C --> X[HX711<br/>amplifier]
  X --> E[ESP32-C3<br/>median filter]
  E -->|ESPHome API| H([Home Assistant<br/>filament left]):::out
  classDef default fill:#868d8614,stroke:#868d86
  classDef ext stroke:#868d86,stroke-dasharray:4 3
  classDef out fill:#3f8fd666,stroke:#3f8fd6
```

- The cell is a cantilever, clamped to the base at its cable end and to the top at the other. Nothing else connects the two, so every gram on the top passes through the cell.
- `filament remaining = gross mass − (dryer + empty spool)`
- The weight is the median of the last 25 samples (one every 200 ms), so a short pull on the filament does not show. It is published every 5 seconds; real changes appear within about 8 seconds.
- The design target is ±10 g. Cable tension, filament pull during a print, heat and plastic creep all shift the reading, so treat it as a trend while printing.

## Calibration

Warm up for ten minutes with the cables in their final routing, and wait ten seconds after each load change. Each button answers in **Setup message**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/home-assistant-dark.webp">
  <img src="docs/home-assistant-light.webp" width="70%" alt="Home Assistant device page of the scale: 640 g of filament left, 64 %, the three capture buttons and the diagnostic values">
</picture>

<sub>The firmware running on a simulated load.</sub>

1. Clear the top and press **1 Capture empty platform**. This saves the zero.
2. Set **Calibration mass**, put the reference object on the center of the top and press **2 Capture calibration mass**. This saves the counts per gram.
3. Put the dryer on with a full spool, set **Full filament mass** and press **3 Capture dryer with full spool**. This saves the weight of the dryer and empty spool.

Repeat step 3 for every new spool, because empty spools differ in weight. The [build guide](docs/build.md#6-calibrate) has the full procedure and the [accuracy checks](docs/build.md#7-verify).

## Configuration

### Firmware

Substitutions at the top of `firmware/scale.yaml`:

| Variable | Default | Description |
|---|---|---|
| `device_name` | `filament-scale` | ESPHome node name / hostname |
| `friendly_name` | `Filament Scale` | Display name in Home Assistant |
| `dout_pin` | `GPIO4` | HX711 DT / DOUT |
| `clock_pin` | `GPIO3` | HX711 SCK / CLK |

The config ships without API encryption or an OTA password; add both before using it on a shared network.

### Home Assistant

| Entity | Default | Description |
|---|---|---|
| Full filament mass | 1000 g | Filament on the spool when step 3 is pressed |
| Calibration mass | 1000 g | Mass of the reference object used in step 2 |
| Calibration noise limit | 1000 counts | Largest raw range over five seconds that steps 1 and 2 accept |

### CAD

Parameters at the top of `cad/scale.scad` adapt the print to other hardware:

| Variable | Default | Description |
|---|---|---|
| `platform_length`, `platform_width` | `180`, `80` | Top; the rim leaves 175 × 75 mm for the dryer's feet |
| `cell_hole_spacing`, `cell_hole_end` | `15`, `5` | Hole pattern of the 80 × 12.7 × 12.7 mm cell |
| `fixed_side` | `-1` | End of the cell that is clamped to the base |
| `esp32_pcb`, `hx711_pcb` | measured | Board sizes the pockets are cut for |
| `esp32_wire_zone` | `[3.6,14.4]` | Where the ESP32 cap is notched for wires, from the USB edge |

To change the CAD:

```bash
make meshes   # export printable/*.stl from cad/scale.scad
make images   # re-render the pictures in docs/ (OpenSCAD, Blender, jpegtran)
make check    # host tests, mesh checks, ESPHome config validation
```

Independent project, not affiliated with SUNLU.

## License

[MIT](LICENSE) for this repository's firmware configuration, CAD, printable parts and documentation.

Compiled firmware is a combined work: `firmware/scale.yaml` links the ESPHome C++ runtime, which ESPHome publishes under GPLv3, on top of ESP-IDF. Firmware binaries are therefore conveyed under GPLv3. The verbatim ESPHome license text is in [firmware/ESPHome-LICENSE.txt](firmware/ESPHome-LICENSE.txt) (ESPHome 2026.12.1) and is attached to firmware releases alongside `firmware.ota.bin`; the corresponding source is this repository at the release tag plus ESPHome itself.

### Third-Party Licenses

| Component | License |
|---|---|
| [ESPHome](https://github.com/esphome/esphome) C++ runtime | GPLv3 |
| ESPHome Python tooling | MIT |
| [ESP-IDF](https://github.com/espressif/esp-idf) | Apache-2.0 |
