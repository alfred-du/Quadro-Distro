# Connector Pinouts

Every connector on Quadro Distro is an Amass **XT30PW-M** through-hole connector
(`XT30PW-M30.G.Y`, LCSC `C431092`). All three share the same footprint and
2-pin (+ / −) layout; they differ only in what node they connect to. Polarity
follows the silkscreen `+` / `−` markers on the board.

## `VIN` — Power input

Battery input on the first board in a chain, or the upstream board's `BOUT` on
subsequent boards.

| Field            | Value           |
| ---------------- | --------------- |
| Type             | XT30PW-M (TH)   |
| Manufacturer P/N | `XT30PW-M30.G.Y`|
| LCSC P/N         | `C431092`       |

| Pin | Signal |
| --- | ------ |
| +   | Battery + (3S LiPo, ≈11.1 V nominal) |
| −   | GND |

## `VOUT` — Regulated output

The buck-regulated rail. Voltage is set by the swappable feedback resistor `R1`
(56 kΩ → 5.1 V for the Raspberry Pi; 68 kΩ → 6.0 V for the MG90S servos). See
[`specifications.md`](specifications.md) for the divider math.

| Field            | Value           |
| ---------------- | --------------- |
| Type             | XT30PW-M (TH)   |
| Manufacturer P/N | `XT30PW-M30.G.Y`|
| LCSC P/N         | `C431092`       |

| Pin | Signal |
| --- | ------ |
| +   | Regulated output (5.1 V or 6.0 V) |
| −   | GND |

## `BOUT` — Battery pass-through

A straight electrical extension of `VIN` (raw, unregulated battery). Wire this to
the `VIN` of the next board in the chain so a single battery feeds multiple
regulator boards.

| Field            | Value           |
| ---------------- | --------------- |
| Type             | XT30PW-M (TH)   |
| Manufacturer P/N | `XT30PW-M30.G.Y`|
| LCSC P/N         | `C431092`       |

| Pin | Signal |
| --- | ------ |
| +   | Battery + (same node as `VIN`, unregulated) |
| −   | GND |

> `BOUT` is unfused and carries the full battery voltage and current. Size
> upstream wiring and any inline protection for the combined load of all chained
> boards.

## Feedback Resistor (no connector — for reference)

| Designator | Function                  | Footprint                          | Value |
| ---------- | ------------------------- | ---------------------------------- | ----- |
| `R1`       | Buck feedback top resistor (sets `VOUT`) | `RES-TH_BD2.7-L6.2-P10.20-D0.4` (axial TH, 10.16 mm pitch) | 56 kΩ (5.1 V) / 68 kΩ (6.0 V) |
| `R2`       | Buck feedback bottom resistor | `R0402` | 10 kΩ |
