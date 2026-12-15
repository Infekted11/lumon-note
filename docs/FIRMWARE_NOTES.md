# Lumon rev 0.6 — firmware notes

Pin numbers are in `PINMAP.md`. Nothing here has been run on hardware yet.

## ESP-IDF version

- **ESP-IDF v5.5.3 or newer (or v6.0+)** for the P4. Espressif's rev v3.x guide requires it. Keep `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=n` (the default); a project created with an older IDF may carry `=y`, which makes v3.x chips fail to flash or boot.
- C6: `esp-hosted-mcu` slave firmware built with the same IDF release. Flash it once through the C6 UART0 test pads (C6_TXD0, C6_RXD0, C6_BOOT, C6_EN), or over the air later.
- In-package PSRAM: enable SPIRAM (hex mode). The bootloader turns on VDDO_PSRAM.
- Flash: 16 MB QIO, 3.3 V. Since rev 0.6b the flash and VDD_FLASHIO run from **VDDO_FLASH** (Espressif's default, R52 0 Ω fitted; R53 to +3V3 is a not-fitted alternative). **Never burn the VDDO_FLASH 1.8 V eFuse** (`EFUSE_0PXA_TIEH_SEL_0` must stay 0 = 3.3 V): the W25Q128JV is a 3.3 V part.

## Boot order (first lines of `app_main`)

1. `PWR_HOLD` (GPIO3) high. Until this happens the board is only on while the button is held or USB is present.
2. Read `VBUS_DET` (GPIO17, digital, 1 = USB present) and `BTN_N` (GPIO2). If USB is present, run the charger input-limit logic below.
3. Leave `USB_SEL` (GPIO16) alone (pull-up = Serial/JTAG) until High-Speed is wanted.
4. Keep `C6_PWR_EN` (GPIO26) and `SD_PWR_EN` (GPIO52) low; drive GPIO27–31 low or leave them as inputs. GPIO32/33 are the charger EN1/EN2 (leave low = 100 mA until decided).

## Charger input limit (rev 0.6b)

The BQ24074 starts at **USB100 (100 mA)**: EN1 (GPIO32) and EN2 (GPIO33) have 100 kΩ pull-downs, so any host is safe while the P4 is off or booting. Raise it only when the source allows:

1. Read `CC_SNS` (GPIO21, ADC1_CH5, 12 dB attenuation, average 16 samples). It is (CC1 + CC2)/2: below 0.34 V = default USB power, 0.34–0.63 V = Type-C 1.5 A, above 0.63 V = Type-C 3.0 A.
2. 1.5 A or 3.0 A advertised → EN2 = 1, EN1 = 0 (ILIM, about 1.03 A minimum with R9 = 1.5 kΩ).
3. Default USB power: stay at 100 mA until the High-Speed or Serial/JTAG device is **configured** by the host (TinyUSB mount callback), then EN2 = 0, EN1 = 1 (500 mA). Back to 100 mA on suspend or unplug.
4. On unplug (`VBUS_DET` low) set both low again.

The charger serves the system load first and charges with what is left (DPPM), up to ISET = 0.59 A. At 100 mA input a recording P4 leaves only tens of mA for the cell; that is expected.

The battery's NTC (J2 pad T) stops charging below 0 °C and above 50 °C (TS 75 µA bias). `CHG_N` stays high while the TS fault lasts; nothing to do in firmware.

## USB switch control

- `USB_SEL = 1` (default, 100 kΩ pull-up): connector → P4 GPIO24/25, the Full-Speed USB Serial/JTAG port. The ROM bootloader and `esptool` / `idf.py flash monitor` work here.
- `USB_SEL = 0` (GPIO16 driven low): connector → P4 High-Speed PHY.
- Sequence for file transfer: confirm VBUS → start TinyUSB (it attaches with D+ pulled up on the HS PHY) → drive `USB_SEL` low. The host sees Serial/JTAG disconnect and the High-Speed device connect.
- To get the console back, set `USB_SEL` high again or reset. After any reset the switch is back on Serial/JTAG by itself.

## TinyUSB High-Speed vendor bulk interface

- `esp_tinyusb` with `CONFIG_TINYUSB_RHPORT_HS` (UTMI PHY, `USB_OTG_HS`), device speed High.
- One vendor-class interface (`0xFF`), bulk IN + bulk OUT, 512-byte max packet, plus Microsoft OS 2.0 descriptors so Windows binds WinUSB without a driver.
- Protocol suggestion: fixed 16-byte command header (opcode, file id, offset, length), then raw data. Read the card in ≥ 64 kB chunks with DMA-capable buffers and hand them straight to `tud_vendor_write`; keep the SDMMC and USB tasks on different cores.
- Acceptance test 1: move ≥ 1 GB each way and log bytes / second. Pass is ≥ 10 Mbit/s sustained.

## Soft power and long-press

| Event | Hardware | Firmware |
|---|---|---|
| Press while off (battery) | BTN_RAW lifts EN, 3.3 V starts | Boot, set `PWR_HOLD` high within the press (about 0.3 s is enough) |
| Long-press while on | BTN_N low | After about 2 s: stop recording, close files, LED off, wait for release, `PWR_HOLD` low. If USB is present the board stays on by design. |
| USB plugged in | VBUS_EN lifts EN. **No reset** unless the button is held (rev 0.6b: Q4 in series with the plug-in reset FET) | Keep recording. `VBUS_DET` goes high 20 ms later: start the input-limit logic. |
| USB plugged in with the button held | VBUS rising edge pulls CHIP_PU low for about 10 ms, the button pulls GPIO35 low | ROM download mode (see below) |
| USB removed | EN now depends on `PWR_HOLD` | Keep `PWR_HOLD` high if the user was using the device; otherwise power down. |
| Low battery (VBAT_SNS) | — | Below about 3.3 V: clean stop, then `PWR_HOLD` low. |

- Plugging USB in no longer resets a running recorder (rev 0.6b). Still write audio so a brown-out is harmless: pre-allocated file, data flushed every few seconds, a small journal of the last good offset.
- `BTN_N` is on an LP GPIO, so it can wake the chip from light or deep sleep.
- Battery voltage: `VBAT = 2 × ADC1_CH4`. The divider is 1 MΩ / 1 MΩ with 100 nF, so use a long sample time and average.

## VBUS-gated bootloader entry

- Hold the button, then plug in USB. VBUS resets the P4 (only because the button is held: Q4 completes the reset path); the gate FET (on only while VBUS is present) lets the button pull GPIO35 low; GPIO36 is pulled up. The ROM enters joint download mode on the Serial/JTAG port, which is where the switch points after reset.
- On battery the gate is off, so a press at power-on always boots the application.
- Do not use GPIO35 as an output, and do not add capacitance to it.
- Acceptance test 3: `esptool.py --chip esp32p4 chip_id` after hold-and-plug.

## Low-power recording pipeline

- Microphone: **Infineon IM73D122V01 PDM** (73 dB(A) SNR, 122 dB SPL overload, −26 dBFS). I2S0 in **PDM RX** mode with the hardware PDM-to-PCM converter (`i2s_channel_init_pdm_rx_mode`, `I2S_PDM_RX_SLOT_PCM_FMT_DEFAULT_CONFIG`). CLK GPIO50, DIN GPIO54. LR is tied to GND, so the mic drives data on the left slot (falling clock edge). PDM RX exists only on I2S0.
- **The PDM clock picks the mic's mode** (datasheet table 5): low-power 450–850 kHz (69 dB SNR, 0.28 mA), normal 1.2–1.65 MHz (71 dB, 0.69 mA), high-performance **2.0–2.6 MHz** (72 dB, 0.75 mA) or **2.9–3.3 MHz** (73 dB, 0.98 mA). Avoid the gaps between the ranges (e.g. 1.024 MHz or 2.7 MHz): the mode is undefined there.
  - **Best quality ("studio" setting): 48 kHz / 24-bit, clock 3.072 MHz (64 × fs) → 73 dB SNR.** About 144 kB/s, 4.1 GB per 8 h.
  - Voice / long runtime: 16 kHz / 16-bit, clock 2.048 MHz (128 × fs) → 72 dB SNR, 32 kB/s.
  - The mic needs 20–50 ms after the clock starts before its output is accurate; drop the first 50 ms of each recording.
- CPU at 40 MHz (or DFS between 40 and 100 MHz), automatic light sleep disabled at first; enable `CONFIG_PM_ENABLE` and measure both ways.
- Buffer 64–256 kB in PSRAM, write in bursts with `fwrite`/`write` on a pre-allocated FAT or exFAT file, `fsync` every few seconds.
- C6 rail off (`C6_PWR_EN` low, GPIO27–33 low). USB PHY and TinyUSB not started. LED off apart from a short blink every few seconds.
- Card rail stays on while recording. Turn it off (`SD_PWR_EN` low, SD pins low) when idle, and wait ≥ 1 ms after turning it on before initialising the card.
- Acceptance test 2: average battery current over 1 h, radio off. Pass is ≤ 60 mA.

## SD card

- SDMMC host slot 0, 4-bit, `SDMMC_FREQ_HIGHSPEED` (40–50 MHz), 3.3 V only (no UHS-I voltage switch: VDD_IO_5 is fixed at 3.3 V).
- Pull-ups are on the switched rail; also enable the internal pull-ups.
- `SD_DET` (GPIO53) goes low when a card is in (switch to GND, VERIFY polarity on the real socket); enable the internal pull-up.

## RGB LED

- LEDC, three channels: red GPIO21, **blue GPIO22, green GPIO23**, 5 kHz, 10–12-bit. **Active low**: duty 0 = full on with `output_invert`, or invert in code.
- Brightness 0–100 % scales all three duties. Green and blue have little headroom from 3.3 V, so calibrate the white point with per-channel scale factors.
- Set the pins to open-drain or input when off so nothing leaks through the LED.
- Suggested meanings: red = charging (CHG_N low), green = charged (PGOOD_N low and CHG_N high), blue blink = recording, white = transfer.

## C6 / ESP-Hosted bring-up

1. `C6_PWR_EN` high, wait 10 ms, `C6_EN` high (or release it; it has a pull-up).
2. Host config (`esp_hosted` component on the P4): transport **SPI**, full duplex, 10 MHz to start (raise toward 26–40 MHz once stable). Pins: CLK GPIO29, MOSI GPIO30, MISO GPIO31, CS GPIO28, handshake GPIO4, data-ready GPIO5, reset GPIO27.
3. Slave config (C6 `menuconfig`): SPI transport with **custom pins** CLK IO6, MOSI IO7, MISO IO2, CS IO3, handshake IO4, data-ready IO5 (the default CS pin, IO10, does not exist on the MINI-1 module).
4. Enable Bluetooth LE (NimBLE host on the P4, controller on the C6 over hosted HCI).
5. To turn the radio off: stop BLE, `C6_EN` low, drive GPIO28–30 low and set 31–33 as inputs, then `C6_PWR_EN` low.

## Acceptance tests (HARDWARE_SPEC.md §8)

| # | Test | Pass |
|---|---|---|
| 1 | ≥ 1 GB each way through the vendor bulk interface | ≥ 10 Mbit/s sustained |
| 2 | Mic → microSD, radio off, 1 h average at the battery | ≤ 60 mA |
| 3a | On battery, press | Boots the application (never the bootloader) |
| 3b | Long-press | Powers off; measure the off-state current (projected 10–18 µA) |
| 3c | Hold the button while plugging in USB | `esptool` connects on the Serial/JTAG port |

Board-level checks to add on first power-up: +3V3 = 3.3 V, VDD_HP ≈ 1.1 V once the application runs (EN_DCDC is low in download mode), VSYS = 4.4 V with USB, charge current about 0.59 A.
