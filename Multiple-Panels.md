# Multiple Panels

Advanced History supports multiple independent chart panels on desktop.

## Add and switch panels

Select the **Add panel** button in the header to create a new tab. Select a tab name to switch panels.

The **Maximum tabs** setting in Advanced History’s configuration controls how many desktop tabs can be open at once. It defaults to 10.

The tab strip uses all space available between the panel title and header actions. When the tabs no longer fit, left and right controls appear and scroll to complete tab boundaries. A newly added or selected tab is automatically brought fully into view.

Each panel keeps its own:

- selected and hidden targets;
- loaded bookmark and unsaved-change state;
- date and day time range;
- comparison period and comparison count;
- graph and entity settings;
- automatic or fine-detail state;
- Undo and Redo stacks.

Panel tabs and their current charts are stored in the browser and restored after a page reload, forced refresh, or Home Assistant restart.

## Close a panel

Select the close button in a tab to clear and remove that panel. If it contains a new unsaved chart or changes to a loaded bookmark, the normal unsaved-changes dialog appears first. Closing the dialog leaves the panel open; saving or clearing completes the close.

At least one panel remains available. A newly created panel receives a new identity and starts with an empty chart and empty Undo/Redo stacks.

## Shared features

Bookmarks are synchronized per Home Assistant user and can be opened in any panel.

Chart History remains one browser-local list shared by all panels. Clearing or replacing a chart from any panel adds it to that shared list. Undo and Redo are different: their stacks belong only to the panel where the changes were made.

## Mobile behavior

Multiple panel tabs are available only on desktop widths. On mobile, Advanced History uses the normal single-panel layout.
