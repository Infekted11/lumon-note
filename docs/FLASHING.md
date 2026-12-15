# Lumon rev 0.6: loading firmware

Two chips need firmware:

| Chip | What it runs | How it gets loaded | How often |
|---|---|---|---|
| **ESP32-P4** (U5, the main chip) | The recorder application | **USB-C cable**, nothing else needed | Every update |
| **ESP32-C6** (U8, Wi-Fi / Bluetooth) | Espressif `esp-hosted-mcu` slave | **Once** through 4 test pads with a USB-serial adapter. After that, updates go from the P4 over SPI. | Once per board, and only if you want the radio |

The recorder works without the C6 firmware; the radio stays powered off.

No firmware has been written yet (`lumon/firmware/` is empty). This document describes the procedure for the hardware as built. Pin details are in `PINMAP.md`; boot behaviour is in `FIRMWARE_NOTES.md`.

---

## 1. One-time computer setup

1. Install **ESP-IDF v5.5.3 or newer** (v6.x is fine) with Espressif's installer or the VS Code extension: <https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/get-started/>.
2. On macOS and Linux the board shows up as a USB serial port by itself, so no driver is needed. On Windows 10/11 the built-in driver also works.
3. Use a **USB-C data cable**; charge-only cables won't work.

## 2. ESP32-P4: normal flashing (every update)

The P4's built-in **USB Serial/JTAG** port is wired to the USB-C connector by default (the USB switch U2 powers up in that position). Plugging in USB also powers the board, even with no battery.

```bash
cd lumon/firmware
idf.py set-target esp32p4        # first time only
idf.py menuconfig                # first time: check the settings in section 5
idf.py build
idf.py -p /dev/cu.usbmodem* flash monitor
```

`esptool` resets the chip into download mode through the USB port automatically, so no buttons are needed. Quit the monitor with `Ctrl+]`.

### If the port doesn't appear or flashing fails: forced download mode

This happens when the running firmware has switched USB to the High-Speed file-transfer port, crashed early, or the flash is blank and the chip is boot-looping.

1. Unplug USB.
2. **Hold the button** (left edge).
3. **Plug in USB while still holding**, then release after about 1 s.

Plugging in **with the button held** resets the P4 (rev 0.6b: a plain plug-in no longer resets it) and puts the USB switch back on Serial/JTAG. With USB present the held button pulls GPIO35 low, so the ROM starts in download mode. Check it with:

```bash
esptool.py --chip esp32p4 -p /dev/cu.usbmodem* chip_id
```

Then run `idf.py flash` as above. On battery alone the button can never enter download mode, so a pocket press can't brick the device.

### First flash of a new board

New boards arrive from PCBWay with blank flash. Plug in USB and run `idf.py flash`; if the port won't connect, use the hold-and-plug method once.

## 3. ESP32-C6: one-time radio firmware (optional)

You need:

- A **3.3 V USB-to-serial adapter** (CP2102, CH340 or FT232, set to 3.3 V, **never 5 V**).
- 4 thin wires, or pogo pins.
- The P4 already flashed with firmware that has a **"C6 flash mode"** (section 5). The C6's supply is switched by the P4 (`C6_PWR_EN`, GPIO26), so the C6 is unpowered unless the P4 turns it on.

The test pads are on the **underside**. On the bottom render they are the column of four round pads at the short edge, plus the 2×2 group of power pads:

| Pad | Signal | Connect to adapter |
|---|---|---|
| TP12 | C6_RXD0 | adapter **TX** |
| TP11 | C6_TXD0 | adapter **RX** |
| TP10 | C6_BOOT (IO9) | **GND** while resetting (download mode) |
| TP9 | C6_EN | touch to GND briefly = reset |
| TP4 | GND | adapter **GND** |

Steps:

1. Plug USB into Lumon. Put the P4 in C6 flash mode (for example, hold the button for 10 s after boot, or send a command on the serial console). That mode sets `C6_PWR_EN` high and leaves GPIO27–33 as inputs.
2. Hold **TP10 to GND**, tap **TP9 to GND** and release it, then release TP10. The C6 is now in its ROM bootloader.
3. Build and flash the slave firmware:

```bash
git clone --recursive https://github.com/espressif/esp-hosted-mcu
cd esp-hosted-mcu/slave
idf.py set-target esp32c6
idf.py menuconfig    # Transport: SPI full-duplex; custom pins below
idf.py build
idf.py -p /dev/cu.usbserial-* -b 460800 flash
```

C6 slave SPI pins: CLK IO6, MOSI IO7, MISO IO2, CS IO3, handshake IO4, data-ready IO5. The default CS (IO10) doesn't exist on the MINI-1 module.

4. Remove the wires and reset Lumon (unplug and replug USB). Later C6 updates can be sent from the P4 over SPI with esp-hosted's slave OTA, so the pads aren't needed again.

## 4. Optional: have PCBWay program the chips

PCBWay's turnkey assembly can program ICs if you upload the binaries (`.bin` files and a flash map) with the order. This is a file upload, not consigned parts. It costs extra and only makes sense once the firmware is stable. For the first boards, flash them yourself as above.

## 5. Firmware settings that must match this board

| Setting | Value | Why |
|---|---|---|
| `CONFIG_ESP32P4_SELECTS_REV_LESS_V3` | **n** | The board uses rev v3.x silicon. `=y` makes it fail to boot or flash. |
| Flash | 16 MB, QIO, 80 MHz | W25Q128JV on +3V3 |
| PSRAM | Enabled, hex mode, 200 MHz | In-package 32 MB |
| Console | USB Serial/JTAG | No UART chip on the board. UART0 is only on test pads TP7/TP8. |
| First lines of `app_main` | `PWR_HOLD` (GPIO3) high | Otherwise the board turns off when the button is released on battery |
| Leave GPIO35 alone | Never an output | It is the download strap |
| C6 flash mode | `C6_PWR_EN` (GPIO26) high, GPIO27–33 inputs, stay on until reset | Needed for section 3 |

## 6. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| No serial port at all | Charge-only cable; or the firmware switched USB to High-Speed. Use hold-and-plug. |
| `Failed to connect` | Hold-and-plug, then retry. Try another USB port or hub. |
| Board turns off when unplugged | The firmware didn't set `PWR_HOLD`. Expected for blank or test firmware. |
| Boot loop with `invalid chip revision` | Set `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=n` and rebuild. |
| C6: `No serial data received` | TX/RX swapped, C6 not powered (P4 not in C6 flash mode), or TP10 released before the reset. |
