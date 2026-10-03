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
| **Show chart calendar** | Makes the card's date picker the initial More Info picker mode. The initial range is the rolling last 24 hours. |
| **Open Show more in Advanced History** | Opens the More Info History chart as a new Advanced History panel. Enabled by default. |
| **Graph card module URL** | Optional explicit resource URL when automatic card detection fails. |
| **Numeric chart options** | YAML defaults used only by numeric graphs inside entity dialogs. |
| **State chart options** | YAML defaults used only by state-timeline graphs inside entity dialogs. |

Select **Open visual editor** below either YAML field to edit those More Info defaults using Statistics Graph Chart Card's editor. Saving the visual editor updates that YAML field for review; submit the config flow to keep the changes or cancel it to discard them.

## Default behavior

- Numeric entities use a timeline graph.
- Climate entities graph available current and target temperature attributes together, use Home Assistant's native attribute colours, and shade recorded active HVAC actions behind the lines.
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

The saved configuration is stored by Home Assistant and follows the entity across browsers and devices. It is merged on top of the applicable numeric or state **More Info** chart options, so settings not customised for the entity continue to inherit the current defaults.

When a supported climate, humidifier or water-heater entity has multiple automatic attributes, each attribute appears as a separate entity row in the editor. Rows can be removed to select fewer attributes, and styling can be customised independently for each retained attribute. Saving preserves both the selected attributes and their per-attribute options for that entity.

The cog is shown only to Home Assistant administrators. The backend also requires administrator permission when settings are saved or reset.

### Reset an entity

Open the entity editor and select **Reset** to remove that entity's saved graph settings. Confirm the warning dialog to restore the applicable numeric or state **More Info** chart options for the entity.

Resetting an entity does not change the global More Info defaults or settings saved for other entities.

## Native-style defaults

The replacement uses Home Assistant theme variables so light, dark and custom themes continue controlling its appearance. When an entity template does not define its own `color`, Advanced History supplies Home Assistant's native first graph colour for numeric histories.

For state timelines, Advanced History supplies native state mappings for common Home Assistant domains, including binary sensors, calendars, climate entities, covers, locks, media players, switches, timers and water heaters. Explicit `state_map` entries are merged over the native mapping, so customised labels and colours take precedence. The legend uses the mapped active-state colour.

Numeric and state-timeline defaults are stored in separate YAML fields. Shared presentation options can be configured in both fields, while mode-specific options remain with the applicable graph type. For example, the numeric defaults include:

```yaml
auto_scale_points: true
card_background_color: transparent
card_border: false
card_border_radius: 0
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
interval_picker_position: right
show_date_picker: true
show_legend: false
show_now_line: false
show_tooltip: true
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

The state defaults contain the same applicable theme, axis, grid and entity presentation options, plus state-timeline settings such as:

```yaml
state_timeline_corner_radius: 0
state_timeline_label_font_size: 14
entities:
  line_width: 1.5
  show_extrema: never
  show_fill: true
  show_points: false
  show_state: false
  smooth: true
```

Advanced History enforces raw grouping, disables numeric point scaling and calculates the minimum required height for state timelines. Those managed values do not need to be added to the state defaults.

These listed options are visible configuration defaults, not hidden overrides. Explicit values saved in either More Info field are preserved. When an Advanced History update introduces a new default key, it is added automatically without replacing existing values.

Graph fill and tooltips are intentionally enabled by default even though they add detail beyond Home Assistant's native graph.

## Date and interval picker modes

Enable **Show chart calendar** to make the card's built-in date picker the initial More Info mode. New More-Info services open on the rolling **Last 24 hours** range and display **D**, **W**, **M**, **Y** and **24H** shortcuts.

The button beside the graph settings cog switches between the date picker and the interval picker. The two picker modes are mutually exclusive: date mode uses `show_date_picker: true` and `show_interval_picker: false`, while interval mode reverses those values. The interval controls appear on the right by default.

When an administrator switches mode, Advanced History updates the More Info service's global numeric and state chart options, so the new mode becomes the default for every user. When a non-administrator switches mode, Advanced History stores a preference only for that Home Assistant user. That user can therefore choose a different mode without changing the administrator's global default.

Existing More-Info services preserve their customised values. Missing default keys introduced by an Advanced History update are merged automatically, so the service does not need to be removed and re-added.

The Activity section below the graph follows the range selected by either picker. A day, week, month, year, rolling 24-hour, custom calendar or interval selection therefore updates both the History graph and Home Assistant's Activity entries.

![A More Info week range with the matching Activity entries](images/more-info-activity.png)

The More Info date and interval pickers are independent from the shared floating period selector in the Advanced History sidebar panel.

## Show more

Replacing the graph does not change the separate **Open Show more in Advanced History** setting. This setting is enabled by default.

When it is enabled, selecting **Show more** opens the dialog's current History chart as a new active Advanced History panel named after the entity. Existing panel tabs are preserved. The handoff includes the graph's entity rows and applicable settings rather than replacing the chart in the panel you were already using.

If the maximum number of panels is already open, Advanced History asks you to close a panel first. Older Statistics Graph Chart Card versions without multiple-panel support fall back to the current panel. See [[Configuration Reference]].

## Restoring the native graph

1. Open **Settings → Devices & services → Advanced History**.
2. Select the cog beside **More-Info**.
3. Disable **Use Statistics Graph in More Info**.
4. Submit the form.

The integration reloads the frontend configuration and subsequent More Info dialogs use Home Assistant's native graph.
