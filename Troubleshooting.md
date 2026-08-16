# Troubleshooting

## Statistics Graph Chart Card could not be loaded

1. Select **Install using HACS** on the Advanced History error screen.
2. Install or update Statistics Graph Chart Card to **v3.32 or newer**.
3. Return to Advanced History and select **Retry**.

If it is already installed, check **Settings → Dashboards → Resources**. For an unusual resource location, enter its exact URL in **Graph card module URL** under the Advanced History configuration.

## Advanced History is missing from Add Integration

- Confirm the directory is `/config/custom_components/advanced_history`.
- Confirm `manifest.json` is directly inside that directory.
- Restart Home Assistant after copying the integration.
- Check Home Assistant logs for manifest or import errors.

## The panel shows an older version

1. Reload or restart the integration as required by the update.
2. Hard-refresh the browser.
3. If necessary, clear the Home Assistant frontend cache.

The loaded Advanced History frontend version is written to the browser console.

## The target picker does not load

Reload the page after Home Assistant has fully started. If it continues, check the browser console and Home Assistant logs for an Advanced History error.

## The date picker does not load

Advanced History initializes its own Energy date-selection collection. Configuring the Home Assistant Energy dashboard or adding an `energy-date-selection` card to another dashboard is not required.

If the date picker remains unavailable:

1. Confirm Advanced History **v2.0.0-beta.7 or newer** is installed.
2. Hard-refresh the browser after updating.
3. Check the browser console for **Advanced History: Energy date selector failed to load** or an Energy collection warning.
4. Include those messages and a privacy-safe diagnostic report when opening an issue.

## Add panel reports a card version requirement

Multiple panels require **Statistics Graph Chart Card v4.02 or newer** because each panel needs its own Energy Date Sync collection. Update the card through HACS, then hard-refresh the browser. Single-panel use remains available with supported older card versions.

## The More Info replacement is not shown

- Confirm a separate **More-Info** service appears under **Settings → Devices & services → Advanced History**.
- If it is missing after updating from a version before 0.6.0, select **Add service** and create it.
- Open its cog and confirm **Use Statistics Graph in More Info** is enabled.
- Confirm Statistics Graph Chart Card is installed and registered as a dashboard resource.
- Hard-refresh the browser after updating frontend files.

## The native and replacement More Info graphs appear to redraw

Confirm version 0.6.1 or later is installed, then hard-refresh the browser. When the More Info replacement is disabled, Advanced History should leave Home Assistant's native graph untouched.

## Restore Home Assistant's native More Info graph

Open the **More-Info** service configuration and disable **Use Statistics Graph in More Info**. See [[More Info Graphs]].

## Bookmarks are missing on another device

- Confirm both devices use the same Home Assistant user.
- Reopen **Bookmarks** to refresh the server copy.
- Check the browser console for a bookmark synchronization warning.

Chart History, desktop panel tabs, and Undo/Redo are intentionally browser-local and do not follow the user to another browser or device. Chart History is shared by the panels in that browser; each panel has its own Undo/Redo stacks. Use Bookmarks for charts that need to be available across devices.

## A shared bookmark has not updated

Shared bookmarks are read-only live aliases rather than continuously pushed views. Reopen the bookmark, activate its panel, return to Advanced History, or return to the browser tab to fetch the owner's latest version. If Advanced History reports that the shared chart is unavailable, its owner has unpublished or deleted the bookmark.

## A saved date range is not restored

Wait for the Energy controls and saved-range loading banner to complete. The stored dates, day time range, comparison period, and comparison count should be applied together.

If the selector is blank after returning from another dashboard, hard-refresh once and confirm that the current release is installed.

## Too many entities or slow graphs

- Select more specific targets.
- Reduce **Maximum entities**.
- Avoid including hidden entities unless needed.
- Use a shorter date range for high-frequency data.
- For a long range, select **Use automatic detail** if Fine detail is active.

See [[Large-Range Detail]] for the threshold and grouping controls.

## Privacy-safe diagnostics

Advanced History can generate a diagnostic report for the chart currently displayed:

1. Select the cog in the header of the graph you want to diagnose.
2. Select **Diagnostics** in the Graph settings header.
3. Review the JSON preview.
4. Select **Copy diagnostics** and paste it into the GitHub issue inside a JSON code block.

![The Diagnostics action in Graph settings](images/graph-settings-diagnostics.png)

The report includes software versions, browser and timezone information, the selected date range and comparison mode, target counts, privacy-safe attribute selections, effective chart settings and non-sensitive entity metadata.

Privacy filtering is always enforced and is not a user setting. The report:

- does not include history or state values;
- replaces entity IDs with aliases such as `entity_1`;
- excludes friendly names, area/device/user and registry IDs;
- excludes annotations, state maps, bookmarks and Home Assistant URLs.

The browser user-agent string is included because browser and operating-system versions are often important when diagnosing frontend problems. The complete report is shown before copying so it can be reviewed first.

## Reporting an issue

Include:

- the copied **Diagnostics** report;
- relevant browser-console and Home Assistant log messages;
- exact reproduction steps.

For visual or data-related problems, also include a screenshot and, when requested, a small export of the affected chart data. Diagnostics intentionally contain no history values.

Open issues in the [Advanced History repository](https://github.com/andyblac/Advanced-History-Integration/issues).
