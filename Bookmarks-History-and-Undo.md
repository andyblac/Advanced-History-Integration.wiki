# Bookmarks, History and Undo

Advanced History provides three related ways to return to an earlier chart.

## Bookmarks

Bookmarks are named, reusable chart snapshots. A bookmark stores:

- selected areas, devices, and entities;
- start and end dates;
- comparison mode;
- current graph-card settings;
- entity-specific styling;
- selected entity states and attributes, including categorical value maps;
- graph height and default hours.

Bookmarks are stored by Home Assistant user and synchronized through Home Assistant. The same user can therefore access them from different browsers or devices.

If server synchronization is temporarily unavailable, the bookmark remains cached on the current device and synchronization is retried later.

Use the actions in the Bookmarks dialog to restore or delete saved items. When you load a bookmark and then change its targets, selected attributes, date range, comparison, visibility, or graph settings, an **Update** icon appears beside that bookmark's delete icon. Select it to replace the saved bookmark with the current chart.

The **Save current** action remains available, so you can save the changed chart as a separate bookmark instead. Clearing all bookmarks affects the current user's bookmark library.

## Unsaved chart changes

Advanced History protects unsaved work before an entire chart is cleared:

- A new chart offers **Create bookmark** or **Clear**.
- A changed bookmark offers **Save** or **Clear**.
- Loading a bookmark while a new chart is open offers **Create bookmark** or **Don't save**.
- Loading another bookmark while the current bookmark has unsaved changes offers **Save** or **Don't save**.

These actions use Home Assistant's native confirmation dialog. **Clear** and **Don't save** are destructive actions because they discard the current unsaved changes. An unchanged loaded bookmark can be cleared or replaced without an additional warning.

## Shareable chart links

Open **Bookmarks** and select **Copy share link** to copy a link for the chart currently displayed. You do not need to save the chart as a bookmark first.

The link includes the information required to recreate the chart:

- selected and hidden targets;
- start and end dates;
- comparison mode;
- current graph-card and entity settings;
- selected entity states and attributes, including categorical value maps;
- graph height and default hours.

Opening the link loads that snapshot as the current Advanced History chart. It does not create or update a bookmark, and subsequent changes are independent of the original chart. The receiving browser must have access to the same Home Assistant instance, Advanced History and Statistics Graph Chart Card.

Shared links do not contain history values or bookmark libraries. They do contain encoded entity, area or device identifiers needed to restore the selection, so only share them with trusted users who already have appropriate access to the Home Assistant instance.

![Bookmarks and the Copy share link action](images/bookmarks-share-links.jpeg)

## Chart History

History keeps up to ten charts that were active immediately before their targets were cleared or replaced. This includes:

- selecting **Remove all selections**;
- removing the final target;
- replacing the current chart through an entity-dialog **Show more** action;
- another navigation action replacing a non-empty selection.

History entries contain the same chart, target, attribute, date, and comparison information as bookmarks. History is browser-local because it describes that browser's navigation session.

## Undo and Redo

Undo and Redo track incremental changes to the current chart, such as target, attribute or graph-setting edits. They avoid filling the History list with every small adjustment.

Loading a bookmark starts a fresh Undo/Redo session. The buttons remain unavailable until you make a new change, after which Undo returns to the bookmark as it was loaded.

Clearing every target—using **Remove all selections**, removing the final target, or applying an empty target selection—also clears Undo and Redo. The chart that existed before it was cleared remains available in chart History.

Undo/Redo stacks are browser-local. Restoring a bookmark or History entry does not overwrite integration-wide Card Defaults.
