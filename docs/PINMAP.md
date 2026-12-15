# Lumon rev 0.6 — pin maps

## ESP32-P4 (U5, QFN104)

| GPIO | Pin | Net | Use | Notes |
|---|---|---|---|---|
| 2 | 2 | BTN_N | Button, active low | LP GPIO, usable as a wake source. 100 kΩ pull-up to +3V3. |
| 3 | 3 | PWR_HOLD | Soft-power hold, active high | LP GPIO. Set high first thing at boot; release to power off. |
| 4 | 4 | C6_HS | ← C6 IO4 (handshake) | LP GPIO |
| 5 | 5 | C6_DR | ← C6 IO5 (data ready) | LP GPIO |
| 16 | 17 | USB_SEL | USB switch select | 100 kΩ pull-up. **1 = Serial/JTAG (default), 0 = High-Speed.** |
| 15 | 16 | LED_R | RGB LED red cathode through 330 Ω | LEDC, **active low** (moved from GPIO21 in rev 0.6b) |
| 17 | 18 | VBUS_DET | USB present, **digital**: 1 = VBUS above 4.09 V (falling; ~4.2 V rising) | TPS3808 U11 open-drain output, 100 kΩ pull-up to +3V3. Safe with the P4 unpowered (it never sees VBUS). Use it for the esp-usb VBUS monitor. 20 ms delay after VBUS appears. |
| 18 | 19 | CHG_N | Charger: charging, active low | 100 kΩ pull-up |
| 19 | 20 | PGOOD_N | Charger: input good, active low | 100 kΩ pull-up |
| 20 | 22 | VBAT_SNS | Battery voltage / 2 | ADC1_CH4, 1 MΩ / 1 MΩ + 100 nF |
| 21 | 23 | CC_SNS | Type-C current advertisement, analog | ADC1_CH5. (CC1 + CC2)/2 through 100 kΩ each, 10 nF. ≈ 0.21 V default USB, ≈ 0.47 V 1.5 A, ≈ 0.86 V 3.0 A (thresholds 0.34 V / 0.63 V). |
| 22 / 23 | 24 / 25 | **LED_B** / **LED_G** | RGB LED cathodes through 100 / 330 Ω (blue / green) | LEDC, **active low**. GPIO22 is blue and GPIO23 green (swapped to match the APFA3010 pad order) |
| 24 | 52 | USB_FS_DN | Serial/JTAG D− | via the switch |
| 25 | 53 | USB_FS_DP | Serial/JTAG D+ | via the switch |
| 26 | 55 | C6_PWR_EN | C6 rail enable, active high | 100 kΩ pull-down |
| 27 | 56 | C6_EN | C6 reset / enable | 10 kΩ pull-up to VDD_RF + 1 µF |
| 28 | 57 | C6_SPI_CS | → C6 IO3 | |
| 29 | 58 | C6_SPI_CLK | → 33 Ω → C6 IO6 | |
| 30 | 60 | C6_SPI_MOSI | → 33 Ω → C6 IO7 | |
| 31 | 61 | C6_SPI_MISO | ← 33 Ω ← C6 IO2 | |
| 32 | 63 | CHG_EN1 | Charger input limit, EN1 | 100 kΩ pull-down (rev 0.6b). See the table below. |
| 33 | 64 | CHG_EN2 | Charger input limit, EN2 | 100 kΩ pull-down (rev 0.6b). |
| 34 | 65 | STRAP34 | strap only | 10 kΩ pull-up |
| 35 | 66 | BOOT | boot strap | 10 kΩ pull-up; pulled low by the button only while VBUS is present |
| 36 | 68 | STRAP36 | strap only | 10 kΩ pull-up |
| 37 / 38 | 69 / 70 | U0TXD / U0RXD | UART0 | test pads |
| 39–42 | 80–83 | SD_D0–SD_D3 | SDMMC slot 0 data | 10 kΩ pull-ups to VDD_SD |
| 43 | 84 | SD_CLK | SDMMC clock | 33 Ω series at the P4 |
| 44 | 86 | SD_CMD | SDMMC command | 10 kΩ pull-up to VDD_SD |
| 54 | 98 | MIC_DATA | PDM microphone data (IM73D122) | 100 kΩ pull-down |
| 50 | 93 | MIC_CLK | PDM microphone clock (2.048 MHz suggested) | |
| 51 | 94 | — | unused (was I2S WS for the old ICS-43434) | |
| 52 | 95 | SD_PWR_EN | Card rail enable, active high | 100 kΩ pull-down |
| 53 | 97 | SD_DET | Card detect switch to GND | enable the internal pull-up |
| — | 49 / 50 | USB_HS_DN / USB_HS_DP | High-Speed PHY | via the switch |
| — | 27–33 | FLASH_* | QSPI flash | flash and VDD_FLASHIO on FLASH_VCC = VDDO_FLASH through R52 (R53 to +3V3 not fitted) |
| — | 99 / 100 | XTAL_N / XTAL_P | 40 MHz crystal | |
| — | 103 | CHIP_PU | reset | 10 kΩ + 1 µF, button-qualified plug-in reset (Q1 + Q4), test pad TP5 |
| — | 78 / 79 | HP_FB / HP_EN | core DC-DC feedback / enable | |

