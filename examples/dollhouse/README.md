# Dollhouse

Tap a room to turn on the light and see where its glow falls. Hold for brightness and other light controls. The two ceiling fans and the study blind have separate buttons. The front door, speaker and robot along the top open Home Assistant’s details.

![Dollhouse in the morning on a tablet](demo/morning-tablet.jpg)

**Design credit** goes to [u/spsneo’s wall panel on r/homeassistant](https://www.reddit.com/r/homeassistant/comments/1yy52vm/dashboard_on_my_wall_panel_made_in_collaboration/). The cutaway rooms, little appliance cues and skyline clock inspired this version. Glassworks drew the illustrations and animations from scratch and wrote the YAML. The [MIT license](../../LICENSE) covers the files here. The original post and its images belong to their creator.

| Morning | Evening | Bedtime |
|---|---|---|
| ![Phone with the vacuum cleaning and music playing](demo/morning-phone.jpg) | ![Phone with the porch and kitchen lit](demo/evening-phone.jpg) | ![Phone with the lights on in the bedrooms and bathroom](demo/bedtime-phone.jpg) |

## What it needs

- Home Assistant 2026.10 or later for the `view_columns` visibility conditions. The dashboard uses core `sections` and `picture-elements` cards. It needs no HACS cards, card-mod or JavaScript.
- The included `Dollhouse` theme and `www/dollhouse` artwork. The view follows your profile’s light or dark mode. It uses two rooms across on a phone, three rows on a portrait tablet and four rooms across on a landscape screen. The two landscape layouts fit small panels and wide displays.
- The Time & Date integration and two short template sensors. You can leave the date and weather out by deleting their label elements in each layout.

## Install

1. Copy the entire [www/dollhouse](www/dollhouse) directory into `www` beside `configuration.yaml`. Keep the subdirectories. Home Assistant serves the result at `/local/dollhouse/`. If you just created `www`, restart Home Assistant.
2. Copy [dollhouse-theme.yaml](dollhouse-theme.yaml) into `themes`. Check that `frontend:` in `configuration.yaml` includes `themes: !include_dir_merge_named themes`. If you add it, restart once. Otherwise run **Reload themes**. Only this view selects the theme.
3. Set up the [helpers](#helpers) and replace the example entity IDs in [dashboard.yaml](dashboard.yaml). A find and replace across the whole file keeps the four layouts in sync. Check the labels, conditions, images and tap targets.
4. In **Settings → Dashboards**, add a new dashboard from scratch. Open it, choose **Edit dashboard → ⋮ → Raw configuration editor**, paste the edited YAML and save. Leave the editor to see visibility rules take effect.
5. To undo, delete this dashboard. Keep any artwork, helpers or themes another dashboard uses.

## Entities

| Example IDs | How they work |
|---|---|
| `light.living`, `light.dining`, `light.kitchen`, `light.porch`, `light.kids`, `light.study`, `light.bedroom`, `light.bath` | Each light’s friendly name is the room label. Short names such as “Living” or “Study” fit best. An unavailable light shows a crossed-out cloud and has no toggle target. |
| `sensor.living_temperature`, `sensor.kitchen_temperature`, `sensor.study_temperature`, `sensor.bedroom_temperature` | Temperature in each sensor’s own unit. The number hides if the reading is unknown or unavailable. |
| `fan.living`, `fan.bedroom` | Tap the fan button to toggle it. The blades turn while the fan is on. |
| `cover.study_blind` | Tap the blind button to open or close it. The shade appears when it closes. |
| `media_player.living`, `vacuum.robot`, `lock.front_door` | The speaker shows notes while playing. The robot travels across the floor while cleaning and parks when docked. Tapping the door opens details and never unlocks it directly. |
| `sensor.time`, `sensor.date_line`, `sensor.weather_line` | Time, short date and weather in the sky above the house. |

To drop an optional device, remove its element and any conditional group that depends on it in each of the four sections. For a fan, remove both the blade image and the fan button. For the robot and speaker, remove the shortcut image, its status label and the matching living room decoration. The room illustrations are separate files, so you can leave a room as scenery by keeping its background image and removing its controls.

## Helpers

Enable **Time** in **Settings → Devices & services → Add integration → Time & Date**. Replace `weather.home` with your own weather entity below. If you already have `sensor.weather_line` from Rooms or a short `sensor.date_line` from Lake House, reuse it.

```yaml
template:
  - sensor:
      - name: Date line
        state: "{{ now().strftime('%a, %b %-d') }}"
      - name: Weather line
        availability: "{{ has_value('weather.home') }}"
        state: >-
          {% set temp = state_attr('weather.home', 'temperature') %}
          {% set unit = state_attr('weather.home', 'temperature_unit') %}
          {{ state_translated('weather.home') }}{% if temp is number %}, {{ temp | round }} {{ unit or '' }}{% endif %}
```

Add the block to `configuration.yaml` and restart Home Assistant if this is your first template. If you already have `template:`, append only the `- sensor:` list item and run **Reload template entities**. Verify the entity IDs in **Developer tools → States**. Keep both lines short, especially on a small phone.

## Motion and previews

The fan and vacuum use small animated WebPs. Home Assistant’s browser frontend plays them directly. Native playback needs a Vitro build with animated picture-element support on Android 9 or newer. Older builds can show the first frame. For a still dashboard, replace `fan.webp` and `cleaning.webp` in the YAML with `fan-still.webp` and `cleaning-still.webp`. The off and docked states keep their own illustrations.

The [demo](demo) uses fictional entities. It includes a starting `states.json`, scene changes and captures from Vitro’s Android test app (engine 0.0.1, experimental) on Android 10 emulators at 1080 × 2340 and 1280 × 800. The layouts were also checked against the Home Assistant 2026.11.0 frontend. Physical panels haven’t been tested.
