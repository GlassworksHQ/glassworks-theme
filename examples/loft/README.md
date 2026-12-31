# Loft

Loft is a Vitro-native adaptation of [Rudy Mens’s Home Assistant Dashboard](https://github.com/ruudmens/home-assistant-dashboard) (LazyAdmin.nl). The room pictures, appliance artwork, wall layout and separate phone composition come from that project. Rudy credits [Handj for the original wall concept](https://dribbble.com/shots/20757344-Smart-Home-Concept-Design-originality).

![The Christmas living room, electricity, weather, car and lights in Vitro](demo/christmas-tablet.jpg)

Tap the living room to switch the Christmas tree in and out of the picture. **All Lights** changes the room lighting, and the car starts or stops charging. Tap the electricity or weather reading to inspect its sensor.

- **Wall panel** — The four buttons under the sofa run Cooking, Cozy, Board Games and Lights On. Tap the narrow strip on the right or the active home icon to reach the speaker, vacuum and bedroom.
- **Phone and portrait tablet** — The speaker and vacuum are on the first screen. Tap the arrow on the living room picture for the four scene buttons. The bottom row opens Home, Garage and Game room.
- **Rooms** — Tap the garage or bedroom picture to turn the lights on or off. Tap a mark on the vertical scale to set one of five temperatures or brightness levels. The control is stepped. Hold a device to open its Home Assistant details.

| Morning | Garage | Bedroom |
|---|---|---|
| ![Phone with the vacuum cleaning](demo/morning-phone.jpg) | ![Phone showing the garage heat pump](demo/garage-phone.jpg) | ![Phone showing the bedside light at 25%](demo/bedroom-phone.jpg) |

## Install

Use Home Assistant 2026.10 or later for `view_columns`. The five views use built-in sections, picture elements, conditions and actions. The theme changes the frame and navigation with light and dark mode. The photographic tiles keep their dark styling. You can use this example without HACS, card-mod or custom JavaScript.

1. Copy the whole [www/loft](www/loft) directory, including its [MIT notice](www/loft/LICENSE.txt), to `www/loft` beside `configuration.yaml`. If you just created `www`, restart Home Assistant. Check that `/local/loft/phone-stage.png` loads. It is intentionally transparent.
2. Put [loft-theme.yaml](loft-theme.yaml) in `themes`. Check that `frontend:` in `configuration.yaml` includes `themes: !include_dir_merge_named themes`. Restart once if you add the line. Otherwise run **Reload themes**. Each view selects Loft.
3. Use the [entity list](#helpers) below to replace the fictional IDs in [dashboard.yaml](dashboard.yaml). Update all four layouts in every view. Check actions, conditions, labels and service targets. Keep each picture and its transparent tap area aligned. If you leave a device out, remove its pictures, labels, actions and conditions together.
4. Create a separate dashboard in **Settings → Dashboards**. Open **Edit dashboard → ⋮ → Raw configuration editor**, paste the adapted YAML and save. Exit edit mode to check visibility. Try the views in both orientations. Confirm what each scene and switch controls before tapping, especially the charger and heat pump.
5. To undo, delete the new dashboard. Remove only files and helpers that other dashboards and automations don’t use.

## Helpers

[The sample home](demo/states.json) shows all 38 IDs, example values and attributes. The demo files are for previewing the dashboard. Home Assistant uses your own entities and scenes.

| Feature | Example entities and values |
|---|---|
| Time | Enable Time & Date’s `sensor.time` in 24-hour format. Use a short `sensor.date_line`, such as “Sunday 20 December”. |
| Living room | `light.living` selects the lit picture. `input_boolean.winter` switches between the regular and Christmas artwork. It only changes the picture unless you link it to an automation. |
| Indoor lights | Create or use a light group for `light.all_indoor`. The demo groups `light.living`, `light.bedroom`, `light.bedside` and `light.game`. |
| Scenes | `scene.cooking_mode`, `scene.cozy_mode`, `scene.gameboard_mode`, `scene.lights_on`. Include the three toggles `input_boolean.scene_cooking`, `input_boolean.scene_cozy` and `input_boolean.scene_gameboard` in your scenes. Turn on the matching toggle and clear the others. Lights On clears all three. The toggles highlight the buttons and select the cozy picture. |
| Electricity | `sensor.price` is a short whole number in öre. `sensor.price_range` is a short range such as “20 – 117.5”. `sensor.price_hour` runs from `0` to `23` without a leading zero. `sensor.price_shape` selects `morning`, `evening` or `flat`. |
| Weather | `sensor.outdoor_temperature` is the current temperature. `sensor.weather_summary` and `sensor.weather_range` are short lines. `sensor.weather_shape` selects `dip`, `rise`, `fall` or `steady`. |
| Car | `switch.charger` controls charging. `sensor.car_range` is in km and `sensor.car_fuel` is a percentage. |
| Media and cleaning | `media_player.stereo` supports play/pause. `vacuum.pip` supports start and return to base. `sensor.vacuum_level` is the battery percentage. `fan.living` controls ventilation on the phone. |
| Garage | `light.garage`, `light.carport`, `switch.heat_pump`, `fan.garage` and `climate.garage`. The five setpoints are 5, 10, 15, 20 and 25 °C. Match the actions, markers and scale to the limits of your device. |
| Game room | `light.game` and `switch.console`. The room light changes the large image. The console switch changes its own tile. |
| Bedroom | `light.bedroom`, `cover.bedroom`, `fan.bedroom` and a dimmable `light.bedside`. The lamp has off, 25%, 50%, 75% and 100% steps. |

The price and weather **readings** come from your sensors. The colored bands and curves are preset illustrations selected by the two shape sensors. They do not plot a time series. The hour marker follows the hour sensor. The pictures include English labels and “öre”. The YAML adds °, km and % to unitless values. Remove the corresponding `suffix` when your entity already displays a unit.

For the date and hour, you can add these template sensors to `configuration.yaml`. If you already have `template:`, append only the list item under it. Reload template entities and confirm the IDs in **Developer tools → States**.

```yaml
template:
  - sensor:
      - name: Date line
        state: "{{ now().strftime('%A') }} {{ now().day }} {{ now().strftime('%B') }}"
      - name: Price hour
        state: "{{ now().hour }}"
```

## Motion and verification

The fan spins while it is on. The vacuum’s cleaning trail moves while it is cleaning. Animated WebP playback needs Android 9 or later and a Vitro build with animated picture-element support. For a still version, replace the seven animation paths containing `-fan-blades-` or `-vacuum-trail-` with their matching `-still.webp` files. The site offers a Motion switch and follows reduced-motion preferences.

The [demo](demo) uses fictional devices and four presets. Its screenshots come from [Vitro 0.0.1 (experimental)](https://github.com/GlassworksHQ/glassworks/tree/4289d5501ece47bae24f102ef3cb7c3dd438a323/engines/engine-vitro) using Robolectric’s Android 14 native graphics in host tests. The phone is 1080 × 2340 and the tablet is 1280 × 800. We also rendered a portrait tablet and a short landscape panel, and tested the controls in the Home Assistant frontend build `20261028.5` against a local simulator. Physical panels are untested.

## Source and license

Glassworks adapted [Rudy’s source at deb1e15](https://github.com/ruudmens/home-assistant-dashboard/tree/deb1e15946e09ca3d997a47e31c109319e23336a), resized and layered the artwork, and rebuilt the dashboard with native cards and fictional controls. The [upstream MIT license](www/loft/LICENSE.txt) covers the original work, copyright © 2026 Rudy Mens – LazyAdmin.nl. The [Glassworks MIT license](../../LICENSE) covers the additions. Keep both notices when sharing a copy.
