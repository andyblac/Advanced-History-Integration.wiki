# Targets and Charts

## Target types

Advanced History uses Home Assistant's native target picker and supports:

- **Areas** — all eligible entities assigned to an area.
- **Devices** — all eligible entities belonging to a device.
- **Entities** — individual Home Assistant entities.

You can combine target types and select more than one target at a time. Duplicate resolved entities are automatically removed.

## Primary and secondary axes

On wider desktop and tablet layouts, the target area is divided into **Y1 Primary axis** and **Y2 Secondary axis** pickers. Add targets on the left for the normal Y1 scale, or on the right for an independent Y2 scale. Y1 uses Home Assistant's native success colour and Y2 uses the active theme's primary colour, making the target chips and graph axes easy to distinguish. If only Y1 is in use, its target area expands across the available width.

Select the **Y1** or **Y2** badge to hide every currently visible series on that axis. Select the muted badge again to restore them. The badge reflects changes made through individual entity controls or the graph legend, so it also acts as a quick indication that the whole axis is hidden.

Y2 selection is available only at those wider screen widths. A bookmark containing Y2 targets can still be opened and viewed on mobile, but its secondary-axis targets cannot be edited there.

While comparison is enabled, the comparison button beside the Y2 heading controls whether secondary-axis targets also receive the selected comparison periods. Disable it to keep Y2 as current-period data while Y1 continues to show its comparisons. The choice is retained with the panel, bookmarks, chart History, Undo and Redo.

![A period comparison chart using independent Y1 and Y2 target axes](images/y1-y2-period-comparison.png)

## Selecting entity attributes

An explicitly selected entity chip has a tune button beside it when the entity offers more than one selectable value. Select this button to choose which values from that entity are graphed:

- **Entity state** graphs the entity's normal state.
- Numeric attributes are added as numeric-history lines.
- Categorical attributes are added as state-timeline rows.
- More than one value from the same entity can be selected at once.

At least one value must remain selected. For a categorical attribute, enter the possible recorded values as a comma-separated list. Advanced History uses that list to create the state map for the timeline; labels and colours can then be customised in Graph settings.

The tune button is shown for entities selected directly. Entities resolved from an area or device continue to use their normal state.

Climate, humidifier and water-heater entities automatically use Home Assistant-style current and target attributes when those attributes are available. Open the attribute selector to change which of them are displayed. Climate graphs use Home Assistant's native attribute colours and add translucent spans for recorded HVAC modes such as heating, cooling, automatic, dry and fan-only.

The attribute-selection dialog includes the entity's area name when available, making entities with similar friendly names easier to distinguish.

Attribute selections and categorical value maps are part of the current chart. They are retained by Undo/Redo, Bookmarks, chart History and shareable links.

