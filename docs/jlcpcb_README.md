# Lumon rev 0.6b — JLCPCB order package

## Files

| File | Upload where |
|---|---|
| `lumon_gerbers.zip` | "Add gerber file" (Gerbers for 4 copper layers, mask, paste, silk, outline + Excellon drills, PTH and NPTH separate) |
| `lumon_bom_jlcpcb.csv` | PCB Assembly → "Add BOM File" (Comment, Designator, Footprint, LCSC Part #) |
| `lumon_cpl_jlcpcb.csv` | PCB Assembly → "Add CPL File" (Designator, Mid X, Mid Y, Layer, Rotation), both sides in one file |
| `../STACKUP.md` | read before ordering; paste the impedance request into the order remark |

Coordinates are in millimetres from the board's bottom-left corner (the same origin as the Gerbers and drill files).

## Board options to select

- Layers **4**, PCB thickness **0.8 mm**, quantity 5 (minimum).
- Impedance control **Yes**, 0.8 mm 4-layer controlled stackup (see STACKUP.md), 90 Ω differential on the USB pairs.
- Via in pad: **epoxy filled and capped** for the 0.20 mm vias in the U5 / U6 / U3 exposed pads.
- Surface finish **ENIG**.
- Min via hole 0.15 mm / 0.30 mm diameter; via covering "tented" for the rest.
- Outer copper 1 oz, inner 0.5 oz.
- Remove order number: "Specify a location" or "Yes" (there is very little free silkscreen).

## Assembly options

- **Assemble both sides** (PCBA type Standard; the 0.35 mm-pitch QFN and double-sided assembly need Standard, not Economic).
- Tooling holes: "Added by JLCPCB". The board is small and has rounded corners, so let them add rails/panelise ("Panel by JLCPCB" with edge rails) if the form asks.
- Confirm parts placement: **Yes** (worth the small fee for this board).

## Check these in the placement preview

The CPL has JLCPCB rotation offsets applied for the SOT-23 family (+180°) and QFN/SON-type packages (+270°), and bottom-side angles are mirrored. Offsets for the special parts could not be verified against JLCPCB's own library, so **look at these three in the preview and correct them there if the dot or outline is wrong**:

| Part | What "right" looks like |
|---|---|
| **U5 ESP32-P4** (bottom) | Pin 1 at the corner nearest the board's top-left when seen from the top side, i.e. at frame-P (13.6, 16.0). The silkscreen dot is next to it. |
| **U8 ESP32-C6-MINI-1** (top) | Antenna end at the board's top edge, right-hand corner; pad 1 at the module's top-left. |
| **J1 USB-C** (top) | Opening faces out of the top edge, body sitting in the cutout. |

Also check: U4 TPS63802 and U3 BQ24074 pin-1 dots, the three diodes D1–D3 (cathode bar), LED D4 (dome faces the top edge), SW1 (knob faces the left edge), mic MK1 (top side, port down over the 0.8 mm hole).

## Parts you must supply or approve

PCBWay is the main assembler for this board (see `../pcbway/README.md`); this package is the JLCPCB alternative. Sourcing was checked on 2026-11-12:

| Part | Status at LCSC/JLC |
|---|---|
| ESP32-P4NRW32X (U5) | LCSC C54540373, 203 in stock (Extended part). |
| USB-TYPE-C-016 (J1) | LCSC C2927036 (DEALON). |
| IM73D122V01XTMA1 (MK1) | LCSC C5563886. |
| APFA3010LSEEZGKQBKC (D4), DM3AT-SF-PEJM5 (J3), TS3USB221ARSER (U2), 2520 inductors | Not confirmed in JLC stock: use Global Sourcing (they come from Digi-Key/Mouser; see the PCBWay BOM notes) or consign. |
| Resistors | The BOM lists Yageo RC0402FR-07 parts; the LCSC column gives the UNI-ROYAL equivalent JLC stocks. |
| Battery (leads soldered to the J2 pads), screws, inserts | Not part of the PCB order. |

Hand work after delivery: solder the battery leads to the two J2 pads on the underside (check polarity against the `+` / `−` silkscreen with a meter first).
