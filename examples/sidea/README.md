# Side A

A walnut turntable with brushed metal controls, a moving record label, a parked tonearm and two lamp rockers. The display switches between playing and paused states. The meter is an animated illustration of playback. It does not measure audio.

![Side A in Vitro](demo/playing-tablet.jpg)

## Entity notes

| Sample entity | Expected reading or action |
| --- | --- |
| `media_player.den` | The player reports `playing` when active, plus `media_title`, `media_artist` and `volume_level` from 0 to 1. |
| `light.wall`, `light.floor` | Each rocker toggles one light. Its orange indicator follows the light's state. |

The record and orange transport key both call `media_player.media_play_pause`. The outer keys skip tracks. Tap the left or right half of the dial to step the volume down or up. Choose a player that supports previous, next and volume steps. The pointer rounds to ten-percent increments. Long titles and artists are clipped to keep the meter visible. The example contains no media files.

## Try the dashboard

1. Use Home Assistant 2026.10 or newer for the section visibility conditions. Copy `www/sidea` into the `www` folder beside `configuration.yaml`. Keep the directory name and all its files. Some layouts share artwork. If this is your first `www` folder, restart Home Assistant once.
2. Copy [sidea-theme.yaml](sidea-theme.yaml) into your `themes` directory and reload themes. If you have never enabled themes, add `themes: !include_dir_merge_named themes` under the existing `frontend:` key in `configuration.yaml`, then restart. The view selects the Side A theme and follows the profile's light or dark mode.
3. Replace the sample IDs in **all four layouts** in [dashboard.yaml](dashboard.yaml) or [dashboard-still.yaml](dashboard-still.yaml). Review the actions before you connect real devices. The [initial states](demo/states.json) and [scene presets](demo/scenes.json) show fictional values and attributes for testing.
4. Create a new empty dashboard in **Settings → Dashboards**. Open its raw configuration editor, paste the edited YAML, save and exit edit mode. Hold a control for the device's details.

To remove the example, delete the new dashboard. Remove the theme and artwork only if other dashboards do not use them.


[Phone](demo/playing-phone.jpg) · [Night on a phone](demo/night-phone.jpg) · [Night on a tablet](demo/night-tablet.jpg)

## Motion and testing

The dashboard uses Home Assistant’s built-in cards. The animations need Android 9 or later and a Vitro build with animated WebP support. Use [the still version](dashboard-still.yaml) to keep the same controls with static pictures.

The [demo](demo) is a fictional home. Track names, artists and levels are fictional. The preview plays no audio. Each preset in [scenes.json](demo/scenes.json) selects a view, chooses light or dark mode and updates the [initial states](demo/states.json). Only the website simulates these devices. When you install the dashboard in Home Assistant, its actions use your entities.

The screenshots come from [Vitro 0.0.1 (experimental)](https://github.com/GlassworksHQ/glassworks/tree/4289d5501ece47bae24f102ef3cb7c3dd438a323/engines/engine-vitro) in host tests with Robolectric’s Android 14 graphics. The phone captures are 1080 × 2340. The 1280 × 800 tablet produces a 1280 × 809 full-page capture including the bottom margin. A short panel may scroll vertically. The native tests also covered a portrait tablet and a compact landscape panel. Actions were tested on Home Assistant frontend build `20261028.5` using a local simulator. Physical panels are untested.

The YAML and artwork are covered by the [Glassworks MIT license](../../LICENSE).
