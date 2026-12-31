# Lake house

A dashboard drawn as a house by a lake. Tap a room to light its windows and their reflections. The chimney smokes when the stove is set to heat, and the study's blind closes with the real one. Light mode shows the sunset. Dark mode brings out the moon and stars.

![Sunset with every light on](demo/dusk-tablet.jpg)

![Bedtime, with only the bedroom lamp on](sleep.jpg)

On a phone, tap a window or its labeled button below the lake. Hold a light for details. The stove and front door open their controls. The music player and temperature graph stack below the moods on narrow screens.

| Dinner on a phone | Film on a phone |
|---|---|
| ![The kitchen and living room lit at dinner](demo/dinner-phone.jpg) | ![The study blind closed for a film](demo/film-phone.jpg) |

Below 720 px the controls stack. From 720 to 1159 px the graph and player sit side by side. At 1160 px and up, the readings move into the scene and the lower controls fit in a single row.

## What it needs

From HACS: [button-card](https://github.com/custom-cards/button-card), [mini-graph-card](https://github.com/kalkih/mini-graph-card), [mini-media-player](https://github.com/kalkih/mini-media-player) and [layout-card](https://github.com/thomasloven/lovelace-layout-card). There's no card-mod and no JavaScript template in it.

## Steps

1. Copy the folder `www/lakehouse` to `www/lakehouse` next to your `configuration.yaml`. If you didn't have a `www` folder before, restart Home Assistant.
2. Copy `lake-house-theme.yaml` into your `themes` folder and run **Reload themes**. If you need to add `themes: !include_dir_merge_named themes` under `frontend:` in `configuration.yaml`, restart Home Assistant instead. Only this dashboard uses it.
3. Make a new dashboard, open its **Raw configuration editor**, and paste `dashboard.yaml`.
4. Put in your own entities. These are the ones it uses:

| Entity | What it is |
|---|---|
| `light.kitchen`, `light.living`, `light.studio`, `light.bedroom`, `light.study` | The rooms |
| `sensor.living_temperature`, `sensor.kitchen_temperature`, `sensor.bedroom_temperature`, `sensor.studio_temperature`, `sensor.lake_temperature` | Temperatures |
| `climate.stove`, `cover.study_blind` | The smoke and the blind |
| `media_player.den`, `lock.front_door` | Music and the front door |
| `input_select.mood` | A dropdown helper with the options Dusk, Dinner, Film and Sleep. The buttons only set it: use an automation to switch your lights |
| `sensor.time` | The time, from the Time & Date integration |
| `sensor.date_line`, `sensor.house_line` | Template sensors with short text such as “Sat, Sep 19” and “Everyone’s home.” |

Replace each light everywhere, including the window overlay, transparent target and compact button. Remove all three together for a room you don’t use. You can also remove the stove button and smoke group, the blind group, or both sets of date and house labels. Leave the room readings in sync with the compact glance card.

Keep the transparent `stage.png` and both backgrounds together. The smoke uses animated WebP in Home Assistant and in Vitro builds with animation support on Android 9 or later. For a still scene, replace `smoke-sunset.webp` with `smoke-sunset-still.webp` and `smoke.webp` with `smoke.png` in the dashboard.

The [demo](demo) shows sample lighting for each mood. The dashboard itself only sets the dropdown. To undo the installation, delete the dashboard and keep any files, helpers and HACS cards used elsewhere.

## How the pictures were made

The house, the lake and each room's light were drawn with code for this project (shapes in SVG, with a little added grain) and saved as pictures. Nothing in them comes from a photo, a stock library or an image generator. The screenshots use fictional data. The new phone and tablet captures were recorded in the Vitro test app (engine 0.0.1, experimental) on Android 10 emulators at 1080 × 2340 and 1280 × 800. The responsive layouts were also checked in Home Assistant’s browser frontend. Physical panels haven’t been tested.
