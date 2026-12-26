# Lake house

A dashboard drawn as a house by a lake. Tap a room to switch its light: the windows light up and reflect in the water. The chimney smokes while the stove heats, and the study's blind closes with the real one.

![Dusk, with every light on](dusk.jpg)

![Bedtime, with only the bedroom lamp on](sleep.jpg)

It's laid out for a tablet or panel in landscape, about 3:2. It isn't made for phones.

## What it needs

From HACS: [button-card](https://github.com/custom-cards/button-card), [mini-graph-card](https://github.com/kalkih/mini-graph-card), [mini-media-player](https://github.com/kalkih/mini-media-player) and [layout-card](https://github.com/thomasloven/lovelace-layout-card). There's no card-mod and no JavaScript template in it.

## Steps

1. Copy the folder `www/lakehouse` to `www/lakehouse` next to your `configuration.yaml`. If you didn't have a `www` folder before, restart Home Assistant.
2. Copy `lake-house-theme.yaml` into your `themes` folder and run **Reload themes**. Only this dashboard uses it.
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
| `sensor.date_line`, `sensor.house_line` | Template sensors with any short text, such as "Saturday, September 19" and "Everyone's home." |

## How the pictures were made

The house, the lake and each room's light were drawn with code for this project (shapes in SVG, with a little added grain) and saved as pictures. Nothing in them comes from a photo, a stock library or an image generator. The two screenshots show the dashboard in Vitro on an Android emulator, with made-up data.
