# Rooms

An Uplight dashboard built with core Home Assistant cards only. Every room is a lamp along a single hairline: tap a room to open its brightness and controls, or tap the bulb under the line to switch its light in place.

It adapts automatically by available view columns (`view_columns` 1, 2, or 3) across portrait phones, 2:1 wall panels (Aqara S1 Plus), 16:10 displays (Shelly Wall Display XL), tablets, and desktop browsers with or without a docked sidebar, in both dark and light mode.

## Aqara S1 Plus (2:1)

![Rooms overview in dark mode on Aqara S1 Plus](s1-home-dark.jpg)

![Rooms overview in light mode on Aqara S1 Plus](s1-home-light.jpg)

![Living room controls in dark mode on Aqara S1 Plus](s1-living-dark.jpg)

![Living room controls in light mode on Aqara S1 Plus](s1-living-light.jpg)

## Shelly Wall Display XL (16:10)

![Rooms overview in dark mode on Shelly Wall Display XL](xl-home-dark.jpg)

![Rooms overview in light mode on Shelly Wall Display XL](xl-home-light.jpg)

## Phone (portrait)

| Dark | Light |
|---|---|
| ![Rooms overview in dark mode on a phone](phone-home-dark.jpg) | ![Rooms overview in light mode on a phone](phone-home-light.jpg) |

The [demo](demo) includes fictional starting states, four scenes and screenshots from Vitro’s Android test app (engine 0.0.1, experimental) on Android 10 emulators at 1080 × 2340 and 1280 × 800.

## What it needs

- **No HACS cards**, no card-mod, and no JavaScript. Every view uses only core Home Assistant cards (`sections`, `picture-elements`, and `tile`) and `view_columns` visibility conditions (Home Assistant 2026.10 or later).
- The **Glassworks Uplight** theme selected in your user profile, plus `rooms-canvas-theme.yaml` from this folder so the lamp area has no card border or fill.
- Home Assistant's built-in **Time & Date** integration (`sensor.time`) and five template sensors for the weather line and each room's brightness percentage.

## Steps

