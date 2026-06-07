# Quadro Distro

**3S LiPo step-down power board with a swappable output rail (5.1 V / 6.0 V)**

_Built for Quadro (quadruped robot) · Designed in EasyEDA · Revision V1_

![3D Render](images/3Drender.png)

## Overview

Quadro Distro is the on-board power supply for the Quadro quadruped robot. A
single [TI `TPS565201`](https://www.ti.com/product/TPS565201) synchronous buck
converter steps a 3S LiPo battery (≈11.1 V nominal, 12.6 V full charge) down to
one regulated rail. The board is intentionally minimal and built around **one
swappable feedback resistor (`R1`)** so that a single PCB order can serve two
different jobs in the robot:

- **5.1 V** — clean supply for the Raspberry Pi
- **6.0 V** — higher rail for the MG90S servos, run hot for maximum torque

Each board has three XT30 ports: a battery/regulated **input** (`VIN`), the
**regulated output** (`VOUT`), and a **battery pass-through** (`BOUT`) that
propagates the raw battery voltage to the next board in the chain. The first
board is fed straight from the battery; the second board takes its input from
the first board's `BOUT`, so a single battery cleanly fans out into both the
5.1 V Pi rail and the 6.0 V servo rail using two copies of the same PCB.

## Why a swappable resistor?

Fab houses ship PCBs in batches (typically a minimum of 5). Rather than spinning
two separate designs — one for the Pi rail and one for the servo rail — Quadro
Distro exposes the buck converter's feedback divider top resistor as a single
through-hole part (`R1`). Populate `R1` with one value to get 5.1 V, another to
get 6.0 V. One PCB order, both supplies, no redesign.

The `TPS565201` regulates its feedback node to **0.768 V** (typical). With the
bottom resistor fixed at `R2 = 10 kΩ`, the output is:

```
Vout = 0.768 V x (1 + R1 / R2)
```

| Target rail | Load            | `R1` (top, swappable) | `R2` (bottom, fixed) | Actual Vout |
| ----------- | --------------- | --------------------- | -------------------- | ----------- |
| 5.1 V       | Raspberry Pi    | 56 kΩ                 | 10 kΩ                | ≈5.07 V     |
| 6.0 V       | MG90S servos    | 68 kΩ                 | 10 kΩ                | ≈5.99 V     |

`R1` is a standard 1/4 W axial through-hole resistor (`RES-TH_BD2.7-L6.2-P10.20`)
so it can be swapped by hand without hot air or a fine-pitch iron. See
[`docs/specifications.md`](docs/specifications.md) for the full divider math and
how to pick `R1` for any other target voltage.

## Features

* **Single swappable feedback resistor (`R1`)** — one PCB layout covers both the
  5.1 V Raspberry Pi rail and the 6.0 V servo rail; just change one through-hole part
* **`TPS565201` synchronous buck** (`U3`) — wide-input, high-efficiency step-down
  from 3S LiPo with an integrated high/low-side FET
* **Battery pass-through (`BOUT`)** — propagates raw battery voltage to the next
  board so one battery feeds a chain of regulators
* **All-XT30 power interface** (`VIN` / `VOUT` / `BOUT`) — keyed, high-current,
  solder-free mating with the rest of the robot's wiring
* **Through-hole power connectors + hand-swappable `R1`** — field-serviceable
  with a basic soldering iron, no reflow required

## Repository Layout

```
Quadro Distro/
├── README.md
├── LICENSE
├── docs/
│   ├── specifications.md       Electrical and mechanical specs + Vout selection math
│   ├── connector-pinouts.md    Per-connector pinout reference
│   └── datasheets.md           BOM with manufacturer / LCSC datasheet links
├── images/
│   ├── 3Drender.png            3D render of the assembled board
│   └── PCB.png                 2D top-view render
└── hardware/
    ├── bom/
    │   └── BOM_Quadro_Distro_V1_2026-06-06.csv
    ├── assembly/
    │   └── PickAndPlace_PCB_Quadro_Distro_V1_2026-06-06.csv   Component placement (CPL)
    └── gerbers/
        ├── Gerber_Quadro_Distro_V1_PCB_Quadro_Distro_V1_2026-06-06.zip   Fab-ready archive
        └── extracted/                                                     Individual layer files
```

## Manufacturing

For PCB fabrication, upload
`hardware/gerbers/Gerber_Quadro_Distro_V1_PCB_Quadro_Distro_V1_2026-06-06.zip`
directly to JLCPCB / PCBWay / your fab of choice. The archive contains all
required copper, soldermask, silkscreen, paste, outline, and drill layers.

For assembly, the component placement file is at
`hardware/assembly/PickAndPlace_PCB_Quadro_Distro_V1_2026-06-06.csv`. For
component sourcing, the parts list is at
`hardware/bom/BOM_Quadro_Distro_V1_2026-06-06.csv` — every line includes an LCSC
part number for direct ordering. Datasheet links for each component are collected
in [`docs/datasheets.md`](docs/datasheets.md).

> **Remember to choose `R1` per board.** The BOM ships a placeholder value; load
> 56 kΩ for a 5.1 V Pi board and 68 kΩ for a 6.0 V servo board.

## Documentation

* [Specifications](docs/specifications.md) — electrical limits, buck converter
  details, output-voltage selection math
* [Connector pinouts](docs/connector-pinouts.md) — designators, footprints, and
  pin assignments for `VIN` / `VOUT` / `BOUT`
* [Datasheets](docs/datasheets.md) — links to manufacturer datasheets for every
  BOM line

## Board

![PCB Top View](images/PCB.png)

## Tooling

Schematic and PCB layout were authored in EasyEDA. Source project files live in
EasyEDA cloud; the gerber, BOM, and pick-and-place exports in this repository are
the canonical fab/assembly artifacts.

## License

The hardware design files in this repository are released under the
[CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (`CERN-OHL-P-2.0`).
