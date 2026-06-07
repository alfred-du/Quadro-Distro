# Datasheets

Manufacturer and LCSC datasheet links for every line in the
[Quadro Distro BOM](../hardware/bom/BOM_Quadro_Distro_V1_2026-06-06.csv). Click
the LCSC part number to reach the LCSC product page; the linked PDF download on
each LCSC page is the canonical datasheet for that part as ordered.

## Active / Power Stage

### Buck converter

| Part | Designator | LCSC | Manufacturer page |
| ------------- | ---- | ----------------------------------------------------------- | ----------------- |
| `TPS565201DDCR` synchronous buck, SOT-23-6 | `U3` | [C327676](https://www.lcsc.com/product-detail/C327676.html) | [TI TPS565201](https://www.ti.com/product/TPS565201) |

> The `TPS565201` regulates its `FB` pin to 0.768 V (typical). Output voltage is
> set by the `R1`/`R2` feedback divider — see
> [`specifications.md`](specifications.md).

### Power inductor

| Part | Designator | LCSC | Manufacturer page |
| --------------- | ---- | ------------------------------------------------------------- | ----------------- |
| `SRN6045TA-3R3Y` 3.3 µH shielded | `L1` | [C3221229](https://www.lcsc.com/product-detail/C3221229.html) | [Bourns SRN6045TA](https://www.bourns.com/products/magnetic-products/shielded-power-inductors) |

## Connectors

### XT30 (power)

| Part | Designators | LCSC | Manufacturer page |
| ---------------------- | ------------------- | ----------------------------------------------------------- | ----------------- |
| `XT30PW-M30.G.Y` male, TH | `VIN`, `VOUT`, `BOUT` | [C431092](https://www.lcsc.com/product-detail/C431092.html) | [AMASS XT30 series](https://www.amassconnect.com/products) |

## Passives

### Feedback resistors

| Part | Value | Designator | LCSC | Manufacturer page |
| ------------------ | ----- | ---- | ----------------------------------------------------------- | ----------------- |
| `CR1/4W-…-ST52` axial TH (swappable) | `R1` placeholder 10 kΩ → **populate 56 kΩ for 5.1 V or 68 kΩ for 6.0 V** | `R1` | [C2894649](https://www.lcsc.com/product-detail/C2894649.html) | [VO / 翔胜 on LCSC](https://www.lcsc.com/brand-detail/VIKING.html) |
| `RC0402FR-0710KL` 10 kΩ 0402, 1% | 10 kΩ | `R2` | [C60490](https://www.lcsc.com/product-detail/C60490.html) | [YAGEO RC series](https://www.yageo.com/en/Product/Index/rchip/r_chip) |

> `R1` is intentionally a through-hole axial part so the output voltage can be
> reconfigured by hand. Source it in whatever value your rail requires (the BOM
> ships a placeholder).

### Capacitors

| Part | Value | Designators | LCSC | Manufacturer page |
| ------------------ | ------ | ----------- | ----------------------------------------------------------- | ----------------- |
| `CL21B104KBCNNNC` | 100 nF 0805 | `C1`, `C2` | [C1711](https://www.lcsc.com/product-detail/C1711.html) | [Samsung MLCC CL21 series](https://product.samsungsem.com/mlcc/MLCC.do) |
| `CL21B106KOQNNNE` | 10 µF 0805  | `C3`, `C4` | [C95841](https://www.lcsc.com/product-detail/C95841.html) | [Samsung MLCC CL21 series](https://product.samsungsem.com/mlcc/MLCC.do) |
| `CL21A226MAYNNNE` | 22 µF 0805  | `C5`, `C6` | [C602037](https://www.lcsc.com/product-detail/C602037.html) | [Samsung MLCC CL21 series](https://product.samsungsem.com/mlcc/MLCC.do) |

## Quick LCSC Cart Reference

For one-shot ordering through LCSC, the part numbers are (quantities are per
single board):

```
C327676  × 1   TPS565201DDCR      (buck converter, U3)
C3221229 × 1   SRN6045TA-3R3Y     (3.3 uH inductor, L1)
C431092  × 3   XT30PW-M30.G.Y     (VIN / VOUT / BOUT)
C60490   × 1   RC0402FR-0710KL    (10 kohm feedback bottom, R2)
C1711    × 2   CL21B104KBCNNNC    (100 nF, C1/C2)
C95841   × 2   CL21B106KOQNNNE    (10 uF, C3/C4)
C602037  × 2   CL21A226MAYNNNE    (22 uF, C5/C6)
R1       × 1   feedback top resistor — 56 kohm (5.1 V) or 68 kohm (6.0 V)
```

> `R1` is not pinned to a fixed LCSC line because its value depends on the target
> rail. Order 56 kΩ for Raspberry Pi boards and 68 kΩ for servo boards (any
> 1/4 W axial through-hole resistor on a 10.16 mm pitch fits the footprint).
