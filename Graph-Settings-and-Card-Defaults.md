# Graph Settings and Card Defaults

Advanced History uses the visual editor supplied by Statistics Graph Chart Card. Numeric and state-timeline options are stored separately at each applicable scope: the current chart, panel defaults and More Info defaults.

## Edit the current chart

Select the cog in the upper-right corner of the graph you want to edit. Numeric and state graphs each expose their own settings when both are displayed. No graph-settings cog is shown when the panel is empty; integration-wide defaults remain available from the integration configuration page.

Every Home Assistant user can edit a chart they created or one of their own loaded bookmarks. A shared bookmark owned by another user is a read-only live alias, so its settings cog is hidden. Save it as a bookmark in **My bookmarks** if you need an independently editable copy.

- The editor contains the entities currently resolved by the page.
- A selected entity state or attribute appears as its own entity row. Multiple rows for the same entity can therefore be styled independently.
- Select **Show code editor** in the editor footer to edit the complete current-chart configuration as YAML. Select **Show visual editor** to switch back without losing valid draft changes.
- Invalid YAML, or YAML whose root is not a mapping, cannot be saved.
- Saving stores the result only in the current chart.
- Changes are included in Undo/Redo, Bookmarks, and chart History.
- Current-chart changes do not alter integration-wide defaults.
- Comparison presentation settings edited on an entity, such as opacity, fill, line style and visibility, are retained. Differently styled comparison rows remain independent.

If a current-chart option is removed, Advanced History falls back to the corresponding Card Default. If no integration default exists, Statistics Graph Chart Card uses its built-in default.

The editor header also provides **Diagnostics**. This opens a privacy-safe JSON preview for reporting problems with the current chart. See [[Troubleshooting#privacy-safe-diagnostics]].

## Edit Card Defaults

1. Open **Settings → Devices & services**.
2. Select **Advanced History**.
3. Select **Configure**.
4. Find **Numeric chart options** or **State chart options**.

Each set of defaults can be edited directly as YAML or through **Open visual editor**. Numeric-only controls are kept out of the state editor, and state-timeline-only controls are kept out of the numeric editor. Saving the visual editor updates its YAML field immediately for review. Submit the config flow to keep the changes; canceling the config flow discards the draft.

The visual editor preserves supported values including explicit `false` options and numeric values such as `x_axis_font_size`. The code editor remains available for any option supported by Statistics Graph Chart Card.

Explicitly configured values are preserved across updates. New default keys introduced by Advanced History are merged automatically into the applicable chart options without replacing those values. Older combined Card Defaults are migrated into separate numeric and state configurations, retaining the settings supported by each chart type.

## Edit More Info Card Defaults

1. Open **Settings → Devices & services → Advanced History**.
2. Select the cog beside **More-Info**.
3. Find **Numeric chart options** or **State chart options**.

These settings apply only inside entity More Info dialogs. They do not change the sidebar panel defaults or the current chart. See [[More Info Graphs]].

As with the panel defaults, the two chart types are configured independently. Explicitly configured values are preserved and newly introduced default keys are added automatically.

## Responsive graph height

State-timeline charts always collapse to the minimum height required for their rendered rows, comparison rows, wrapped labels and x-axis. Their height is managed automatically and is not exposed as a state-chart override.

Numeric panel charts default to `height: auto`, allowing them to use the available panel space while retaining enough room for the plot, header, controls and a wrapping legend. Numeric height remains editable in both **Numeric chart options** and the current numeric chart editor; set a pixel value when a fixed height is preferred.

Existing installations retain an explicitly stored numeric `height` from earlier releases. To opt into responsive sizing, set `height: auto` or remove the explicit `height` entry so the current default is inherited.

## State timeline label size

Both the panel and More Info defaults set `state_timeline_label_font_size: 14`. With Statistics Graph Chart Card v3.32 or newer, this controls both the state text drawn inside coloured State Timeline segments and the entity or attribute names shown beside the timeline rows.

Both defaults also set `include_attribute_name: true`. Attribute series therefore include their attribute display name automatically, while graphs of entity states are unchanged. Set it to `false` in **State chart options** if you prefer the card's original entity-only labels.

## Edit an individual More Info graph

Home Assistant administrators can select the cog beside **Show more** in an entity's More Info dialog to open the same visual/YAML editor for that entity alone.

- Saving creates an entity-specific override on top of the applicable numeric or state **More Info** chart options.
- The override is stored in Home Assistant and is available across devices.
- Selecting **Reset** removes the entity override after confirmation and returns the graph to the global More Info defaults.
- Other entities and the Advanced History panel are unaffected.

See [[More Info Graphs#per-entity-graph-settings]] for the complete workflow.

## Anonymous entity defaults

Entries under `entities` without an entity ID apply to every dynamically selected entity:

```yaml
entities:
  show_in_legend: true
  legend_stats:
    - min
    - avg
    - max
  show_state: false
  compare:
    hide_on_load: true
```

An anonymous list is also accepted and merged in order. Settings explicitly saved for a particular entity take precedence.

For an entity with several selected attributes, Advanced History stores explicit row settings against the entity-and-attribute combination. Changing one attribute's colour, name or other supported option does not change the other rows from that entity.

## Automatic entity defaults

When no explicit aggregation has been configured, Advanced History uses Home Assistant entity metadata to choose a suitable fallback:

- Numeric entities with `state_class: total` or `state_class: total_increasing` use `aggregate_func: last`.
- Battery entities use `aggregate_func: last` and default to an upper bound of 100. When every series on an axis is a battery entity with that automatic bound, the bound is promoted to the axis so the scale ends at 100 without forcing a zero baseline.
- Other numeric entities continue to use Statistics Graph Chart Card's normal aggregation default.
- State-timeline entities are not given a numeric aggregation.

The automatic option is visible in the current chart's visual and code editors. An entity-specific setting or an anonymous `entities` default takes precedence, so choosing another aggregation such as `avg` remains an explicit override.

## Options managed by the integration

- `hours_to_show` follows the active date and time selection.
- Numeric and state graphs receive the shared Advanced History period directly; legacy `energy_date_sync` and `energy_collection_key` values are not used by the panel.
- State-timeline `height`, `chart_mode`, raw grouping and point scaling are managed automatically to preserve every state transition.
- Numeric `auto_scale_points` inherits its default from the panel-wide **Automatic detail** setting. An explicit numeric default or current-chart option takes precedence.
- Saving `auto_scale_points`, `points_per_hour` or `group_by`, or enabling a PPH/Group By picker, opts that numeric chart out of Automatic/Fine detail and hides its detail banner. Select **Reset** in the chart editor to remove current-chart overrides and restore automatic control; manual Numeric chart options still take precedence.
- Numeric `height` and `chart_mode` remain editable; numeric height defaults to `auto`.
- Comparison `period` and `periods_back` values follow the comparison banner. Sequential layout for a day time-range comparison is also managed automatically. Other comparison styling remains editable in the graph editor.

Other options are passed through without being silently forced. Boolean options can be set to `false` explicitly.
