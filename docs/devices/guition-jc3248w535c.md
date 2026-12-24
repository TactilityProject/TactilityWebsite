---
title: "Guition JC3248W535C"
vendor: Guition
sdcard: true
recommended: false
community: true
incubating: false
---

An ESP32-S3 board with a 3.5" 320x480 touch display, 16 MB of flash and 8 MB of PSRAM.

> [!WARNING]
> The device does not power on with a USB-C to USB-C cable. Use a USB-C to USB-A cable instead.

## Feature support

| Feature | Status | Notes |
|-|-|-|
| SD card | ✅ | |
| External I2C | ✅ | P3 JST SH 1.25 or P4 JST SH 1.0 header: GPIO-17 (SDA), GPIO-18 (SCL) |
| External UART | ✅ | P1 JST SH 1.25: GPIO-43 (RX), GPIO-44 (TX) |
| I2S speaker | ✅ | `NS4168`. DIN: GPIO-41, LRCLK: GPIO-2, BCLK: GPIO-42 |
| Bluetooth | ✅ | BLE |
| Touch | ✅ | `AXS15231B` |
| Backlight control | ✅ | Brightness control |
| Power status | 🚧 | `IP5306`, GPIO-5 via voltage divider |
| USB Mass Storage | ✅ | |

## Links

- [AliExpress Store @ Guition Store](https://www.aliexpress.com/item/1005007566332450.html)
- [Documentation (unofficial)](https://github.com/Shadowtrance/jc3248w535c)
