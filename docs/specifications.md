# Quadro Distro Specifications

## Mechanical

| Parameter    | Value |
| ------------ | ----------------------------------------------------------------------------------------------------- |
| Board size   | ≈32 mm × 29 mm (per board outline) |
| Layer count  | 2 (Top + Bottom copper) |
| Substrate    | FR-4 |
| Soldermask   | Top + Bottom |
| Silkscreen   | Top |
| Paste mask   | Top |
| Mounting     | Mounting / via holes per board outline (see `hardware/gerbers/extracted/Gerber_BoardOutlineLayer.GKO`) |
| Design tool  | EasyEDA |
| Revision     | V1 (2026-06-06) |

## Electrical

| Parameter             | Value |
| --------------------- | --------------------------------------------------------------- |
| Input source          | 3S LiPo (≈11.1 V nominal, 12.6 V full charge, ~9.0 V cutoff) |
| Regulator             | TI `TPS565201` synchronous buck converter (`U3`) |
| Feedback reference    | 0.768 V (typical) |
| Inductor              | 3.3 µH shielded power inductor (`L1`, `SRN6045TA-3R3Y`) |
| Output rail (config A)| 5.1 V — Raspberry Pi (`R1` = 56 kΩ) |
| Output rail (config B)| 6.0 V — MG90S servos (`R1` = 68 kΩ) |
| Power input connector | 1× XT30PW-M (`VIN`) |
| Regulated output      | 1× XT30PW-M (`VOUT`) |
| Battery pass-through  | 1× XT30PW-M (`BOUT`) |

## Output Voltage Selection

The `TPS565201` is an adjustable buck converter. It servos its feedback (`FB`)
pin to the internal reference of **0.768 V** by adjusting the duty cycle. The
output voltage is set by the resistor divider from `VOUT` → `FB` → `GND`:

- `R1` — top resistor, `VOUT` to `FB` (**swappable, through-hole**)
- `R2` — bottom resistor, `FB` to `GND` (fixed, `10 kΩ`, 0402)

```
Vout = Vref x (1 + R1 / R2)        with Vref = 0.768 V, R2 = 10 kΩ
R1   = R2 x (Vout / Vref - 1)
```

### Standard configurations

| Target  | Load          | `R1`   | Computed Vout            | Notes |
| ------- | ------------- | ------ | ------------------------ | ----- |
| 5.1 V   | Raspberry Pi  | 56 kΩ  | 0.768 × (1 + 56/10) ≈ **5.07 V** | Within Pi 5 V ±5 % input window |
| 6.0 V   | MG90S servos  | 68 kΩ  | 0.768 × (1 + 68/10) ≈ **5.99 V** | Run near the MG90S upper rating for peak torque |

To hit an arbitrary rail, solve `R1 = 10 kΩ × (Vout / 0.768 − 1)` and round to
the nearest standard value. `R1` uses an axial through-hole footprint
(`RES-TH_BD2.7-L6.2-P10.20-D0.4`, 10.16 mm pitch) so it can be swapped by hand.

## Board Chaining

Each board carries three XT30 ports:

- `VIN`  — power input
- `VOUT` — regulated output (5.1 V or 6.0 V depending on `R1`)
- `BOUT` — raw battery pass-through (electrically the same node as `VIN`)

Because `BOUT` mirrors the input, multiple Quadro Distro boards can be daisy
chained from a single battery:

```
        3S LiPo
          │
          ▼  VIN
   ┌──────────────┐
   │  Board A      │  R1 = 56k  → VOUT = 5.1 V  → Raspberry Pi
   │  (Pi rail)    │
   └──────────────┘
          │  BOUT (raw battery)
          ▼  VIN
   ┌──────────────┐
   │  Board B      │  R1 = 68k  → VOUT = 6.0 V  → MG90S servos
   │  (servo rail) │
   └──────────────┘
```

`BOUT` is unregulated and unfused — it is a straight electrical extension of the
battery input. Size the upstream battery wiring and any inline fusing for the
total current of all chained boards plus their loads.

## Decoupling / Power Stage

| Function          | Designators | Value  |
| ----------------- | ----------- | ------ |
| Input bulk        | `C5`, `C6`  | 22 µF  |
| Input / output    | `C3`, `C4`  | 10 µF  |
| High-frequency    | `C1`, `C2`  | 100 nF |
| Buck inductor     | `L1`        | 3.3 µH |
| Feedback top      | `R1`        | swappable (56 kΩ / 68 kΩ) |
| Feedback bottom   | `R2`        | 10 kΩ  |

> **Thermal note:** the `TPS565201` is a small SOT-23-6 part. At high step-down
> ratios and sustained servo stall currents, keep an eye on package temperature
> and ensure adequate copper pour around `U3` and `L1`.