1. Install **Glassworks Uplight** (see the [main README](../../README.md)) and select it in your Home Assistant profile.
2. Copy the folder `www/rooms` to `www/rooms` next to your `configuration.yaml`. If you didn't have a `www` folder before, restart Home Assistant.
3. Copy `rooms-canvas-theme.yaml` into your `themes` folder and run **Reload themes** (`frontend.reload_themes`). Only the lamp cards in this dashboard use it.
4. Add the sensors in [Helpers](#helpers) below:
   - If your `configuration.yaml` does not have a `template:` key yet, add the block and **restart Home Assistant** (the reload action only appears after `template:` has loaded once).
   - If you already have a `template:` key, append the `- sensor:` block under your existing `template:` key instead of adding a second one, then run **Reload template entities** (`template.reload`).
5. Create a new dashboard, open its **Raw configuration editor**, and paste `dashboard.yaml`.
6. Follow [Make it yours](#make-it-yours) to swap in your own entities and remove any tiles you don't have. Room navigation uses relative paths (`living`, `kitchen`, `study`, `bedroom`, `home`), so the dashboard works under any URL slug.

## Entities

| Entity | What it is |
|---|---|
| `light.living`, `light.kitchen`, `light.study`, `light.bedroom` | The four room lights (dimmable or on/off; room labels come from each light's `friendly_name`) |
| `sensor.living_temperature`, `sensor.kitchen_temperature`, `sensor.study_temperature`, `sensor.bedroom_temperature` | Room temperature sensors |
| `sensor.living_brightness`, `sensor.kitchen_brightness`, `sensor.study_brightness`, `sensor.bedroom_brightness` | Template sensors showing each dimmable room light's brightness as `0`–`100` `%` (see [Helpers](#helpers)) |
| `sensor.time` | Current time from the Time & Date integration |
| `sensor.weather_line` | Short weather summary using your weather entity's translated state and temperature unit, such as `"Partly cloudy, 57 °F"` or `"Clear, 14 °C"` |
| `binary_sensor.patio_door` | Door sensor (`device_class: door`); shows an amber dot while open and opens Patio door details on tap |
| `sensor.home_power` | Whole-home power sensor in watts for the 24-hour trend graph on 2- and 3-column layouts |
| `climate.living`, `climate.kitchen`, `climate.study`, `climate.bedroom` | Room heating thermostats |
| `media_player.living`, `media_player.kitchen`, `media_player.study`, `media_player.bedroom` | Room speakers |
| `cover.living_blinds`, `cover.study_blinds`, `cover.bedroom_blinds` | Room blinds |
| `fan.kitchen_extractor` | Kitchen extractor fan |

## Helpers

Add `sensor.time` via **Settings → Devices & services → Add integration → Time & Date** (choose **Time**), then add these template sensors in `configuration.yaml` (replace `weather.home` and the room lights with your own; if you already have a `template:` section, add `- sensor:` under it):

```yaml
template:
  - sensor:
      - name: Weather line
        unique_id: rooms_weather_line
        availability: "{{ has_value('weather.home') }}"
        state: >-
          {% set cond = state_translated('weather.home') %}
          {% set temp = state_attr('weather.home', 'temperature') %}
          {% set unit = state_attr('weather.home', 'temperature_unit') or '°C' %}
          {% if is_number(temp) %}
            {{ cond }}, {{ temp | round(0) | int }} {{ unit }}
          {% else %}
            {{ cond }}
          {% endif %}

      - name: Living brightness
        unique_id: rooms_living_brightness
        unit_of_measurement: '%'
        availability: "{{ states('light.living') in ['on', 'off'] }}"
        state: >-
          {% if is_state('light.living', 'on') %}
            {{ [1, (((state_attr('light.living', 'brightness') | int(255)) * 100 / 255) | round(0) | int)] | max }}
          {% else %}
            0
          {% endif %}

      - name: Kitchen brightness
        unique_id: rooms_kitchen_brightness
        unit_of_measurement: '%'
        availability: "{{ states('light.kitchen') in ['on', 'off'] }}"
        state: >-
          {% if is_state('light.kitchen', 'on') %}
            {{ [1, (((state_attr('light.kitchen', 'brightness') | int(255)) * 100 / 255) | round(0) | int)] | max }}
          {% else %}
            0
          {% endif %}

      - name: Study brightness
        unique_id: rooms_study_brightness
        unit_of_measurement: '%'
        availability: "{{ states('light.study') in ['on', 'off'] }}"
        state: >-
          {% if is_state('light.study', 'on') %}
            {{ [1, (((state_attr('light.study', 'brightness') | int(255)) * 100 / 255) | round(0) | int)] | max }}
          {% else %}
            0
          {% endif %}

      - name: Bedroom brightness
        unique_id: rooms_bedroom_brightness
        unit_of_measurement: '%'
        availability: "{{ states('light.bedroom') in ['on', 'off'] }}"
        state: >-
          {% if is_state('light.bedroom', 'on') %}
            {{ [1, (((state_attr('light.bedroom', 'brightness') | int(255)) * 100 / 255) | round(0) | int)] | max }}
          {% else %}
            0
          {% endif %}
```

## Make it yours

Because `dashboard.yaml` includes three column layouts (`view_columns` 1, 2, and 3) across five views, the quickest way to customize it is find-and-replace on `dashboard.yaml` before pasting it into Home Assistant's Raw configuration editor:

1. **Replace the 28 entity IDs** (search and replace each one across `dashboard.yaml`):
   - **Overview:** `sensor.time`, `sensor.weather_line`, `binary_sensor.patio_door`, `sensor.home_power`
   - **Living room:** `light.living`, `sensor.living_temperature`, `sensor.living_brightness`, `climate.living`, `media_player.living`, `cover.living_blinds`
   - **Kitchen:** `light.kitchen`, `sensor.kitchen_temperature`, `sensor.kitchen_brightness`, `climate.kitchen`, `media_player.kitchen`, `fan.kitchen_extractor`
   - **Study:** `light.study`, `sensor.study_temperature`, `sensor.study_brightness`, `climate.study`, `media_player.study`, `cover.study_blinds`
   - **Bedroom:** `light.bedroom`, `sensor.bedroom_temperature`, `sensor.bedroom_brightness`, `climate.bedroom`, `media_player.bedroom`, `cover.bedroom_blinds`
2. **Room names and titles:** The visible room labels come from each light's `friendly_name`. Keep light names short (one or two short words such as *Living*, *Kitchen*, *Study*, *Bedroom*) so they stay clear of the chevron and neighboring column on narrow phones. If you rename a room, also update its view `title:`, `Open …` / `Toggle …` tap titles, and shift or remove its `mdi:chevron-right` icon element on the overview if the label is longer.
3. **Optional tiles (no blinds, fan, speaker, or thermostat):** If a room doesn't have one of those entities, delete that `type: tile` block in all three sections (`view_columns` 1, 2, and 3) of that room's view so Home Assistant doesn't show an entity-not-found card. On the overview, `sensor.home_power` only appears in the 2- and 3-column sections.
4. **On/off-only lights (no dimmer):** Rooms checks each light's `supported_color_modes` attribute automatically: when a light only supports `onoff`, the room page hides the `−` and `+` buttons and shows `On` / `Off` in the center instead of a percentage. If an unusual integration reports a different mode for a non-dimmable light, delete the two conditional blocks titled `Dim by 10%` and `Brighten by 10%` in all three sections of that room's view.

## How the pictures were made & good to know

- **Artwork:** The lamps, hairlines, open-door dots, and circular `−`/`+` buttons were drawn with code for this project (layered soft falloffs with ordered dithering, saved as WebP and PNG). Nothing in `www/rooms` comes from a photo, a stock library, or an image generator.
- **Brightness steps:** Each lamp shows three brightness steps — 1–35% (`brightness` 1–90), 36–70% (91–179), and 71–100% (180–255, or on/off lights) — plus off, driven by core `conditional` elements on the light's `brightness` attribute. When a light is unavailable, the dimmer and toggle tap areas hide and the room shows a quiet `Unavailable` label.
- **Screen readers:** Every interactive image element carries a descriptive `title` (`Patio door details`, `Open Living room`, `Dim by 10%`, and so on). Vitro announces those titles in Android TalkBack. Home Assistant's web `hui-image-element` places `title` on its inner `<hui-image>` rather than `aria-label` on the outer `<div role="button">`, so browser screen readers hear the entity ID (or an unnamed button on navigation and dimmer targets).
- **Screenshots:** The screenshots above show the dashboard in Vitro on an Android emulator with made-up data; every view was also checked against Home Assistant's own page.