![Selecting an entity's state and attributes](images/attribute-selector.jpeg)

## Temporarily hiding targets

The original Home Assistant target chips mirror the chart legend's show/hide behaviour without changing your selection:

- Select the entity or target icon at the start of a chip to hide its data from the chart.
- Select the icon on the muted chip again to show its data.
- Hiding an area or device hides all data contributed by that target.
- The chip's close icon still removes the target completely.

Visibility is saved with the current chart, bookmarks, chart History, Undo and Redo.

## Removing targets

- Select the close icon on a target chip to remove it.
- Open the target picker and deselect targets.
- Use **Remove all selections** in the header to clear everything.

Before a non-empty chart is cleared, it is saved to the chart History list. Removing the final target also resets the date selector to Today and disables comparison.

If the chart is new or the loaded bookmark has unsaved changes, clearing every target first opens a confirmation dialog. You can create or update the bookmark before continuing, or clear the chart and discard those changes. See [[Bookmarks, History and Undo#unsaved-chart-changes]].

## Entity names and areas

When multiple entities have the same friendly name, it can be difficult to tell them apart. Advanced History appends the entity's area name unless that area is already included in the friendly name.

Double-click an explicitly selected entity chip to edit its display name for the current chart. Press Enter or move focus away to save it; press Escape to cancel. Clear the custom name to return to the Home Assistant or registry name. The override changes the chip and graph label only—it does not rename the Home Assistant entity—and is retained by panels, Undo/Redo, Bookmarks, chart History, share links and dashboard export.

Enabled registry entities remain available in the target picker while their integration or device is temporarily unavailable, even when Home Assistant has no current state for them. Existing entity selections also remain visible if an entity has been renamed or removed, so they can be identified and removed deliberately instead of disappearing silently. An unavailable entity's target chip uses Home Assistant's unavailable colour.

## Numeric and state graphs

Resolved entities are separated automatically:

- Numeric entities appear in **Numeric history**.
- Non-numeric entities appear in **State history** using a state timeline.

When both graph types are present, they are always rendered as separate graphs and those automatic headings identify each one. This also applies to a mixed Statistics Graph Chart Card opened through the Advanced History API. A single-type graph omits the automatic heading unless `card_header` is explicitly configured. Numeric graphs respect an explicitly selected numeric `chart_mode`; state-history graphs remain locked to `state_timeline`.

Both graphs follow the same shared period selection. Current graph settings and supported entity-specific options are passed to Statistics Graph Chart Card.

![State-history timelines for several entity types](images/state-timeline.png)

State-history graphs force `group_by: raw` and disable `auto_scale_points`. This retains every Recorder transition instead of aggregating or reducing the data, which could otherwise hide short events or make a state timeline misleading. These safeguards apply only to State history; numeric point scaling inherits its default from the panel's **Automatic detail** setting and can be explicitly overridden.

Advanced History also supplies Home Assistant's native state mappings and colours for supported domains while preserving explicitly configured state-map entries.

State timelines collapse to the minimum height needed by their rows, comparison rows, wrapped labels and x-axis. Numeric charts instead default to responsive `height: auto`; their height can still be overridden in Numeric chart options or the current chart editor. See [[Graph Settings and Card Defaults#responsive-graph-height]].

For long periods, Advanced History can use Automatic detail to let the card choose an appropriate grouping, or Fine detail when a closer view is needed. See [[Large-Range Detail]].

## Running totals

Numeric entities with `state_class: total` or `state_class: total_increasing` can be displayed as a running total for the selected period. Select the sigma button on an eligible entity chip to toggle that entity, or use the sigma button beside Y1 or Y2 to toggle every compatible entity on that axis.

Advanced History first calculates each bucket's change and then accumulates those changes from the beginning of the displayed period. Each comparison period receives its own running total. Attribute rows and entities without a compatible state class are not transformed.

Running-total choices are retained by panels, Undo/Redo, Bookmarks, chart History, share links and the Advanced History dashboard card. Ordinary Statistics Graph Chart Card export cannot reproduce this Advanced History transform and displays a warning before exporting without it.

## Data-source badges

Each graph displays a badge in its upper-right corner showing which Home Assistant data source the chart actually requested for its current load:

- **Blue — Recorder history**: raw state history from Home Assistant's Recorder. State timelines, such as door open/closed history, use this source.
- **Green — Long-term statistics**: aggregated long-term statistics. Eligible numeric entities can use this source even when the selected period is Today.
- **Amber — Mixed sources**: the current chart load requested both Recorder history and long-term statistics.
- **Loading**: Advanced History is waiting for the graph's first data request.

The selected date range does not determine the badge by itself. Two graphs using the same period may show different badges because their entity types and available statistics differ. For example, an energy sensor with a suitable `state_class` may use long-term statistics while a door sensor uses Recorder history.

Changing the date range or comparison starts a new detection cycle. The badge updates when the refreshed graph makes its first request and may change again if that same load subsequently requests the other source. Hover over the badge for a short explanation; the badge is informational and is not a button.

The detected source for each generated graph is also included in Advanced History's privacy-safe diagnostics.

![A long-term-statistics source badge on a comparison chart](images/data-source-and-comparison.jpeg)

## Entity safety limit

Area and device targets can resolve to many entities. **Maximum entities** in the integration configuration limits the number shown to protect recorder and browser performance. When the limit is reached, Advanced History displays a notice.

Hidden registry entities are excluded unless **Include hidden entities** is enabled.
