# SimpleLDOConverter

Compact **+5V to +3V3 LDO regulator** board designed in Altium Designer / Altium 365 using the **MIC5317-3.3YM5-TR** regulator and **SM02B-GHS-TB(LF)(SN)** connectors.

## Repository Layout

- `hardware/` — Altium source project files (`SimpleLDOConverter`)
- `docs/` — Schematic PDF (`Schematic PDF_[No Variations].pdf`)
- `manufacturing/gerber/` — Extracted Gerber files (`Gerber for PCB2.PcbDoc`)
- `manufacturing/bom/` — Bill of Materials (`BOM_[No Variations].csv`)

## Key Notes

- **Input / Output:** +5V input regulated to +3V3 output with 1uF decoupling capacitors (`C1`, `C2`).
- **Status:** Initial export upload; verify `NC` and mounting-pin rules before ordering boards.