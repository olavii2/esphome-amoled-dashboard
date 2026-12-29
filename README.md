# HomePuck: smart display for Home Assistant and Bambu Lab (ESPHome)

HomePuck is a small round smart display for **Home Assistant**, with a 3D-printed battery case and a charging dock.

🇫🇮 [Suomeksi](README.fi.md) · 🖨️ [HomePuck on MakerWorld](https://makerworld.com/en/models/3914911-homepuck-home-assistant-bambu-smart-display)

Built for the **Waveshare ESP32-S3-Touch-AMOLED-1.75**. The software runs on ESPHome, so there is nothing to program: you only fill in the names of your own entities.

![Display in the charging dock, showing the home page](docs/images/photos/docked.jpg)

## What it shows

| Page | Contents |
|---|---|
| **Home** | Clock, date, outdoor and indoor temperature, and an outer ring for electricity price or any other number |
| ↕ **Electricity price** | Swipe down on the home page: price curve of the day, with the lowest and highest price |
| ↕ **Calendar** | Swipe up on the home page: the next events from your Home Assistant calendars |
| **Printer** | Bambu Lab print progress, time left and finish time, layer, temperatures. Opens by itself when a print starts, pauses or ends |
| ↕ **Filaments** | Swipe down on the printer page: color, material and amount left in each AMS slot, humidity and drying time |
| ↕ **Picture** | Swipe up on the printer page: preview picture of the print |
| **Light** | On/off, brightness ring, scenes, effects, whites and colors for one light |

![All pages with example data](docs/images/screens.png)

Swipe left or right in the middle of the screen to change pages. The price, calendar, printer and light pages can be hidden, and every text on the screen can be translated in the settings.

The screen dims by itself, dims more at night, and the home page moves a few pixels every minute to reduce burn-in.

## Case and dock

| | |
|---|---|
| ![Case from the front with the USB-C port](docs/images/photos/case-front.jpg) | ![Case from behind with the battery cover](docs/images/photos/case-back.jpg) |
| ![Dock from the front with the USB-C plug](docs/images/photos/dock-front.jpg) | ![Dock from behind with the cable](docs/images/photos/dock-back.jpg) |

## Wall mount (optional)

Two printed parts hang the display on an **acoustic slat panel** with 13 mm gaps, without screws or glue. The holder comes in four angles, 0°, 5°, 10° and 15°, and there is a shelf for the charging dock.

![Holders at four angles and the dock shelf on a slat panel](docs/images/wall/wall-options.png)

The 0° and 15° holders and the dock shelf are printed and work as intended. The 5° and 10° holders have only been checked in the 3D model.

| | |
|---|---|
| ![HomePuck in its dock on the wall](docs/images/photos/wall-dock.jpg) | ![HomePuck in the 15 degree holder](docs/images/photos/wall-15deg.jpg) |

See [Wall mount](docs/wall-mount.md) for the files, print settings and assembly.

## Parts list

| Part | Quantity |
|---|---|
| Waveshare ESP32-S3-Touch-AMOLED-1.75 (without the original case) | 1 |
| LiPo cell 103454, max 34.5 × 55 × 10.3 mm, with protection circuit and MX1.25 2-pin plug | 1 |
| M3 × 10 countersunk screw | 8 |
| USB-C cable with a straight plug | 1 |
| Rubber feet, Ø 7 mm (optional) | 4 |

Two screws close the case, two tighten the plug clamp and four hold the bottom of the dock. Screws in the case must not be longer than 10 mm.

> **Battery warning.** Check the polarity with a multimeter before you connect the battery, and compare it with the + and − marks next to the BAT connector. Battery plugs are not wired the same way by every seller, and a reversed battery can damage the board and is a fire risk. Do not use a swollen, dented or punctured cell, and do not leave the first charge unattended.

## Get started

1. [Install the software](docs/software.md), while the BOOT button is still within reach
2. [Print and assemble the case and dock](docs/assembly.md)
3. Optional: [hang it on an acoustic slat panel](docs/wall-mount.md)

## Files

| Folder | Contents |
|---|---|
| `stl/` | Printable parts, already in print orientation. A ready print profile is on [MakerWorld](https://makerworld.com/en/models/3914911-homepuck-home-assistant-bambu-smart-display) |
| `esphome/` | Dashboard code, example settings and example secrets |
| `docs/` | Assembly, wall mount and software instructions |

## License

© 2026 olavii2. Everything in this repository is licensed under [CC BY-NC 4.0](LICENSE): you may share and adapt it for non-commercial purposes if you give credit and link to this repository. You may not sell the files or prints made from them.

This is a hobby project. It is not affiliated with Waveshare, Home Assistant, ESPHome, Bambu Lab or Philips Hue.
