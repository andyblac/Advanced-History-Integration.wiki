# More Info Graphs

Advanced History can replace Home Assistant's native History graph inside entity **More Info** dialogs with Statistics Graph Chart Card.

The replacement is managed by a separate **More-Info** service. Its enable switch, calendar and card defaults are independent from the Advanced History sidebar panel.

## Add the More-Info service

New installations create both the **Advanced History** panel service and the **More-Info** service automatically.

For an installation created before version 0.6.0:

1. Open **Settings → Devices & services**.
2. Open **Advanced History**.
3. Select **Add service**.
4. Complete the **Set up More-Info** form.

The integration page will then show separate **Advanced History** and **More-Info** entries, each with its own configuration cog.

## Settings

Open the cog beside **More-Info** to change these settings:

| Setting | Description |
| --- | --- |
| **Use Statistics Graph in More Info** | Replaces the native History graph. Disable it to restore Home Assistant's graph. |
| **Show chart calendar** | Displays Statistics Graph Chart Card's date controls. The initial range is the rolling last 24 hours. |
| **Graph card module URL** | Optional explicit resource URL when automatic card detection fails. |
| **More Info Card Defaults** | YAML defaults used only by graphs inside entity dialogs. |

Select **Open visual editor** below the YAML field to edit the More Info defaults using Statistics Graph Chart Card's editor. Saving the visual editor updates the YAML field for review; submit the config flow to keep the changes or cancel it to discard them.

## Default behavior

- Numeric entities use a timeline graph.
- Climate entities graph available current and target temperature attributes together, matching Home Assistant's native History treatment.
- Humidifier entities graph available current and target humidity attributes together.
- Water-heater entities graph available current and target temperature attributes together.
- Numeric values use the entity's configured Home Assistant display precision unless the entity or card YAML explicitly sets `decimals`.
- Categorical entities use a state timeline with raw state changes.
- State timelines use Home Assistant's native domain- and device-class-specific state colours where those mappings are available.
- Numeric detection also uses Home Assistant's native chart and entity metadata, so a numeric entity remains numeric while its current state is `unknown` or `unavailable`.
- Binary states use localized names such as **Open** and **Closed**.
- The entity's name is omitted beside a single state timeline, matching Home Assistant's More Info layout.
- Disabling the replacement leaves the native chart untouched.

The replacement follows the Home Assistant user's or server's selected timezone.

![A climate More Info dialog showing current and target temperatures](images/climate-more-info.png)

## Per-entity graph settings

Administrators can customise the More Info graph for an individual entity without changing the defaults used by every other entity.

1. Open the entity's **More Info** dialog.
2. Select the cog beside **Show more**.
3. Adjust the graph using the visual editor, or select **Show code editor** to edit its YAML.
4. Select **Save**.

![The per-entity More Info graph editor](images/more-info-entity-editor.png)

The saved configuration is stored by Home Assistant and follows the entity across browsers and devices. It is merged on top of **More Info Card Defaults**, so options not customised for the entity continue to inherit the current defaults.

When a supported climate, humidifier or water-heater entity has multiple automatic attributes, each attribute appears as a separate entity row in the editor. Rows can be removed to select fewer attributes, and styling can be customised independently for each retained attribute. Saving preserves both the selected attributes and their per-attribute options for that entity.

The cog is shown only to Home Assistant administrators. The backend also requires administrator permission when settings are saved or reset.

### Reset an entity

Open the entity editor and select **Reset** to remove that entity's saved graph settings. Confirm the warning dialog to restore **More Info Card Defaults** for the entity.

Resetting an entity does not change the global More Info defaults or settings saved for other entities.

## Native-style defaults

The replacement uses Home Assistant theme variables so light, dark and custom themes continue controlling its appearance. When an entity template does not define its own `color`, Advanced History supplies Home Assistant's native first graph colour for numeric histories.

For state timelines, Advanced History supplies native state mappings for common Home Assistant domains, including binary sensors, calendars, climate entities, covers, locks, media players, switches, timers and water heaters. Explicit `state_map` entries are merged over the native mapping, so customised labels and colours take precedence. The legend uses the mapped active-state colour.

The card-level axis and grid settings remain visible in the YAML defaults:

```yaml
auto_scale_points: true
card_background_color: transparent
card_border: false
card_padding: 0
card_shadow: false
date_picker_default_mode: last_24h
date_picker_modes:
  - day
  - week
  - month
  - year
  - last_24h
height: 240
show_legend: false
show_now_line: false
show_tooltip: true
state_timeline_corner_radius: 0
state_timeline_label_font_size: 14
x_axis_color: var(--primary-text-color)
x_axis_date_color: var(--primary-text-color)
x_axis_font_size: 12
x_grid_color: var(--divider-color)
x_grid_opacity: 1
x_grid_style: solid
y_axis_color: var(--primary-text-color)
y_axis_font_size: 12
y_grid_color: var(--divider-color)
y_grid_opacity: 1
y_grid_style: solid
entities:
  line_width: 1.5
  show_extrema: never
  show_fill: true
  show_points: false
  show_state: false
  smooth: true
```

These listed options are visible configuration defaults, not hidden overrides. Explicit values saved in the More Info config flow are preserved. When an Advanced History update introduces a new default key, it is added automatically without replacing existing values.

Graph fill and tooltips are intentionally enabled by default even though they add detail beyond Home Assistant's native graph.

## Calendar

Enable **Show chart calendar** to add the card's built-in date picker to the More Info graph. New More-Info services open on the rolling **Last 24 hours** range and display **D**, **W**, **M**, **Y** and **24H** shortcuts.

Existing More-Info services preserve their customised values. Missing default keys introduced by an Advanced History update are merged automatically, so the service does not need to be removed and re-added.

The Activity section below the graph follows the same selected date range. A day, week, month, year, rolling 24-hour or custom calendar selection therefore updates both the History graph and Home Assistant's Activity entries.

![A More Info week range with the matching Activity entries](images/more-info-activity.png)

The More Info calendar is independent from the floating Energy-style selector in the Advanced History sidebar panel.

## Show more

Replacing the graph does not change the separate **Open Show more in Advanced History** setting.

When that panel setting is enabled, selecting **Show more** still opens Advanced History with the dialog's entity as its only target. See [[Configuration Reference]].

## Restoring the native graph

1. Open **Settings → Devices & services → Advanced History**.
2. Select the cog beside **More-Info**.
3. Disable **Use Statistics Graph in More Info**.
4. Submit the form.

The integration reloads the frontend configuration and subsequent More Info dialogs use Home Assistant's native graph.
