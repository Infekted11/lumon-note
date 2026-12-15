# Lumon rev 0.6b — PCBWay PCB + assembly order

Upload these four files on PCBWay's "Attach Your Gerber Files" step:

| Upload button | File |
|---|---|
| Upload Gerbers file | `lumon_gerbers.zip` (4 copper layers, mask, paste, silk, outline, Excellon drills) |
| Parts List (BOM) Upload | `lumon_BOM_PCBWay.xlsx` (PCBWay's BOM template layout; sourcing notes in the last column) |
| Upload Centroid file | `lumon_Centroid_PCBWay.xlsx` (same data as `lumon_Centroid_PCBWay.txt`, both sides, mm) |
| Upload assembly other files | `lumon_Assembly_Drawing.pdf` (page 1 top side, page 2 bottom side mirrored; red dot = pin 1) |

`STACKUP.md` goes in the order notes. The `.csv` files are the same data as the xlsx files.

## PCB options

- Layers **4**, thickness **0.8 mm** (rev 0.6b), size 56 × 26 mm, min track/space **4/4 mil**, min hole **0.15 mm** (0.30 mm via pad).
- **Impedance control: yes**: 90 Ω differential on USB_HS_DP/DN (drawn 0.25/0.15 mm on L1 over L2) and the USB_CONN / USB_FS pairs (see STACKUP.md). Please send the stackup you will use for approval.
- **Via in pad: yes** — resin filled and copper capped (IPC-4761 Type VII) for the 0.20 mm vias inside the exposed pads of U5, U6 and U3. All other vias tented; none of them touches an SMD land.
- Surface finish **ENIG** (0.35 mm-pitch QFN104). Copper 1 oz outer / 0.5 oz inner.
- Outline: one 9.24 × 5.60 mm edge cutout for the USB-C receptacle and a 15.7 × 6.35 mm corner notch under the ESP32-C6 antenna (both in Edge.Cuts).
- **Plated slots (USB-C shell legs): 2 × 0.60 × 1.50 mm and 2 × 0.60 × 1.20 mm** (oval plated holes in the PTH drill file, routed with a 0.60 mm tool).

## Assembly options

- **Full turnkey, both sides: PCBWay buys every part; the customer supplies nothing.** All SMD apart from the four through-hole shell legs of J1 (hand or selective solder). J2 is two bare battery solder pads on the bottom side (no part; the customer solders the battery leads).
- See the BOM for the line count. TP1–TP14 (test pads) and J2 (battery pads +, −, T) are bare copper and are not assembled. **R7 and R53 are not fitted (DNP)**: they are not in the BOM or the centroid file; leave their pads empty.

## Sourcing (checked 2026-11-12, see the BOM notes column)

Every part was found in stock at a distributor PCBWay buys from (Digi-Key, Mouser, Arrow, Newark, TME, Future) with these exceptions. **Write them in the order remark:**

1. **U5 ESP32-P4NRW32X**: please buy from **LCSC C54540373** (203 in stock). If LCSC runs out, buy from Mouser (356-ESP32-P4NRW32X, 6,745 due 30 Dec 2026) and wait for that delivery rather than substitute.
2. **J1 DEALON USB-TYPE-C-016**: sold by LCSC only. Please buy **LCSC C2927036**. Do not substitute: the footprint and the board cutout are specific to this part.

Passives may be replaced with equivalents (same value, tolerance and size, voltage ≥, same or better dielectric). Nothing else should be substituted without approval.

## Orientation notes for their engineers

- U5 (ESP32-P4, bottom): the pin-1 dot on the assembly drawing (page 2) marks pad 1.
- U8 (ESP32-C6-MINI-1, top): antenna end at the top board edge, over the copper-free area.
- J1 (USB-C, top): sunk into the edge cutout, opening outward, legs through the four plated slots.
- D4 (Kingbright APFA3010 side-view RGB LED, top): lens toward the top board edge.
- SW1 (side push button, top): knob toward the left board edge.
- J2 (bottom side) is **not a part**: three bare pads for the battery wires and the cell's thermistor. Keep them free of solder paste and parts.
- J1: centroid = body centre (the receptacle sits 2.25 mm behind the board edge line); the four shell legs go through the plated slots (hand or selective solder).
- U8: centroid = module body centre; pin 1 (GND, red dot on the drawing) is the top of the left column, next to the antenna end.
- MK1 (Infineon IM73D122 microphone, **top side**): bottom-port part, port down over the 0.8 mm hole in the board (the hole goes through to the underside). **Do not wash** the board after assembly, keep flux and paste out of the hole on both sides, and don't blow air or vacuum into the hole from the underside. MSL1; it sees both reflow passes.
- Please X-ray U5 (ESP32-P4, 0.35 mm pitch, bottom) and U6 after reflow.
