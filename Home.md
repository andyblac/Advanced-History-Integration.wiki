# Advanced History Wiki

Advanced History is a Home Assistant custom integration that provides a familiar History-style panel powered by [Statistics Graph Chart Card](https://github.com/cataseven/Statistics-Graph-Chart-Card).

It is designed for quickly selecting areas, devices, entities and individual entity attributes, then exploring their history without creating a permanent dashboard card first.

![Advanced History with multiple panels, dual Y axes, yearly comparisons and automatic detail](images/advanced-history-overview.png)

> **Required dependency:** Statistics Graph Chart Card **v3.32 or newer** must be installed separately. Multiple panels require **v4.02 or newer**. Advanced History detects when the card is missing and provides an **Install using HACS** link.

## Start here

1. [[Installation]]
2. [[Getting Started]]
3. [[Targets and Charts]]
4. [[Dates and Comparisons]]
5. [[Multiple Panels]]

## Customize and save

- [[Graph Settings and Card Defaults]]
- [[More Info Graphs]]
- [[Bookmarks History and Undo]]
- [[Configuration Reference]]

## Desktop / tablet only

The following editing features are available on wider desktop and tablet layouts:

- Multiple independent panels, including adding, closing, renaming and rearranging tabs.
- Selecting and editing targets on the secondary **Y2** axis.

Mobile uses a single-panel layout and does not show the Y2 target picker. Bookmarks containing Y2 targets can still be opened and viewed on mobile; the Y2 targets simply cannot be edited there.

These features follow the available screen width, not the physical device type.

## Card integrations

- [[Add the Current Panel to a Dashboard]] — export an interactive Advanced History card or native Statistics Graph Chart Card cards.
- [[Advanced History API]] — open a custom card's current chart in Advanced History.

## Help and maintenance

- [[Troubleshooting]]
- [[Updating]]

Advanced History is available from the default HACS repository.
