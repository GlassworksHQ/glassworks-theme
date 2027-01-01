# Glassworks Uplight

A quiet theme for Home Assistant wall panels: a near-black page, thin outlines, and sky to violet light for what's on. In light mode, the same lines on crisp paper. It's the look of [Glassworks](https://glassworks.dev), the app that turns Android tablets and wall panels into Home Assistant panels. You don't need Glassworks to use it.

![A dashboard in dark mode](images/dark.jpg)

![The same dashboard in light mode](images/light.jpg)

## What you get

- **One theme with a dark and a light mode.** Home Assistant switches between them for you, or you pick one.
- **Colors that mean something.** Lights are sky blue, heating is orange, a leak or an alarm is red. Not everything has one accent color.
- **Made to be read from across a room.** On the page, cards and dialogs, all text has a contrast of at least 4.5 to 1, and state icons at least 3 to 1. That's calculated from the colors.
- **Light on slow panels.** Only theme variables: no blur, no shadows on cards, no card-mod, no JavaScript.
- **Bubble Card and Mushroom** get matching colors if you use them.

## Install

### With HACS

1. In HACS, open the menu at the top right and choose **Custom repositories**.
2. Add `https://github.com/GlassworksHQ/glassworks-theme` with the type **Theme**.
3. Find **Glassworks Uplight** in HACS and download it.
4. Make sure Home Assistant loads your themes. `configuration.yaml` needs these lines:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

   If you just added them, restart Home Assistant. If they were there already, run the action **Reload themes** (`frontend.reload_themes`).
5. Open your profile (your name in the sidebar) and pick **Glassworks Uplight** as the theme.

### By hand

Copy [`themes/glassworks-uplight.yaml`](themes/glassworks-uplight.yaml) into the `themes` folder next to your `configuration.yaml`. Then go on from step 4 above.

## Good to know

- **Tested with** Home Assistant 2026.12, on dashboards, the sidebar and header, dialogs, History and the energy cards. It was drawn in Home Assistant's own page and in Vitro, the native renderer in Glassworks. Older versions ignore variables they don't know, but nobody has checked them.
- **Font:** it asks for Inter. Without Inter on your device, you see Roboto or the system's font. Glassworks has Inter built in.
- **In light mode, the button in a pop-up message** ("Undo", for example) is a bit dark, at 3.3 to 1. Home Assistant always draws those messages on a dark box, and a theme can't color that button on its own.
- **Bubble Card** draws the second line on its buttons (such as "On") see-through, so on colored buttons it's fainter than the rest.
- **Energy graphs** keep Home Assistant's own colors.
- **In Glassworks 1.2,** the alarm panel's badge text and code field, and Mushroom's climate icon, keep their standard colors. The next version follows the theme.

## Examples

Dashboards to copy from. They're optional, and the theme doesn't need them.

| | |
|---|---|
| [**Loft**](examples/loft) · Adapted from [Rudy Mens’s Home Assistant Dashboard](https://github.com/ruudmens/home-assistant-dashboard) | ![Loft](examples/loft/demo/christmas-tablet.jpg) |
| [**Side A**](examples/sidea) · A turntable, volume dial and two lamp switches | ![Side A](examples/sidea/demo/playing-tablet.jpg) |
| [**Opal**](examples/opal) · A glass thermostat and living room controls | ![Opal](examples/opal/demo/morning-tablet.jpg) |
| [**Rooms**](examples/rooms) | ![Rooms](examples/rooms/s1-home-dark.jpg) |
| [**Lake house**](examples/lake-house) | ![Lake house](examples/lake-house/dusk.jpg) |
| [**Dollhouse**](examples/dollhouse) · Inspired by [u/spsneo’s wall panel](https://www.reddit.com/r/homeassistant/comments/1yy52vm/dashboard_on_my_wall_panel_made_in_collaboration/) | ![Dollhouse](examples/dollhouse/demo/morning-tablet.jpg) |
| [**Postmark**](examples/postmark) · [Pop](examples/postmark-pop) · [Linen](examples/postmark-linen) · [Estate](examples/postmark-estate) · Inspired by [u/rubenhak’s carousel](https://www.reddit.com/r/homeassistant/comments/1ypqe6w/idiots_dream_came_true/) | ![Postmark](examples/postmark/demo/afternoon-tablet.jpg) |
| [**Harbor**](examples/harbor) · Inspired by [u/rodyon009’s dashboard](https://www.reddit.com/r/homeassistant/comments/1yq7o31/i_finally_got_my_home_assistant_dashboard_the_way/) and [Origami by hazymorning](https://github.com/hazymorning/origami) | ![Harbor](examples/harbor/demo/afternoon-tablet.jpg) |
| [**Forma**](examples/forma) · Inspired by [u/Anxious-Inevitable97’s cards](https://www.reddit.com/r/homeassistant/comments/1yvyh4i/my_attempt_at_building_my_own_set_of_cards_and/) and [Glass Cards by Martin Argalaš](https://github.com/martinargalas/glass-cards) | ![Forma](examples/forma/demo/studio-tablet.jpg) |
| [**Night Shift**](examples/nightshift) · Original pixel art | ![Night Shift](examples/nightshift/demo/night-tablet.jpg) |

## License

[MIT](LICENSE), the pictures and example dashboards included. Loft also carries [Rudy Mens’s MIT notice](examples/loft/www/loft/LICENSE.txt).
