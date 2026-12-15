# Lumon rev 0.6b — stackup, drills and impedance (PCBWay first, JLCPCB alternative)

## Board

| Item | Value |
|---|---|
| Size | 56 × 26 mm, corner radius 4 mm; 9.24 × 5.60 mm edge cutout for the USB-C receptacle; **15.7 × 6.35 mm notch at the top-right corner under the ESP32-C6 antenna** (the module overhangs it) |
| Layers | **4** |
| Finished thickness | **0.8 mm** (rev 0.6b; was 1.0). This is the thickness the DEALON USB-TYPE-C-016 drawing specifies. |
| Copper | 1 oz outer, 0.5 oz inner |
| Min track / space | 0.10 / 0.10 mm (4 / 4 mil) |
| Vias | through only. **0.30 / 0.15 mm** (signal fan-out, tented) and **0.45 / 0.20 mm** (USB High-Speed, GND returns, exposed-pad vias) |
| Via-in-pad | **only the 0.45 / 0.20 mm vias inside the exposed pads of U5 (ESP32-P4), U6 (flash) and U3 (BQ24074): resin filled and copper capped, IPC-4761 Type VII** (PCBWay "via in pad"; their fill range is 0.20-0.40 mm). No other via touches an SMD land. |
| Min copper to board edge | 0.20 mm (0.12 mm at the USB-C pads and shell slots in the cutout) |
| Plated slots | 4 (USB-C shell legs): **2 × 0.60 × 1.50 mm** (front, 1.1 mm from the board edge) and **2 × 0.60 × 1.20 mm** (rear). Drawn as oval plated holes; the Excellon file routes them with a 0.60 mm tool (G85). |
| Surface finish | **ENIG** (0.35 mm-pitch QFN104) |
| Solder mask | green; 0.05 mm expansion; no mask web is needed between the 0.35 mm-pitch P4 pads (0.15 mm gaps) |

## Layer use

| Layer | Use | Reference for impedance |
|---|---|---|
| L1 (F.Cu) | parts, USB pairs, signals, GND fill | L2 |
| L2 (In1.Cu) | GND plane, short signal jumpers; no tracks under the USB High-Speed pair | — |
| L3 (In2.Cu) | +3V3 plane, signal and power jumpers; **GND patch under the High-Speed pair's L4 stubs** | — |
| L4 (B.Cu) | parts (incl. the ESP32-P4), signals, GND fill, converter pours | L3 (GND patch for the HS stubs) |

## Expected PCBWay 0.8 mm 4-layer build (from their published laminated-structure page, VERIFY in the quote)

| Layer | Material | Thickness |
|---|---|---|
| L1 | 0.5 oz base + plating (≈ 1 oz) | 0.035 |
| prepreg | 7628, RC 46 %, Dk ≈ 4.7 | ≈ 0.18 |
| L2 | 0.5 oz | 0.018 |
| core | FR-4, Dk ≈ 4.6 | ≈ 0.23-0.30 |
| L3 | 0.5 oz | 0.018 |
| prepreg | 7628, Dk ≈ 4.7 | ≈ 0.18 |
| L4 | 0.5 oz base + plating | 0.035 |

**Ask PCBWay for their actual 0.8 mm impedance stackup with the quote and let them trim the widths below.**

## Impedance-controlled nets

| Nets | Target | Layers | Drawn as |
|---|---|---|---|
| USB_HS_DP / USB_HS_DN (switch U2 → P4) | **90 Ω differential ± 10 %** | L1 over solid L2 GND (7.7 mm); one via pair with two GND return vias; 1.3 / 2.8 mm stubs on L4 over the L3 GND patch | **0.25 mm track / 0.15 mm gap**, lengths matched to 0.01 mm |
| USB_CONN_DP / USB_CONN_DN (USB-C → ESD → switch) | 90 Ω differential | L1, two 1 mm L4 links where the receptacle interleaves D+/D− | 0.15 mm (set by the 0.5 mm receptacle pitch), ≈ 5 mm long |
| USB_FS_DP / USB_FS_DN (12 Mbit/s) | 90 Ω nominal, not critical | L1 / L4 | 0.10-0.15 mm |

0.25 / 0.15 mm on 0.18 mm of 7628 (Dk 4.7, 1 oz) is about 90-92 Ω by Hammerstad-Jensen with the usual edge-coupling term, about 2-3 Ω lower under solder mask. If PCBWay's prepreg is thinner (≈ 0.1 mm, 2116/3313) the same impedance needs about 0.15 mm: **tick "Impedance control", name the nets above and let them adjust the width.**
The SDMMC lines are short (≤ 13 mm), on L1/L4 over ground, and are not impedance controlled.

## PCBWay (recommended)

- Order options: 4 layers, **0.8 mm**, 1 oz / 0.5 oz, ENIG, **Impedance control: yes** (this file in the notes), **Via in pad: yes** (resin filled + capped, applies to the 0.20 mm vias in the U5 / U6 / U3 exposed pads), via covering: tented for everything else.
- Minimum hole 0.15 mm mechanical (aspect ratio 5.3 at 0.8 mm; PCBWay standard minimum 0.15 mm, extra charge below 0.20 mm), 0.30 mm via pad, 4 / 4 mil: VERIFY in the quote.
- Plated slots 0.60 mm wide: PCBWay's minimum plated slot is 0.50 mm.
- Assembly of the 0.35 mm-pitch QFN104 (ESP32-P4) on the bottom side: PCBWay lists 0.25 mm fine pitch and 0.3 mm BGA with X-ray; ask for X-ray of U5 and U6.

## JLCPCB (alternative)

- Order options: 4 layers, 0.8 mm, impedance control yes with JLCPCB's 0.8 mm 4-layer stackup (VERIFY the name), ENIG, "via in pad: epoxy filled and capped" (POFV) for the exposed-pad vias, 0.15 mm minimum via drill (VERIFY fee).
