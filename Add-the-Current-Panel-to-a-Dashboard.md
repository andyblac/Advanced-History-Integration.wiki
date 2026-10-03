# Add the Current Panel to a Dashboard

Open the floating period selector's three-dot menu to add the active chart to a Home Assistant dashboard. Two export formats are available:

- **Add current panel to dashboard** creates one interactive Advanced History card containing the complete panel.
- **Add current chart to dashboard** creates ordinary Statistics Graph Chart Card cards from the currently rendered graphs.

![Period selector menu with both dashboard export formats and Auto hide](images/dashboard-export-menu-v2.png)

Both formats are snapshots of the current panel and default to the full width of a Sections dashboard.

## Advanced History dashboard card

**Add current panel to dashboard** is the recommended format when you want the panel's coordinated controls on a dashboard. It creates a `custom:advanced-history-sgcc-card` containing the current numeric and state graphs.

![Advanced History dashboard card with climate mode shading and shared date controls](images/advanced-history-dashboard-card.png)

The dashboard card retains:

- the selected entities and attributes, including Y1 and Y2 assignment and custom display names;
- hidden-series state and whole-axis visibility controls;
- graph and entity presentation options;
- the shared date and day-time-range controls;
- comparison choice, independent Y1/Y2 counts, Y2 inclusion and optional comparison banner;
- Auto, Fine or Manual detail mode, optional detail banner and synchronized child-chart scaling;
- per-entity and per-axis running totals;
- optional embedded state-history strips;
- active climate-action shading; and
- synchronized download, tooltip, zoom and scrolling behaviour across its child graphs.

Date, time, grouping and comparison interactions update every child graph together. Dashboard cards with the same date-picker group also follow one another. When enabled in the card editor, the download button saves one graph as CSV or packages multiple graphs into a ZIP.

The card does not include Advanced History's target pickers, bookmarks, panel tabs, Undo/Redo or chart History. Later changes made in the sidebar panel do not alter an exported card.

### Edit the dashboard card

Open Home Assistant's card editor after adding the card. The **Advanced History Card** section controls its title, whether date navigation and the download button are shown, and the group used to synchronize compatible cards. When the exported panel contains both graph types, separate **Numeric history** and **State history** tabs expose the applicable Statistics Graph Chart Card editor.

Runtime date, grouping, detail, comparison and legend-visibility selections survive dashboard reconnects and refreshes. Graph-editor and legend visibility changes are written back through Home Assistant's card configuration flow; save the dashboard when prompted so they remain part of the dashboard configuration.

## Native chart export

Select **Add current chart to dashboard** when you want standalone `custom:statistics-graph-chart-card` configurations without the Advanced History wrapper. Each rendered numeric or state graph becomes an independent card. Cards exported together share Statistics Graph Chart Card groups so their date picker, grouping, tooltip, zoom and scrolling controls remain synchronized.

Native export preserves resolved entities and selected attributes, entity options, colours, axes, state maps, comparisons, current grouping and aggregation, and supported graph display settings. It does not support Advanced History's running-total transform; if running total is active, the export dialog warns that the native cards will use the underlying series instead.

## Hidden and deselected entities

If the panel contains deselected targets, the suggestion dialog shows **Hide entities on load**. It is disabled by default, leaving those rows at `enabled: false` so the exported dashboard card matches the panel. Turn the option on to export them with `enabled: true` and `auto_hide: true`: they start without a plotted series. Existing card- and entity-level legend settings are preserved. No deselected entity is omitted. The YAML fallback provides the same choice.

## Placement and new views

Advanced History opens Home Assistant's native **Add to dashboard** flow. Select an editable dashboard and view, review the card preview, and then select **Add to dashboard**. Home Assistant controls which dashboards and views the current user may edit.

The view chooser also offers **Add view**. Enter a title and select a Sections or Masonry layout to create the destination view without leaving the export flow.

If Home Assistant's native placement flow is unavailable, Advanced History shows copyable YAML for the selected export format. When native chart export contains two graphs, the fallback YAML uses a vertical stack so both cards can be copied in one operation.
