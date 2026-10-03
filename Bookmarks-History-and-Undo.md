# Bookmarks, History and Undo

Advanced History provides three related ways to return to an earlier chart.

## Bookmarks

Bookmarks are named, reusable chart snapshots. A bookmark stores:

- selected areas, devices, and entities;
- start and end dates;
- day time range, when configured;
- comparison period and independent Y1/Y2 comparison counts;
- comparison-banner visibility;
- Auto, Fine or Manual detail mode and detail-banner visibility;
- current graph-card settings;
- entity-specific styling;
- panel-specific entity display names, running-total choices and embedded state-strip layout;
- selected entity states and attributes, including categorical value maps;
- graph height and default hours.

Bookmarks are stored by Home Assistant user and synchronized through Home Assistant. The same user can therefore access them from different browsers or devices.

The Bookmarks dialog separates **My bookmarks** from **Shared** bookmarks. Home Assistant administrators can also open a tab for each user with saved bookmarks. Administrators have full access to these libraries and can use the people icon beside any bookmark to make it visible to everyone or return it to its owner's private library.

A published bookmark remains owned by the Home Assistant user who created it. Its owner can edit the chart and update the bookmark normally. Other users receive a read-only live alias in the **Shared** tab: they can view it but cannot open its graph-settings editor or update the owner's bookmark. Use **Save current** to make a separate, editable bookmark in your own library.

Shared aliases refresh from the owner's authoritative bookmark when they are opened, when their panel is activated, and when Advanced History or the browser tab becomes active again. Changes made by the owner therefore appear without creating and redistributing a new bookmark. This differs from a shareable chart link, which is a fixed snapshot.

If server synchronization is temporarily unavailable, the bookmark remains cached on the current device and synchronization is retried later.

Use the actions in the Bookmarks dialog to restore, rename or delete saved items. Select the pencil button to rename one of your bookmarks without changing its chart. Each summary shows its target count, period, whether comparison is on or off, and save time. Drag the handle beside one of your bookmarks to reorder it; with a keyboard, focus the handle and use Arrow Up, Arrow Down, Home or End. Names and order are synchronized with your bookmark library. Shared bookmarks and another user's administrator-visible library remain read-only.

![Bookmark library with rename, reorder, sharing and delete controls](images/bookmarks-rename-reorder.png)

Deleting a published bookmark also removes its entry from **Shared**; clearing your bookmark library removes all shares owned by that library. A user who still has a deleted or unpublished alias open keeps the last rendered chart in read-only mode and is told that the shared chart is no longer available when it next refreshes.

When you load one of your own bookmarks and then change its targets, selected attributes, date or time range, comparison, visibility, or graph settings, an **Update** icon appears beside that bookmark's delete icon. Select it to replace the saved bookmark with the current chart.

The **Save current** action remains available, so you can save the changed chart as a separate bookmark instead. Clearing all bookmarks affects the current user's bookmark library.

## Unsaved chart changes

Advanced History protects unsaved work before an entire chart is cleared:

- A new chart offers **Create bookmark** or **Clear**.
- A changed bookmark offers **Save** or **Clear**.
- Loading a bookmark while a new chart is open offers **Create bookmark** or **Don't save**.
- Loading another bookmark while the current bookmark has unsaved changes offers **Save** or **Don't save**.

These actions use Home Assistant's native confirmation dialog. **Clear** and **Don't save** are destructive actions because they discard the current unsaved changes. Select the close button to dismiss the dialog without saving, clearing, or replacing anything. An unchanged loaded bookmark can be cleared or replaced without an additional warning.

## Shareable chart links

Open **Bookmarks** and select **Copy share link** to copy a link for the chart currently displayed. You do not need to save the chart as a bookmark first.

The link includes the information required to recreate the chart:

- selected and hidden targets;
- start and end dates;
- day time range, when configured;
- comparison period and independent Y1/Y2 comparison counts;
- comparison-banner visibility;
- Auto, Fine or Manual detail mode and detail-banner visibility;
- current graph-card and entity settings;
- panel-specific entity display names, running-total choices and embedded state-strip layout;
- selected entity states and attributes, including categorical value maps;
- graph height and default hours.

Opening the link loads that snapshot as the current Advanced History chart. It does not create or update a bookmark, and subsequent changes are independent of the original chart. The receiving browser must have access to the same Home Assistant instance, Advanced History and Statistics Graph Chart Card.

Shared links do not contain history values or bookmark libraries. They do contain encoded entity, area or device identifiers needed to restore the selection, so only share them with trusted users who already have appropriate access to the Home Assistant instance.

![Bookmarks with personal, shared and administrator user libraries](images/bookmarks-shared-libraries.png)

## Chart History

History keeps up to ten charts that were active immediately before their targets were cleared or replaced. This includes:

- selecting **Remove all selections**;
- removing the final target;
- another navigation action replacing a non-empty selection.

The standard entity-dialog **Show more** action opens a separate panel and therefore does not replace or archive the chart in the previously active panel.

History entries contain the same chart, target, attribute, date, time-range, and comparison information as bookmarks. History is browser-local and shared by all open Advanced History panels in that browser.

## Undo and Redo

Undo and Redo track incremental changes to the current chart, such as target, attribute, date, time-range, comparison, or graph-setting edits. They avoid filling the History list with every small adjustment.

Each desktop panel has its own Undo/Redo stacks. Switching panels restores the stacks belonging to that panel. Closing a panel discards its Undo/Redo session; a newly created panel starts with empty stacks.

Loading a bookmark starts a fresh Undo/Redo session. The buttons remain unavailable until you make a new change, after which Undo returns to the bookmark as it was loaded.

Clearing every target—using **Remove all selections**, removing the final target, or applying an empty target selection—also clears Undo and Redo. The chart that existed before it was cleared remains available in chart History.

Undo/Redo stacks and desktop panel tabs are browser-local. Restoring a bookmark or History entry does not overwrite integration-wide Card Defaults.
