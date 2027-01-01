# Forma

Inspired by [u/Anxious-Inevitable97’s cards](https://www.reddit.com/r/homeassistant/comments/1yvyh4i/my_attempt_at_building_my_own_set_of_cards_and/) and [Glass Cards by Martin Argalaš](https://github.com/martinargalas/glass-cards). The device illustrations and room images were created for this example.

![Forma in Vitro](demo/studio-tablet.jpg)

Use the bottom bar to move between the house and four rooms. Tap the lamp button on a room photograph to switch its light. Tap the rest of the picture to enter. The dial indicates the setpoint. The larger number shows the measured temperature.

Try the fan, shade and light switches. The player offers track selection, play, pause and fixed volume levels. Every room shares the same player. The sample artwork stays the same when the track changes. The lock opens the device details.

[Light mode on a phone](demo/afternoon-phone.jpg) · [A room on a phone](demo/studio-phone.jpg) · [Dark mode on a tablet](demo/night-tablet.jpg)

## Install in Home Assistant

Use Home Assistant 2026.10 or later for `view_columns`. This prototype uses core sections, picture elements, state labels and actions. It requires no custom cards. The files in `demo` are only for the preview.

1. Copy the entire [www/forma](www/forma) directory into the `www` folder beside `configuration.yaml`. The result should be `www/forma/phone-stage.png`. If you just created `www`, restart Home Assistant. The stage image is transparent by design.
2. Put [forma-theme.yaml](forma-theme.yaml) in `themes`. If needed, add `themes: !include_dir_merge_named themes` under the existing `frontend:` key in `configuration.yaml` and restart. If the themes directory is already configured, reload themes. Each view selects **Forma**.
3. Choose [dashboard.yaml](dashboard.yaml) for animation or [dashboard-still.yaml](dashboard-still.yaml) for still images. Both need the same assets. Use the [sample states](demo/states.json) to map the 30 fictional IDs to your own entities. Search every view and all four layouts for conditions, service targets, labels and tap actions. Remove the matching elements and targets together if you omit a device.
4. In **Settings → Dashboards**, create a separate dashboard. Open **Edit dashboard → ⋮ → Raw configuration editor**, paste the adapted YAML and save. Exit edit mode. Confirm each target and scene before testing on your home. Actions on this dashboard control real devices.
5. To remove it, delete that dashboard and remove its theme and artwork if no other dashboard uses them.

## Entity notes

For each of `living`, `kitchen`, `bedroom` and `studio`, use a dimmable light, a thermostat, a fan, a cover and a humidity sensor. The presets send brightness at 25%, 60% and 100%. The thermostat reads `current_temperature` and `temperature`, and sends 19, 21 or 23 °C. Adjust all setpoints and labels together if your thermostat uses other units. The cover reports `open` or `closed`. A fan spins while its state is `on`.

Use a 24-hour `sensor.time`. The vacuum `vacuum.pip` must support start and pause. Its moving image appears while its state is `cleaning`. The example assumes two states for switches and shades. An offline or transitioning device may leave a control blank or show its inactive image.

| Entity | What the dashboard expects |
|---|---|
| `sensor.lights_on` | Count of lights that are on in the four rooms, from 0 to 4. |
| `sensor.fans_on` | Count of fans that are on, from 0 to 4. |
| `sensor.blinds_open` | Count of open covers, from 0 to 4. |
| `sensor.demand_kw` | Household power usage in kilowatts. The preview adds 3.6 kW when the car charges. |
| `media_player.stereo` | Use a player that supports play and pause. Forma also reads media_title, media_artist and volume_level, and calls next track, previous track and set volume. |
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
      - name: Fans on
        state: >-
          {{ expand('fan.living', 'fan.kitchen', 'fan.bedroom', 'fan.studio')
             | selectattr('state', 'eq', 'on') | list | count }}
      - name: Blinds open
        state: >-
          {{ expand('cover.living', 'cover.kitchen', 'cover.bedroom', 'cover.studio')
             | selectattr('state', 'eq', 'open') | list | count }}
```

## Motion and testing

The dashboard uses Home Assistant’s built-in cards. The animations need Android 9 or later and a Vitro build with animated WebP support. Use [the still version](dashboard-still.yaml) to keep the same controls with static pictures.

The [demo](demo) is a fictional home. Each preset in [scenes.json](demo/scenes.json) selects a view, chooses light or dark mode and updates the [initial states](demo/states.json). Only the website simulates these devices. When you install the dashboard in Home Assistant, its actions use your entities.

The screenshots come from [Vitro 0.0.1 (experimental)](https://github.com/GlassworksHQ/glassworks/tree/4289d5501ece47bae24f102ef3cb7c3dd438a323/engines/engine-vitro) in host tests with Robolectric’s Android 14 graphics. The phone captures are 1080 × 2340. The 1280 × 800 tablet produces a 1280 × 809 full-page capture including the bottom margin. A short panel may scroll vertically. The native tests also covered a portrait tablet and a compact landscape panel. Actions were tested on Home Assistant frontend build `20261028.5` using a local simulator. Physical panels are untested.

The YAML and artwork are covered by the [Glassworks MIT license](../../LICENSE).
