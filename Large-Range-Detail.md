# Large-Range Detail

Advanced History can scale numeric-chart detail automatically for every date range. For long ranges it also provides a Fine detail mode, keeping month- and year-scale charts readable while allowing a closer view when needed.

The feature is enabled by default. Its long-range controls appear when the selected period reaches the configured threshold, which defaults to **31 days**.

## Automatic detail

With **Automatic detail** enabled, Statistics Graph Chart Card automatically chooses point density and grouping for numeric charts at every range unless the numeric defaults or current chart explicitly override it. When a range reaches the threshold:

- Statistics Graph Chart Card chooses an appropriate interval for the selected range.
- The chart's Group By picker remains hidden while Automatic detail controls the resolution.
- An information banner shows that automatic grouping is active.

This is the recommended mode for normal use.

Select the close button to dismiss the information banner without changing the active detail mode. The dismissal applies only to the current selected range. Selecting a different qualifying range shows the banner again.

## Fine detail

Select **Show fine detail** in the information banner when you need a more detailed view. Advanced History then uses a finer fixed grouping suitable for the size of the selected range and shows the Group By picker so it can be adjusted further.

Fine detail may take longer to process and render, especially with many entities or comparison enabled. A warning banner remains visible while it is active.

Once selected, Fine detail remains active while you change or navigate date ranges. Select **Use automatic detail** to return to automatic grouping. Clearing all chart selections also resets the mode to Automatic detail.

For ranges shorter than the configured threshold, the detail banner is not shown. Automatic point scaling follows the inherited default or an explicit chart override.

With the default 31-day threshold, complete calendar months qualify even when they contain only 28, 29 or 30 days.

![Fine detail showing daily grouping for a year comparison](images/fine-detail.jpeg)

## Configure the feature

Open **Settings → Devices & services → Advanced History**, then select the cog for the **Advanced History** service.

| Setting | Description |
| --- | --- |
| **Automatic detail** | Sets the inherited `auto_scale_points` default for numeric panel charts. Explicit numeric defaults and current-chart options can override it. Long ranges also receive the Automatic/Fine detail controls. |
| **Automatic detail threshold (days)** | The minimum selected range that activates the detail controls. The default is 31 days; accepted values are 7–3650 days. |

## What Automatic detail controls

Automatic detail supplies defaults for numeric charts; it does not overwrite settings chosen by the user.

| Mode | Chart defaults supplied by Advanced History |
| --- | --- |
| **Automatic detail enabled** | `auto_scale_points: true` |
| **Automatic detail disabled** | `auto_scale_points: false` |
| **Fine detail** | `auto_scale_points: false`, a suitable `group_by`, and a visible Group By picker |

Fine detail uses `6h` grouping for ranges up to 92 days, `date` grouping above 92 days, and `week` grouping above 730 days.

## When a chart uses manual detail

A numeric chart switches from Automatic/Fine detail to manual control when its numeric defaults or current chart settings contain any of these:

- `auto_scale_points`
- `points_per_hour`
- `group_by`
- `show_pph_picker: true`
- `show_group_by_picker: true`

Advanced History then honours those settings and hides the detail banner. A configured `points_per_hour`, `group_by`, or enabled resolution picker also defaults auto-scaling off so the manual control can take effect. Picker position and layout settings alone do not switch the chart to manual control.

To return a current chart to Automatic detail, open its chart editor and select **Reset**. This removes the chart's overrides and restores automatic control. If **Numeric chart options** also contain one of the manual settings above, reset those defaults as well.

Fine detail applies only while the selected range qualifies for Large-Range Detail. Other chart options are not changed by this feature. More Info graphs retain their independent `auto_scale_points` configuration, and state timelines remain raw.

Fine detail defaults the Group By picker to visible so the active grouping can be inspected or changed. When you choose another value in that picker, the warning banner updates to name the grouping actually selected. Explicitly enabling a resolution picker instead opts that chart into manual detail control.

The active mode and grouping are included in the privacy-safe Diagnostics report.
