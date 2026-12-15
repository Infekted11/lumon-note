# Lumon rev 0.6b — things to verify before ordering or powering up

Ordered by how much damage a wrong value would do.

## A. Check before ordering boards

| # | Item | Why it is uncertain | How to check |
|---|---|---|---|
| A1 | **USB-C receptacle fit** (DEALON USB-TYPE-C-016, J1) | Since rev 0.6b the board is **0.8 mm, the drawing's thickness**. Slots are 0.6 × 1.5 (front, 1.2 mm leg) and 0.6 × 1.2 mm (rear, 0.8 mm leg), read from a low-resolution drawing whose slot dimensions are not fully legible; cutout 9.24 × 5.60 mm. Placement origin = body centre (verified against the footprint: body −1.0 … 5.5 from the edge line). | **Gate before PCBA:** order the bare boards first (or 5 extra bare boards with the PCBA), buy five connectors from LCSC (C2927036) and check on a bare board: legs drop through all four slots without force, the body sits flat in the cutout, the 12 tails land centred on their pads, the shell does not rock after soldering the legs, and a cable plugs in fully through a printed tray. |
| A2 | **USB-C recess** | Mating face is 1.0 mm inside the outer wall (spec asked for about 0.4). | Print the tray, drop the connector in, try your cable. |
| A3 | ~~ESP32-P4 core DC-DC network~~ **Checked 2026-11-14** | Matches Espressif's TLV62569 figure (chip rev v3.0+): VIN from 3.3 V with 4.7 µF, 2.2 µH, 499 kΩ VDD_HP→FB, 499 kΩ FB→GND, 22 pF across the upper resistor, FB_DCDC and EN_DCDC straight to FB and EN. Output 2 × 10 µF (reference 22 µF). Extra: R25 100 kΩ EN pull-down (harmless; the chip drives EN_DCDC). | — |
| A4 | **ESP32-P4 package** | Footprint follows Espressif's own KiCad footprint (0.35 mm pitch, 0.2 × 0.65 pads, 7.5 mm exposed pad). Package height (0.9 mm used) was not readable in the datasheet. | Datasheet "Packaging" figure. |
| A5 | **GPIO34 strap** | Pulled up. The datasheet says it selects the JTAG source but the level table is in the TRM. | TRM chapter "Chip Boot Control". The pull-up can simply be left unfitted. |
| A6 | **microSD socket** (Hirose DM3AT-SF-PEJM5, J3): height 1.83 mm, detect-switch pads 9/10, card-slot height above the PCB | Taken from the KiCad library footprint; the Hirose drawing was not read. | Hirose drawing; then `sd_z` in the case. |
| A7 | **Battery polarity** (J2 solder pads): looking at the underside, from left to right `T` (NTC, small pad), `+`, `−` | Silkscreen `T` / `+` / `−` / `BAT` next to the pads. The NTC's second wire goes to `−`. Wrong polarity will destroy the charger and the buck-boost. | Meter the cell before soldering: red/`+` lead to the `+` pad. Solder quickly with plenty of flux; keep each joint under 1.6 mm tall (2.6 mm space under the board). Insulate the cell tabs. **Keep flux out of the microphone's sound hole** (the 0.8 mm hole inside the silkscreen ring marked `MIC`, 3.8 mm to the right of the `−` pad when looking at the underside; the mic itself is on the other side of the board). Put a strip of Kapton tape over the hole while soldering. Don't flood flux cleaner near it: liquid wicks straight into the mic's port. |
| A8 | **Side-view LED direction** (D4, Kingbright APFA3010) | KiCad footprint draws the lens on the side away from the small pads 3/4; the board puts that side at the top edge. | Datasheet page 1 drawing against the assembly drawing; the lens must face the case window. |
| A9 | ~~TPS22917 CT and QOD wiring~~ **Fixed 2026-11-20** | Datasheet SLVSDW8B pin table: "Connect capacitor from this pin (CT) to VIN". C48 / C51 (1 nF, 50 V, ≥ 7 V needed) now go CT → +3V3 (VIN); QOD stays on VOUT (internal 150 Ω discharge). Ramp ≈ 1.9 mV/µs → 3.3 V in ≈ 1.7 ms, inrush into 10 µF ≈ 20 mA. | First board: scope VDD_RF and VDD_SD when enabled (ramp 1-3 ms, no step on +3V3). |
| A10 | **JLCPCB rotation offsets** | Generic offsets applied; not checked against JLCPCB's library. | Placement preview (see `outputs/jlcpcb/README.md`). |
| A11 | **Stock at order time** | Stock was read on 2026-11-12 (BOM notes column). It changes daily. | PCBWay quote. The **ESP32-P4NRW32X is LCSC-only right now** (203 pcs; Mouser restock due 30 Dec 2026). |
| A12 | **Impedance** of the USB High-Speed pair (0.25 / 0.15 mm on L1) | Estimated 90-92 Ω on 0.18 mm 7628; PCBWay's real 0.8 mm stackup is not published verbatim. | Get PCBWay's stackup with the quote, let them trim the width (impedance control ordered). |
| A13 | **0.8 mm 4-layer stackup, 0.15 mm drill, 0.6 mm plated slots, filled + capped exposed-pad vias** | 0.15 mm is PCBWay's minimum (extra charge below 0.20); via-in-pad fill covers 0.20-0.40 mm drills; plated slot minimum 0.50 mm. | Quote / engineering questions. |
| A17 | **USB High-Speed on the 4-layer board** | Since rev 0.6b: one layer change at the P4 with two GND return vias, L1 run over a track-free L2, L4 stubs over a GND patch on L3, P/N matched to 0.01 mm (≈ 9.0 mm each). Not measured. | Acceptance test 1 (≥ 10 Mbit/s for 1 GB, no errors). |
| A18 | **Microphone IM73D122V01** (MK1, PG-LLGA-5-3) | Pinout (table 9), supply and land pattern (figure 13) read from the Infineon datasheet v1.00; footprint is KiCad's PG-LLGA-5-2 pattern, which matches it. Since 2026-11-18 it is on the **top side, unmirrored** (figure 13 is a top view), with the datasheet's **0.8 mm** sound hole. The GND ring's inner edge is R0.61 instead of R0.58, to keep 0.21 mm from the hole. | First board: the mic answers on PDM (B9). Look through the hole from the underside: you should see the mic's port, not solder or flux. |
| A19 | **PDM clock** | Datasheet table 5 read: 2.0–2.6 or 2.9–3.3 MHz = high-performance mode. Firmware: 3.072 MHz (48 kHz) or 2.048 MHz (16 kHz). | First board: record a 1 kHz tone, check level about −26 dBFS at 94 dB SPL. |
| A20 | **Mic air paths** (floor inlet since 2026-11-18, side duct since 2026-11-20) | The phone covers the floor inlet; the sealed Ø1.2 mm side duct (≈ 33 mm, out of the left wall at Z 2.6) stays open. Its quarter-wave resonance is near 2.6 kHz and it rolls off the top octave. Only 0402 parts (≤ 0.6 mm) may sit over the duct corridor under the PCB (`gen/duct_check.py`). | B9 both ways. If the duct sounds resonant, a small acoustic mesh or foam plug at the wall opening damps it. |
| A21 | **Mic gasket** (Ø4 OD × Ø2 ID, about 0.8 mm closed-cell foam such as PORON, or TPU) between the floor tube and the PCB underside | Not a PCBWay part, and not specified beyond size. A leak lets the mic hear the inside of the case. | Fit one, close the case, and blow gently at the floor opening and then at a wall seam: only the opening should register on the mic. |
| A14 | ~~Flash on +3V3~~ **Changed 2026-11-20**: flash and VDD_FLASHIO on FLASH_VCC = **VDDO_FLASH** (Espressif default) through R52 (0 Ω); R53 (0 Ω to +3V3) is a not-fitted alternative. | VDDO_FLASH in 3.3 V mode drops I × R_VFB (R_VFB not published); the W25Q128JV needs ≥ 2.7 V at ≈ 25 mA. | First board: FLASH_VCC ≥ 3.0 V while erasing. If not, remove R52 and fit R53. Never burn the 1.8 V VDDO_FLASH eFuse. |
| A15 | ~~CC2 without ESD~~ **Fixed 2026-11-20**: CC2 on U1's fourth channel (pins 5/6), routed under the D+/D− pair on an inner layer. | — | — |
| A22 | **VBUS detector** U11 TPS3808G01 on GPIO17 | Trips at 0.405 V × (1 + 1 M / 110 k) = **4.09 V falling** (+1.5-3 % hysteresis), output only pulls up to +3V3 so the P4 never sees VBUS. | First board: GPIO17 high 20 ms after plug-in, low below ≈ 4.1 V; P4 off with USB in: GPIO17 pad at 0 V. |
| A23 | **Charger start-up / input limit** | EN1 and EN2 pulled down: 100 mA until firmware decides (FIRMWARE_NOTES.md). CC_SNS thresholds 0.34 / 0.63 V assume 100 kΩ from each CC pin. | B6 with a USB 2.0 port (100 → 500 mA after enumeration) and with a Type-C 1.5 A / 3 A charger (CC_SNS ≈ 0.47 / 0.86 V, ILIM ≈ 1.03 A). |
| A24 | **Cell NTC** on J2 pad T | Needs a 10 kΩ NTC (β ≈ 3435, e.g. the cell's own or a glued 103AT) between T and −. R7 (10 kΩ fixed) is **not fitted**: with T open the charger reads "cold" and will not charge. | Measure T–− ≈ 10 kΩ at room temperature before connecting. For a cell without NTC, fit a 10 kΩ 0402 at R7. |
| A25 | **Plug-in reset only with the button held** (Q4 in series with Q1) | Q4 gate = BTN_RAW (≈ VSYS through 1 kΩ when pressed); R41 now 100 kΩ → 44 µA through SW1 (Panasonic EVQP7 minimum 10 µA at 1 V). | First board: plug in while recording → no reset; hold button + plug → download mode (acceptance test 3). TP5 (CHIP_PU) and TP6 (BOOT) still work for manual entry. |
| A26 | **Antenna clearance** | Board cut away under the C6 antenna (x ≥ 40.3, y ≥ 19.65); the module overhangs the notch. The nearest copper is the USB-C shell 4.9 mm away and the D1-D3 diodes 0.6 mm left of the antenna area. With the case on a phone the antenna sits 5.3-7.7 mm above the phone's back. | B10 on and off the phone; compare RSSI with a module on a bare board. |
| A28 | **SDMMC length matching** | CLK 7.7 mm vs CMD/D0-D3 6.8-10.9 mm (±2.6 mm; Espressif asks ±1.27 mm). ≈ 17 ps skew. | First board: card benchmark at 40 MHz (default-speed 3.3 V); if errors, drop to 20 MHz. |
| A27 | **Via-in-pad** | Only the 0.20 mm vias in the U5 / U6 / U3 exposed pads are inside lands (filled + capped). `gen/via_in_pad.py report` lists none elsewhere. | Quote must show "via in pad" / POFV. |
| A16 | **P4 package height** (0.9 mm assumed) and the stand-in 3D models | Mechanical drawing not read. | Datasheet packaging page. |

## B. Check on the first assembled board (bench supply, current limit 0.3 A, no battery)

| # | Item | Expected |
|---|---|---|
| B1 | +3V3 with 5 V on VBUS | 3.30 V ± 3 % |
| B2 | VSYS with USB | 4.4 V |
| B3 | VDD_HP (test pad) once firmware runs | about 1.1 V (0 V or about 1.2 V in download mode is not a fault: EN_DCDC is low there) |
| B4 | VDD_PSRAM | 1.9 V after the bootloader |
| B5 | `esptool` connects on plain plug-in with the button held | yes |
| B6 | Charge current into a real cell | ≤ 0.1 A before firmware raises the input limit; about 0.59 A on a 1.5 A Type-C charger, tapering; CHG_N low while charging; stops with the NTC below 0 °C / above 50 °C |
| B7 | Off-state current from the battery | 10–18 µA projected |
| B8 | LED brightness (Kingbright APFA3010: red ~4 mA, green ~1.5 mA, blue ~5 mA) | visible through the 0.4 mm skin; if not, set `led_skin = 0` or lower R43/R44/R45 (limit 25 mA) |
| B9 | Mic level and noise with the case closed, floor tube, gasket and side duct fitted: (a) off the phone, (b) on a phone | (a) clean speech at 3 m; (b) intelligible speech at 1 m through the side duct; note the 2-3 kHz duct resonance (see A20) |
| B10 | BLE range with the lid on and the unit on a phone | the antenna keepout is narrower than Espressif recommends (USB-C shell 4.9 mm away) |

## C. Values taken from projections

- Recording current 23–60 mA and all figures in POWER.md.
- Throughput ≥ 10 Mbit/s.
- Battery size and capacity (5.0 × 50 × 50 mm, 1300–1600 mAh) and the 0.59 A charge current that follows from it. If your cell is smaller than about 1200 mAh, raise R (ISET) from 1.5 kΩ: I = 890 / R.
