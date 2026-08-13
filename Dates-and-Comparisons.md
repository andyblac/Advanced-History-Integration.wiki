# Dates and Comparisons

Advanced History uses Home Assistant's Energy date-selection and comparison controls so date behavior remains familiar and localized.

## Select a period

Select the date label in the floating footer to choose a common range or a custom start and end date. Supported native choices can include:

- Today and yesterday
- This week or month
- Recent rolling periods
- Months and years
- Custom date ranges

Use the left and right arrows to move by the currently selected range. **Now** returns the current period while preserving its type—for example, the current month when viewing a month.

Selecting **Today**, **Yesterday**, or a calendar date resets an existing time window to the full day.

## Day time range

Day views include a clock control beside the date. Select it to choose the start and end time shown by the graphs. The selected window can cross midnight, and the left and right arrows move the complete window across the correct date boundary.

The **1H**, **2H**, **4H**, **8H**, **12H**, and **24H** shortcuts select a rolling period ending at the current time. While a shortcut is active, the time window and graph data advance automatically each minute. Rolling ranges are stored independently with each panel and are restored with saved panels and bookmarks.

![Time-range picker with rolling period shortcuts](images/day-time-range.png)

![Rolling two-hour range with two sequential previous-period comparisons](images/y1-y2-rolling-comparison.png)

Preset, start-time, end-time, and Reset changes are previewed on the chart while the dialog remains open. Choose **Select** to keep the preview. **Cancel**, Escape, or selecting outside the dialog restores the previous range without adding the preview to Undo or chart History.

Selecting a manually edited start or end time creates a fixed range. Selecting a calendar date or using the date-navigation arrows also leaves rolling mode.

Select **Reset** in the time dialog to return to **00:00 – 23:59**. Moving from a day view to a week, month, year, rolling, or custom multi-day range also removes the time window. Clearing the chart resets the selector to the full current day.

For the current day, numeric and state graphs stop at the current time even when the selected window extends into the future.

## Compare data

Open the footer menu and enable **Compare**. The comparison banner provides choices appropriate to the selected range:

| Selected range | Comparison choices |
| --- | --- |
| Day | Previous period, Previous week, Previous year |
| Day with a time range | Previous period, Previous day, Previous week, Previous year |
| Week | Previous period, Previous month, Previous year |
| Month | Previous period, Previous year |
| Year | Previous period |
| Other or custom range | Previous period, Previous day, Previous week, Previous month, Previous year |

When only **Previous period** applies, the comparison-period menu is hidden. Changing between range types—for example, day to week or week to month—resets an active comparison to **Previous period**. Moving the current range with the left and right arrows keeps the selected comparison type.

The number beside the comparison choice selects how many earlier periods are drawn, from 1 to 10. Numeric and state-history charts both support the selected comparison. Disable Compare from the footer menu to return to a single period.

For a day time range, **Previous period** places each earlier time slot sequentially before the selected slot. For example, comparing **06:00 – 08:00** with four previous periods draws **22:00 – 00:00**, **00:00 – 02:00**, **02:00 – 04:00**, **04:00 – 06:00**, then the selected **06:00 – 08:00** range. The comparison banner reports the selected range and the complete comparison range. **Previous day**, **Previous week**, and **Previous year** compare the selected time range with the same hours in the earlier period.

## Saved date ranges

Bookmarks and chart History store:

- start date;
- end date;
- day time range, when configured;
- comparison period and comparison count.

Restoring a saved chart reapplies its period before loading its graph data. A loading banner remains visible until data for the restored range arrives.

## Clearing a chart

When all targets are removed, Advanced History:

1. Archives the previous chart.
2. Resets the date and time range to the full Today period.
3. Turns comparison off.
4. Clears any pending saved-range restoration.
