# Opal

A dial of frosted glass floats over a sky of layered color. The refraction is drawn into the artwork. Preset highlights, device switches, and the fan respond to Home Assistant.

![Opal in Vitro](demo/morning-tablet.jpg)

## Entity notes

| Sample entity | Expected reading or action |
| --- | --- |
| `climate.living` | A thermostat with a single Celsius target in its `temperature` attribute. The three buttons call `climate.set_temperature` with 19, 21 and 23 °C. |
| `light.living`, `fan.living`, `switch.purifier` | Toggle one device at a time. The fan blades spin while the fan is on. |
| `cover.living` | A blind that supports opening and closing. |
| `sensor.time`, `sensor.day_line`, `sensor.outside_line` | A 24-hour clock and two short text sensors, for example “Friday, June 18” and “Partly cloudy · 18°”. |

The clock can use the Time & Date integration. Use existing helper sensors for the two text lines or remove their labels. The sky and weather illustration follow the theme. Only the text reports weather. The glass dial displays the thermostat setpoint. If your thermostat uses Fahrenheit, adapt the preset artwork, values and highlight conditions before use.

## Try the dashboard

1. Use Home Assistant 2026.10 or newer for the section visibility conditions. Copy `www/opal` into the `www` folder beside `configuration.yaml`. Keep the directory name and all its files. Some layouts share artwork. If this is your first `www` folder, restart Home Assistant once.
2. Copy [opal-theme.yaml](opal-theme.yaml) into your `themes` directory and reload themes. If you have never enabled themes, add `themes: !include_dir_merge_named themes` under the existing `frontend:` key in `configuration.yaml`, then restart. The view selects the Opal theme and follows the profile's light or dark mode.
3. Replace the sample IDs in **all four layouts** in [dashboard.yaml](dashboard.yaml) or [dashboard-still.yaml](dashboard-still.yaml). Review the actions before you connect real devices. The [initial states](demo/states.json) and [scene presets](demo/scenes.json) show fictional values and attributes for testing.
4. Create a new empty dashboard in **Settings → Dashboards**. Open its raw configuration editor, paste the edited YAML, save and exit edit mode. Hold a control for the device's details.

To remove the example, delete the new dashboard. Remove the theme and artwork only if other dashboards do not use them.


[Phone](demo/morning-phone.jpg) · [Night on a phone](demo/night-phone.jpg) · [Night on a tablet](demo/night-tablet.jpg)

## Motion and testing

The dashboard uses Home Assistant’s built-in cards. The animations need Android 9 or later and a Vitro build with animated WebP support. Use [the still version](dashboard-still.yaml) to keep the same controls with static pictures.

The [demo](demo) is a fictional home. Each preset in [scenes.json](demo/scenes.json) selects a view, chooses light or dark mode and updates the [initial states](demo/states.json). Only the website simulates these devices. When you install the dashboard in Home Assistant, its actions use your entities.

The screenshots come from [Vitro 0.0.1 (experimental)](https://github.com/GlassworksHQ/glassworks/tree/4289d5501ece47bae24f102ef3cb7c3dd438a323/engines/engine-vitro) in host tests with Robolectric’s Android 14 graphics. The phone captures are 1080 × 2340. The 1280 × 800 tablet produces a 1280 × 809 full-page capture including the bottom margin. A short panel may scroll vertically. The native tests also covered a portrait tablet and a compact landscape panel. Actions were tested on Home Assistant frontend build `20261028.5` using a local simulator. Physical panels are untested.

The YAML and artwork are covered by the [Glassworks MIT license](../../LICENSE).
