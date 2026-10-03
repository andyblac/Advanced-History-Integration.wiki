# Dates and Comparisons

Advanced History uses its own shared period selector, built from Home Assistant's native date-range controls so its behaviour remains familiar and localized. It does not depend on the Energy dashboard or an Energy date-selection collection.

## Select a period

Select the date label in the floating footer to choose a common range or a custom start and end date. Supported native choices can include:

- Today and yesterday
- This week or month
- Recent rolling periods
- Months and years
- Custom date ranges

Use the left and right arrows to move by the currently selected range. **Now** returns the current period while preserving its type—for example, the current month when viewing a month.

Selecting **Today**, **Yesterday**, or a calendar date resets an existing time window to the full day.

### Auto hide

Open the period selector's three-dot menu and enable **Auto hide** to move the floating selector out of the graph area when it is not in use. Move the pointer to the bottom reveal area or focus it with the keyboard to show the controls; they hide again after focus or the pointer leaves. This preference is stored in the current browser and applies across panels.

## Day time range

Day views include a clock control beside the date. Select it to choose the start and end time shown by the graphs. The selected window can cross midnight, and the left and right arrows move the complete window across the correct date boundary.

The **1H**, **2H**, **4H**, **8H**, **12H**, and **24H** shortcuts select a rolling period ending at the current time. While a shortcut is active, the time window and graph data advance automatically each minute. Rolling ranges are stored independently with each panel and are restored with saved panels and bookmarks. Switching panels, leaving Advanced History and returning, reloading a bookmark, or selecting **Now** recalculates the range against the live current time rather than restoring a stale clock value.

![Time-range picker with rolling period shortcuts](images/day-time-range.png)

![Rolling two-hour range with two sequential previous-period comparisons](images/y1-y2-rolling-comparison.png)

Preset, start-time, end-time, and Reset changes are previewed on the chart while the dialog remains open. Choose **Select** to keep the preview. **Cancel**, Escape, or selecting outside the dialog restores the previous range without adding the preview to Undo or chart History.

Selecting a manually edited start or end time creates a fixed range. Selecting a calendar date or using the date-navigation arrows also leaves rolling mode.

Select **Reset** in the time dialog to return to **00:00 – 23:59**. Moving from a day view to a week, month, year, rolling, or custom multi-day range also removes the time window. Clearing the chart resets the selector to the full current day.

For the current day, numeric and state graphs stop at the current time even when the selected window extends into the future.

## Compare data

Open the footer menu and enable **Compare data**, or use the comparison button beside **Y1 Primary axis**. The Y1 comparison menu controls whether comparison is enabled, whether the comparison banner is shown, the comparison period, and the number of earlier periods:

| Selected range | Comparison choices |
| --- | --- |
| Day | Previous period, Last week, Last month, Last year |
| Day with a time range | Previous period, Yesterday, Last week, Last month, Last year |
| Week | Previous period, Last month, Last year |
| Month | Previous period, Last year |
| Year | Previous period |
| Other or custom range | Previous period, Yesterday, Last week, Last month, Last year |

When only **Previous period** applies, it is the only period offered. Changing between range types—for example, day to week or week to month—resets an active comparison to **Previous period**. Moving the current range with the left and right arrows keeps the selected comparison type.

The number beside the comparison choice selects how many earlier periods are drawn, from 1 to 10. Numeric and state-history charts both support the selected comparison. Disable comparison from either menu to return to a single period.

The optional comparison banner names every actual period represented by the comparison lines. Its labels adapt to the selected range: for example, a month view uses compact month-and-year labels, while a day or time-range view identifies each individual date or time slot. The banner does not describe the periods as one continuous range when only discrete days, weeks, months, or years are being compared. Hide or show it independently from the Y1 comparison menu without disabling comparison data.

When a graph has a single visible Y1 series, Advanced History assigns distinct automatic colours to that series' comparison periods. This continues to work when other selected Y1 series are temporarily hidden. In a dual-axis chart, Y1 owns that comparison palette while it has a visible series; a single visible Y2 series uses it when every Y1 series is hidden.

When Y2 targets are present, its comparison button opens a second menu. Y2 inherits the comparison period chosen for Y1, but can be enabled or disabled independently and can use its own comparison count from 1 to 10. Excluding Y2 leaves its current-period lines visible while Y1 continues to use its selected comparisons. The comparison banner option is available from both axis menus and applies to the complete chart.

For a day time range, **Previous period** places each earlier time slot sequentially before the selected slot. For example, comparing **06:00 – 08:00** with four previous periods draws **22:00 – 00:00**, **00:00 – 02:00**, **02:00 – 04:00**, **04:00 – 06:00**, then the selected **06:00 – 08:00** range. The comparison banner names each earlier time slot. **Yesterday**, **Last week**, **Last month**, and **Last year** compare the selected time range with the same hours in each earlier period.

## Saved date ranges

Bookmarks and chart History store:

- start date;
- end date;
- day time range, when configured;
- comparison period and independent Y1/Y2 comparison counts;
- comparison-banner visibility.

Restoring a saved chart reapplies its period before loading its graph data. A loading banner remains visible until data for the restored range arrives.

## Clearing a chart

When all targets are removed, Advanced History:

1. Archives the previous chart.
2. Resets the date and time range to the full Today period.
3. Turns comparison off.
4. Clears any pending saved-range restoration.
