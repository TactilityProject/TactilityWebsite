---
title: "Guition JC1060P470C-I-W-Y"
vendor: Guition
sdcard: true
recommended: true
community: false
incubating: false
---

An ESP32-P4 board with a 7" 1024x600 touch display, 16 MB of flash and 32 MB of PSRAM.

## Hardware variants

**Only V1 is supported for now.** The firmware doesn't work on V2 and V3.

Guition sells three versions under the same name. V2 and V3 have the version at the end of the SKU (e.g. `10153004-V3`):

- V1 (no version in the SKU): ESP32-P4 with chip revision v1 and the original display panel
- V2: ESP32-P4 with chip revision v1 and a new display panel that needs different settings
- V3: ESP32-P4 with chip revision v3 and the same display panel as V2

## Feature support

| Feature | Status | Notes |
|-|-|-|
| Wi-Fi | ✅ | Via the ESP32-C6 |
| Power status | ✅ | Battery voltage via ADC |
| Bluetooth | ✅ | BLE |
| Touch | ✅ | `GT911` |
| Backlight control | ✅ | Brightness control |
| SD card | ⚠️ | Some SD card types don't seem to work |
| External ports | 🚧 | |
| Camera | ✅ | `OV02C10` |
| Speaker | ✅ | `ES8311` |
| Microphone | ✅ | `ES8311` |
| Ethernet | 🚧 | |
| Real-time clock | ✅ | `RX8025T`, needs a CR1220 battery to keep the time without power |

## Known issues

- Display: sometimes glitches while reading from or writing to the SD card.
- SD card: some SD card types don't seem to be supported.

## Links

- [Store (AliExpress, Guition)](https://www.aliexpress.com/item/1005010425193499.html): capacitive touch variant
- [ZIP file with documentation and examples](http://pan.jczn1688.com/directlink/1/HMI%20display/JC1060P470C_I_W_Y.zip): unsafe HTTP link, use at your own risk
