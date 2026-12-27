# Rooms

An Uplight dashboard built with core Home Assistant cards only. Every room is a lamp along a single hairline: tap a room to open its brightness and controls, or tap the bulb under the line to switch its light in place.

It adapts automatically to 2:1 wall panels (Aqara S1 Plus), 16:10 displays (Shelly Wall Display XL), tablets, and portrait phones, in both dark and light mode.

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

## What it needs

- **No HACS cards**, no card-mod, and no JavaScript. Every view uses only core Home Assistant cards (`sections`, `picture-elements`, and `tile`).
- The **Glassworks Uplight** theme selected in your user profile, plus `rooms-canvas-theme.yaml` from this folder so the lamp area has no card border or fill.
- Home Assistant's built-in **Time & Date** integration (`sensor.time`) and a few template sensors for the weather summary and each room's brightness percentage.

## Steps

1. Install **Glassworks Uplight** (see the [main README](../../README.md)) and select it in your Home Assistant profile.
2. Copy the folder `www/rooms` to `www/rooms` next to your `configuration.yaml`. If you didn't have a `www` folder before, restart Home Assistant.
3. Copy `rooms-canvas-theme.yaml` into your `themes` folder and run **Reload themes** (`frontend.reload_themes`). Only the lamp cards in this dashboard use it.
4. Add the sensors in [Helpers](#helpers) below (or swap in your own) and reload template entities.
5. Create a new dashboard, open its **Raw configuration editor**, and paste `dashboard.yaml`.
6. Replace the made-up entities below with your own. Room navigation uses relative paths (`living`, `kitchen`, `study`, `bedroom`, `home`), so the dashboard works under any URL slug.

## Entities

| Entity | What it is |
|---|---|
| `light.living`, `light.kitchen`, `light.study`, `light.bedroom` | The four room lights (dimmable or on/off; names come from each light's `friendly_name`) |
| `sensor.living_temperature`, `sensor.kitchen_temperature`, `sensor.study_temperature`, `sensor.bedroom_temperature` | Room temperature sensors |
| `sensor.living_brightness`, `sensor.kitchen_brightness`, `sensor.study_brightness`, `sensor.bedroom_brightness` | Template sensors showing each room's light brightness as `0`–`100` `%` (see [Helpers](#helpers)) |
| `sensor.time` | Current time from the Time & Date integration |
| `sensor.weather_line` | Short weather summary, such as `"Clear, 14 °C outside"` (see [Helpers](#helpers)) |
| `binary_sensor.patio_door` | Door sensor (`device_class: door`); shows an amber dot while open and opens history on tap |
| `sensor.home_power` | Whole-home power sensor in watts for the 24-hour trend graph on landscape screens |
| `climate.living`, `climate.kitchen`, `climate.study`, `climate.bedroom` | Room heating thermostats |
| `media_player.living`, `media_player.kitchen`, `media_player.study`, `media_player.bedroom` | Room speakers |
| `cover.living_blinds`, `cover.study_blinds`, `cover.bedroom_blinds` | Room blinds |
| `fan.kitchen_extractor` | Kitchen extractor fan |

## Helpers

Add a `sensor.time` helper via **Settings → Devices & services → Add integration → Time & Date** (Time), then add these template sensors in `configuration.yaml` (replace `weather.home` and the room lights with your own):

```yaml
template:
  - sensor:
      - name: Weather line
        unique_id: rooms_weather_line
        state: >-
          {{ states('weather.home') | replace('-', ' ') | title }},
          {{ state_attr('weather.home', 'temperature') | round(0) }} °C outside

      - name: Living brightness
        unique_id: rooms_living_brightness
        unit_of_measurement: '%'
        availability: "{{ states('light.living') in ['on', 'off'] }}"
        state: >-
          {% if is_state('light.living', 'on') %}
            {{ ((state_attr('light.living', 'brightness') | int(255)) * 100 / 255) | round(0) }}
          {% else %}
            0
          {% endif %}

      - name: Kitchen brightness
        unique_id: rooms_kitchen_brightness
        unit_of_measurement: '%'
        availability: "{{ states('light.kitchen') in ['on', 'off'] }}"
        state: >-
          {% if is_state('light.kitchen', 'on') %}
            {{ ((state_attr('light.kitchen', 'brightness') | int(255)) * 100 / 255) | round(0) }}
          {% else %}
            0
          {% endif %}

      - name: Study brightness
        unique_id: rooms_study_brightness
        unit_of_measurement: '%'
        availability: "{{ states('light.study') in ['on', 'off'] }}"
        state: >-
          {% if is_state('light.study', 'on') %}
            {{ ((state_attr('light.study', 'brightness') | int(255)) * 100 / 255) | round(0) }}
          {% else %}
            0
          {% endif %}

      - name: Bedroom brightness
        unique_id: rooms_bedroom_brightness
        unit_of_measurement: '%'
        availability: "{{ states('light.bedroom') in ['on', 'off'] }}"
        state: >-
          {% if is_state('light.bedroom', 'on') %}
            {{ ((state_attr('light.bedroom', 'brightness') | int(255)) * 100 / 255) | round(0) }}
          {% else %}
            0
          {% endif %}
```

## How the pictures were made

The lamps, hairlines, open-door dot, and circular `−`/`+` buttons were drawn with code for this project (layered soft falloffs with ordered dithering, saved as WebP and PNG). Nothing in `www/rooms` comes from a photo, a stock library, or an image generator.

Each lamp shows three brightness steps (1–35%, 36–70%, and 71–100%, plus off) driven by core `conditional` elements on the light's `brightness` attribute, while the large center number shows the exact percentage. On/off-only lights without a `brightness` attribute fall back to the full lit glow. When a light is unavailable, the dimmer buttons hide and the room shows a quiet `Unavailable` label instead.

The screenshots above show the dashboard in Vitro on an Android emulator with made-up data; every view was also checked against Home Assistant's own page.
