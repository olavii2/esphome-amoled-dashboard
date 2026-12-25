# Install the software

You need Home Assistant and **ESPHome 2026.12 or newer** (ESPHome Device Builder).

## 1. Secrets

In ESPHome Device Builder, open the menu (⋮) → **Secrets** and add the missing lines from `esphome/secrets.example.yaml`. The display uses 2.4 GHz Wi-Fi.

## 2. Settings

1. Copy `esphome/my-display.example.yaml` to your computer as `amoled-display.yaml`.
2. Replace the entities under `substitutions` with your own. You find their names in Home Assistant under **Settings → Devices & services → Entities**.
3. Choose **Create device → Import from file** and select your file.
4. Press **Validate**.

The dashboard code is downloaded from GitHub when you compile. To keep everything local, copy `amoled-dashboard.yaml` to the same folder and use the `!include` line in the example.

## 3. First installation

1. Connect the display to your computer with a USB-C **data** cable. Use Chrome or Edge.
2. Choose **Install → Plug into this computer** and follow the steps. The first build can take a long time.
3. If the port does not appear, disconnect USB and battery, hold **BOOT**, connect USB and release the button.

Later updates go over Wi-Fi: **Install → On the network**.

## 4. Home Assistant

1. Open **Settings → Devices & services** and add the discovered display. If it is not found, add the **ESPHome** integration with the IP address of the display and port 6053.
2. Open the display's settings in the ESPHome integration and turn on **Allow the device to perform Home Assistant actions**. Without this the light page cannot control anything and the calendar page stays empty.

ESPHome may show *Encryption mismatch* until this step. Home Assistant creates the encryption key when you add the display, so there is no need to reinstall.

## Settings

Put any of these under `substitutions` in your own file.

| Setting | Meaning |
|---|---|
| `rotation` | `"90"` = USB-C down, `"270"` = USB-C up |
| `price_sensor`, `price_unit`, `price_decimals` | Value for the outer ring |
| `price_max`, `price_low`, `price_high` | Full ring, green below, red above |
| `price_today_attribute` | Attribute of `price_sensor` with the prices of the day, by default `today` |
| `calendars` | One or more calendars: `"calendar.family, calendar.work"`. Empty = no calendar page |
| `calendar_days` | How many days ahead to look for events, by default `"14"` |
| `printer` | Bambu Lab entity name without `_print_status` |
| `printer_status`, `printer_progress`, … | Set one by one if your entity names differ |
| `hide_price_page`, `hide_printer_page`, `hide_light_page`, `hide_filament_page` | `"true"` hides the page |
| `ams_1` … `ams_4` | Entity names of the AMS units without `_tray_1`. The defaults are `ams_1`, `ams_2`, `ams_3` and `ams_128` (AMS HT). Units without data are left out |
| `ams_1_name` … `ams_4_name` | Names shown on the screen |
| `home_assistant_url` | IP address of Home Assistant, for example `http://192.168.1.10:8123`. Turns on the picture page |
| `printer_picture` | Image entity, by default `image.<printer>_cover_image` |
| `light_entity`, `light_name` | The light to control |
| `light_scene_area` | Where the scenes in the Modes list come from. Empty = the area of the light |
| `light_scenes` | Your own list instead of the automatic one: `"scene.one\|Name; scene.two\|Name"` |
| `light_segments`, `light_segment_prefix` | For lights whose segments are separate entities, `"0"` = none |
| `kelvin_min`, `kelvin_max` | White range of your light |
| `brightness_active`, `brightness_dimmed`, `brightness_night` | `0.01`–`1.0` |
| `night_start`, `night_end` | Hours for the night brightness |
| `dim_after`, `home_after` | When to dim and when to return to the home page |
| `timezone`, `time_format`, `date_format` | For example `"%I:%M"` and `"%m/%d"` |
| `txt_…` | All texts on the screen |

The printer page uses the entity names of the [Bambu Lab integration](https://github.com/greghesp/ha-bambulab). Other printers work if you provide the same kind of sensors: the status must be `running`, `pause`, `finish`, `failed`, `prepare` or `idle`, and the remaining time must be in hours.

### Electricity price and calendar

Swipe down on the home page to see the price curve of the day. The colors follow `price_low` and `price_high`, and the white line is the current time. The page needs a sensor with today's prices as a plain list of numbers in an attribute, for each hour or each quarter. The [Nord Pool integration from HACS](https://github.com/custom-components/nordpool) works as it is. If your sensor has the list under another name, set `price_today_attribute`.

Swipe up on the home page to see the next four events from the calendars in `calendars`. They are requested from Home Assistant each time you open the page.

### Filaments and picture

Swipe down on the printer page to see the filaments, and swipe up to see the picture. Swipe the other way to go back. A blue ring marks the slot in use. The amount left is shown only when the AMS knows it, which normally requires Bambu Lab spools with an RFID tag, and it turns yellow below 15 %.

The picture is loaded from Home Assistant when you open the page. If it says *No picture*, check that the address starts with `http://` and that the image entity shows a picture in Home Assistant.

### Scenes

The Modes list shows the Home Assistant scenes in the same area as the light, so a scene added or renamed in the Hue app appears without updating the display. The list is refreshed each time you open the light page. If the scenes are in another area, write its name, or any entity in it, in `light_scene_area`. To leave a scene out, hide it in Home Assistant. This needs the Recorder integration, which is on by default.

### Philips Hue gradient strip

Hue segments share on/off and brightness, only the color is separate. Example for five segments:

```yaml
  light_segments: "5"
  light_segment_prefix: light.my_strip_segment_
  kelvin_min: "1000"
  kelvin_max: "20000"
```

## Problems

| Problem | Solution |
|---|---|
| Picture is upside down | Change `rotation` |
| `--` instead of values | Check the entity name and that the display is added to Home Assistant |
| Light does not react | Turn on *Allow the device to perform Home Assistant actions* |
| "Could not change" on the mode page | Same permission, or the scene in `light_scenes` does not exist |
| *No price data* | Check in Home Assistant that `price_sensor` has the attribute in `price_today_attribute` |
| *Calendar not available* | Check the names in `calendars` and turn on *Allow the device to perform Home Assistant actions* |
| Connection drops | Move the display closer to the access point. The log should show about −70 dBm or better |
