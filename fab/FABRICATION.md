# Fabrication and assembly (Rev 2A)

These files are ready to order from JLCPCB. Another fab can be used if it matches the stackup and via process below. At 50 Gb/s these settings are part of the design: a board built on a different stackup or with fab-default vias will not perform like the simulated one.

| File | Content |
|---|---|
| `Gerber_Rev2A.zip` | Gerbers and drill files (EasyEDA Pro export) |
| `BOM_Rev2A.xlsx` | Bill of materials with manufacturer and LCSC part numbers |
| `PickAndPlace_Rev2A.csv` | Component centroids (mm) |
| `Rev2A_3D.step.zip` | Assembled 3D model (STEP) |

## PCB order settings

| Setting | Value | Why |
|---|---|---|
| Layers / thickness | 6 layers, 1.2 mm | |
| Stackup | **JLCPCB `JLC06121H-3313`**, 1 oz outer / 0.5 oz inner | The 85 Ω pairs (`w = 0.1782 mm`, `s = 0.200 mm`) are solved against this pressed stackup |
| Impedance control | **Not needed** | The trace widths are already solved for 85 Ω on this stackup. Order it only if you need tested impedance (85 Ω differential on L1/L6); the fab may then adjust the widths. Don't rely on it to keep the via pads unchanged |
| Via process | **Epoxy-filled and capped via-in-pad (VIPPO)**, `0.20 mm` drill / `0.35 mm` pad | Signal vias sit in the connector pads. Larger pads add capacitance at the launch |
| Surface finish | **OSP** | Flat pads for the fine-pitch connectors, and no nickel layer |
| Soldermask | **Green** recommended | White mask adds about 0.4 dB of loss at 25 GHz (see [SIGNAL_INTEGRITY.md](../docs/SIGNAL_INTEGRITY.md)) |
| Production file confirmation | **On** | Lets you audit the fab's CAM edits before production |

Board size: `49.33 × 48.09 mm`.

### Order note

> Do not enlarge or shrink any via pad on any layer, inner layers included. Inner-layer non-functional pads are intentionally removed on signal vias; please do not add them back, and preserve the exact L2 pad cutouts and L2–L5 oval antipads.

### CAM check

When the fab returns its modified production Gerbers, open them and confirm:

- Via pads are still `0.35 mm` on every layer, not enlarged.
- The inner layers have no pads at the 72 RX/REFCLK signal vias, and each RX pair has its `1.22 × 0.62 mm` oval antipad on L2–L5.
- The `0.88 × 1.20 mm` L2 cutouts under the connector signal pads are unchanged.

Reject or query any change to these features. Each one moves the launch impedance.

## Assembly

| Ref | Part | Note |
|---|---|---|
| GPU0, GPU1 | NVLink receptacle | Top side. Two unplated `1.1 mm` locator holes and three plated hook slots |
| Y1 | Epson `SG3225VEN 156.250000M-CJGA3` | 156.25 MHz LVDS oscillator, 3.3 V |
| U1 | Microchip `SY75602ATWL-TR` | 1:2 LP-HCSL clock buffer, 85 Ω outputs |
| C, R, LED | See BOM | 0402 / 0603 passives, power-good LED |

The clock circuit powers up from `3V3` on the GPU0 connector. On an A100 PCIe only the middle NVLink connector supplies power and receives the reference clock, so the same fully assembled board works in all three positions.

Clean flux residue before packing.