All other GPIOs (0, 1, 6–14, 45–49, 51) and the MIPI pins are unconnected.
GPIO10–13, 32–34 and 45–49 sit under the microSD socket's no-copper areas on the top layer, so they cannot take a via there; CHG_EN1/CHG_EN2 on GPIO32/33 leave on L4 and change layer outside the socket. GPIO34 keeps only its strap pull-up.

### Charger input current (BQ24074 EN2 / EN1, both pulled down)

| EN2 (GPIO33) | EN1 (GPIO32) | Input limit | When |
|---|---|---|---|
| 0 | 0 | **100 mA (USB100)** | Power-up default, P4 off or in reset, unknown source |
| 0 | 1 | 500 mA (USB500) | After USB enumeration (device configured), or CC_SNS shows default USB on a USB 3.x port |
| 1 | 0 | ILIM: 1.03–1.15 A (R9 1.5 kΩ, K 1550–1720 AΩ) | CC_SNS shows Type-C 1.5 A or 3.0 A |
| 1 | 1 | standby (USB suspend) | USB suspend |

The charger always serves the system first (DPPM): the charge current is whatever is left of the input limit, capped at ISET (0.59 A).

### Supplies

| Pins | Rail |
|---|---|
| VDD_LP 9, VDD_IO_0 21, VDD_IO_4 62, VDD_IO_5 85, VDD_IO_6 96, VDD_ANA 101, VDD_BAT 102, VDD_USBPHY 51, VDD_LDO 75, VDD_DCDCC 77 | +3V3 |
| VDD_HP_0..3 (26, 54, 76, 91) | VDD_HP, 1.1 V from the TLV62569 |
| VDD_FLASHIO 30 + flash VCC | +3V3 (VDDO_FLASH 71 only has its 1 µF; see DECISIONS.md) |
| VDDO_PSRAM 72 → VDD_PSRAM_0/1 (59, 67) | VDD_PSRAM (1.9 V, enabled by the bootloader) |
| VDDO_3 73, VDDO_4 74 | 1 µF each, unused |
| VDD_MIPI_DPHY 41 | open (MIPI unused) |

### Strapping-pin review

| Pin | Function | Level on this board | Result |
|---|---|---|---|
| GPIO35 | Boot mode. 1 = SPI boot, 0 (with GPIO36 = 1) = joint download | Pull-up. Low only when **button held and VBUS present** (gate FET on VBUS_EN). | On battery a press can never enter download mode. Hold + plug gives download mode. |
| GPIO36 | Must be 1 for download boot; also ROM message control | Pull-up | Download boot available. ROM messages printed on UART0. |
| GPIO34 | JTAG signal source | Pull-up | With default eFuses JTAG stays on USB Serial/JTAG. VERIFY against the TRM boot-control chapter. |
| GPIO37 | Boot mode detail (UART0 TX) | Floating at reset, test pad only | "any" is allowed for both boot modes. |
| GPIO38 | Boot mode detail (UART0 RX) | Floating at reset, test pad only | Same. |

Hold time: straps must stay valid 3 ms after CHIP_PU rises. The reset pulse (only with the button held) is about 10 ms and the CHIP_PU RC adds about 10 ms; a finger on the button easily covers that.
No capacitor is fitted on GPIO35, as the checklist requires.

## ESP32-C6-MINI-1 (U8)

| Module pin | Name | Net | Use |
|---|---|---|---|
| 3 | 3V3 | VDD_RF | Switched 3.3 V (TPS22917) |
| 8 | EN | C6_EN | P4 GPIO27, 10 kΩ pull-up + 1 µF, test pad |
| 15 | IO6 | C6_CLK_M | SPI CLK (33 Ω from P4 GPIO29) |
| 16 | IO7 | C6_MOSI_M | SPI MOSI (33 Ω from P4 GPIO30) |
| 5 | IO2 | C6_MISO_M | SPI MISO (33 Ω to P4 GPIO31) |
| 6 | IO3 | C6_SPI_CS | SPI CS (P4 GPIO28) |
| 9 | IO4 | C6_HS | Handshake (P4 GPIO4) |
| 10 | IO5 | C6_DR | Data ready (P4 GPIO5) |
| 22 | IO8 | C6_IO8 | 10 kΩ pull-up (must be 1 for download boot) |
| 23 | IO9 | C6_BOOT | Boot strap, internal pull-up, test pad |
| 30 / 31 | RXD0 / TXD0 | C6_RXD0 / C6_TXD0 | UART0 test pads (flashing the C6) |
| 1, 2, 11, 14, 36–53 | GND | GND | |
| others | — | unconnected | IO0, IO1, IO12–15, IO18–23, NC pins |

C6 strapping: IO8 pulled up, IO9 high by default (SPI boot), IO15 open (JTAG default). IO4/IO5 (handshake / data ready) are only strapping pins for SDIO sampling edges and are driven by the C6 itself after reset.
While VDD_RF is off, P4 GPIO27–33 must be driven low or left as inputs.
