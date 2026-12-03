---
title: "Seeed Studio reTerminal Sticky"
vendor: Seeed Studio
psram: true
sdcard: true
recommended: false
community: true
incubating: true
---

A 3.97" magnetic e-paper note display with an 800x480 touchscreen, ESP32-S3, 8 MB PSRAM and a 750 mAh battery.

> [!WARNING]
> Units ship with either an `SSD1677` or an `SSD2677` display controller. Detects both at boot; only the `SSD1677` path has been validated on hardware so far.

## Feature support

| Feature | Status | Notes |
|-|-|-|
| Display | ✅ | 3.97" 800x480 e-paper, 8 gray shades. `SSD1677`/`SSD2677` auto-detected |
| Touch | ✅ | `GT911` |
| Wi-Fi | ✅ | |
| Bluetooth | ✅ | |
| IMU | ✅ | `LSM6DS3TR-C` |
| Temperature and humidity | ✅ | `SHT40` |
| Real-time clock | ✅ | `PCF8563` |
| Power status | ✅ | `BQ27220` fuel gauge and `BQ25616` charger status |
| Power off | ✅ | Releases the hardware power latch |
| Deep sleep | ✅ | Wake on POWER/OK, UP or DOWN |
| SD card | ✅ | |
| Microphone | ✅ | PDM `MSM261DDB020`; the mic rail is enabled only during capture |
| Buzzer | ✅ | Plays a short tune on cold boot; power-off is silent |
| Physical buttons | ✅ | POWER/OK, UP and DOWN |
| USB Mass Storage | ❌ | No native USB; the USB-C port is a UART bridge |

## Usage notes

- POWER/OK is the AI button in the factory firmware. In Tactility it is a normal button, alongside UP and DOWN.
- E-paper updates are slow. Partial refreshes take a few hundred milliseconds and a full refresh flashes for one to two seconds. The driver also performs a full refresh after a period of inactivity to clear ghosting.
- Rotating the device redraws the screen, which clears the e-paper.
- The USB-C port is a `CH343P` USB-UART bridge, not native USB. Use it for flashing and the serial console; USB Mass Storage and USB HID aren't available.
- The microphone rail is only powered while an app has a capture stream open. Input gain is set for the quieter PDM microphone on this board.
- Charging and battery level are reported by the `BQ27220`; charger status comes from the `BQ25616` STAT pin.

## Known issues

- Display refresh is slower than the factory firmware.
- The `SSD2677` display variant is detected automatically, but only `SSD1677` hardware has been validated.

## Links

- [Product page](https://www.seeedstudio.com/reTerminal-Sticky-p-6861.html)
- [Official documentation](https://www.seeedstudio.com/sticky/docs/en/quick-start/)
- [GitHub](https://github.com/Seeed-Projects/OSHW-reTerminal-Sticky)
