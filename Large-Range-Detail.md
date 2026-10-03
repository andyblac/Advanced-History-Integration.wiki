# Chart Detail Modes

Every panel containing numeric history has a **Detail** button beside Y1. It provides three explicit modes for the current chart: **Auto**, **Fine** and **Manual**. The button changes icon to show the active mode.

## Modes

| Mode | Behaviour |
| --- | --- |
| **Auto** | Lets Statistics Graph Chart Card choose an appropriate point density. The Points per Hour and Group By pickers are hidden. This is the default. |
| **Fine** | Disables automatic point scaling and applies a finer range-aware resolution. The Group By picker remains available for adjustment. |
| **Manual** | Disables automatic point scaling and shows both the Points per Hour and Group By pickers. Use this when you want direct control. |

![Detail menu with Auto, Fine, Manual and banner controls](images/detail-mode-menu.png)

Fine detail can take longer to process and render, especially with many entities or comparison enabled.

The Fine presets are:

| Selected duration | Fine resolution |
| --- | --- |
| Up to 28 hours | Five-minute intervals (`interval`, 12 points per hour) |
| More than 28 hours, up to 8 days | Hourly |
| More than 8 days, up to 32 days | Six-hour |
| More than 32 days, up to 730 days | Daily |
| More than 730 days | Weekly |

![Fine detail showing daily grouping for a year comparison](images/fine-detail.jpeg)

## Detail banner

Auto and Fine can show an information banner naming the active resolution. In Fine mode the banner also warns that the extra detail may take longer to load. Use the action in the banner to switch between Auto and Fine.

Select the close button to dismiss the banner for the current range, or open the **Detail** menu and disable **Show detail banner** to keep it hidden. Banner visibility is saved as part of the chart.

## Saving and resetting

The selected mode and banner visibility are retained by panels, Undo/Redo, bookmarks, chart History, share links and the Advanced History dashboard card. Clearing all targets resets the chart to Auto with the banner enabled.

Auto and Fine control the resolution options needed for their mode, even when Numeric chart options contain older resolution values. Manual exposes the card's native resolution pickers. Other graph styling remains editable in the normal graph editor.

The integration's **Automatic detail** setting remains the inherited numeric point-scaling default for configurations that do not carry a chart mode. In Advanced History 2.2, the per-chart Detail menu is available at every numeric range rather than only after the older threshold. More Info graphs keep their independent `auto_scale_points` configuration, and state timelines always remain raw.

The active mode, grouping and banner setting are included in the privacy-safe Diagnostics report.
