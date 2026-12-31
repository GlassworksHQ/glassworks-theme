# Harbor

Inspired by [u/rodyon009’s dashboard](https://www.reddit.com/r/homeassistant/comments/1yq7o31/i_finally_got_my_home_assistant_dashboard_the_way/) and [Origami by hazymorning](https://github.com/hazymorning/origami). The skyline and controls were drawn for this example.

![Harbor in Vitro](demo/afternoon-tablet.jpg)

Tap a room for its controls, or tap a small bulb to switch a lamp directly. **Lights** puts the four dimmers together. **Energy** shows demand, solar and the car. Tap the car charger to switch it. The speaker controls playback, and the vacuum moves while cleaning.

The skyline changes with the theme. The temperature and weather text come from Home Assistant. The lock opens the device details.

[Light mode on a phone](demo/afternoon-phone.jpg) · [Energy on a phone](demo/power-phone.jpg) · [Dark mode on a tablet](demo/night-tablet.jpg)

## Install in Home Assistant

Use Home Assistant 2026.10 or later for `view_columns`. This prototype uses core sections, picture elements, state labels and actions. It requires no custom cards. The files in `demo` are only for the preview.

1. Copy the entire [www/harbor](www/harbor) directory into the `www` folder beside `configuration.yaml`. The result should be `www/harbor/phone-stage.png`. If you just created `www`, restart Home Assistant. The stage image is transparent by design.
2. Put [harbor-theme.yaml](harbor-theme.yaml) in `themes`. If needed, add `themes: !include_dir_merge_named themes` under the existing `frontend:` key in `configuration.yaml` and restart. If the themes directory is already configured, reload themes. Each view selects **Harbor**.
3. Choose [dashboard.yaml](dashboard.yaml) for animation or [dashboard-still.yaml](dashboard-still.yaml) for still images. Both need the same assets. Use the [sample states](demo/states.json) to map the 34 fictional IDs to your own entities. Search every view and all four layouts for conditions, service targets, labels and tap actions. Remove the matching elements and targets together if you omit a device.
4. In **Settings → Dashboards**, create a separate dashboard. Open **Edit dashboard → ⋮ → Raw configuration editor**, paste the adapted YAML and save. Exit edit mode. Confirm each target and scene before testing on your home. Actions on this dashboard control real devices.
5. To remove it, delete that dashboard and remove its theme and artwork if no other dashboard uses them.

## Entity notes

For each of `living`, `kitchen`, `bedroom` and `studio`, use a dimmable light, a thermostat, a fan, a cover and a humidity sensor. The presets send brightness at 25%, 60% and 100%. The thermostat reads `current_temperature` and `temperature`, and sends 19, 21 or 23 °C. Adjust all setpoints and labels together if your thermostat uses other units. The cover reports `open` or `closed`. A fan spins while its state is `on`.

Use a 24-hour `sensor.time`. The vacuum `vacuum.pip` must support start and pause. Its moving image appears while its state is `cleaning`. The example assumes two states for switches and shades. An offline or transitioning device may leave a control blank or show its inactive image.

| Entity | What the dashboard expects |
|---|---|
| `sensor.date_line` | Keep the date short, such as “Sun, July 18”. |
| `sensor.lights_on` | Count of lights that are on in the four rooms, from 0 to 4. |
| `sensor.demand_kw` | Household power usage in kilowatts. The preview adds 3.6 kW when the car charges. |
| `sensor.solar_kw` | Solar production in kilowatts. |
| `sensor.outdoor_temperature` | Outdoor temperature without a unit in the state. |
| `sensor.sky_short` | A short weather description, such as “Sunny”. |
| `sensor.car_battery` | Battery percentage, from 0 to 100. |
| `switch.charger` | A switch that enables charging. Check the target before using it. |
| `media_player.stereo` | Use a player that supports play and pause. |
| `lock.entry` | The lock icon reads the entry lock state and opens details when tapped. |
| `scene.evening` | Evening scene. In the preview, three lights remain on and the blinds close. |
| `scene.good_night` | Good-night scene. The preview closes the blinds, turns the lights off and leaves the bedroom fan running. |

## Helpers

Use your own sensors if you already have them. To create the example counters, replace the room IDs below with the same ones you used in the dashboard. Add the sensor list to your existing `template` configuration, or create that section once. Reload template entities and check the resulting IDs in Developer Tools.

```yaml
template:
  - sensor:
      - name: Lights on
        state: >-
          {{ expand('light.living', 'light.kitchen', 'light.bedroom', 'light.studio')
             | selectattr('state', 'eq', 'on') | list | count }}
      - name: Date line
        state: >-
          {{ now().strftime('%a, %b') }} {{ now().day }}
```

## Motion and testing

The dashboard uses Home Assistant’s built-in cards. The animations need Android 9 or later and a Vitro build with animated WebP support. Use [the still version](dashboard-still.yaml) to keep the same controls with static pictures.

The [demo](demo) is a fictional home. Each preset in [scenes.json](demo/scenes.json) selects a view, chooses light or dark mode and updates the [initial states](demo/states.json). Only the website simulates these devices. When you install the dashboard in Home Assistant, its actions use your entities.

The screenshots come from [Vitro 0.0.1 (experimental)](https://github.com/GlassworksHQ/glassworks/tree/4289d5501ece47bae24f102ef3cb7c3dd438a323/engines/engine-vitro) in host tests with Robolectric’s Android 14 graphics. The phone captures are 1080 × 2340. The 1280 × 800 tablet produces a 1280 × 809 full-page capture including the bottom margin. A short panel may scroll vertically. The native tests also covered a portrait tablet and a compact landscape panel. Actions were tested on Home Assistant frontend build `20261028.5` using a local simulator. Physical panels are untested.

The YAML and artwork are covered by the [Glassworks MIT license](../../LICENSE).
