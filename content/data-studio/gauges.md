---
title: "Gauges"
weight: 5
params:
    menuPre: '<i class="fa-solid fa-gauge-high"></i> '
---

The Gauges window shows the open log's channels as gauges: numbers, bars, dials, targets, lists and strip charts, on tabs. Each gauge shows its channel's value at the active cursor, so the gauges move with the cursor and with playback, and an enumerated channel shows its label. Gauges are free, with no limit on tabs or gauges.

View > Gauges shows the window while a log is open. It first docks beside the Video window. Gauges show the main log only, not its overlaid logs.

## Adding gauges
Right-click an empty part of a tab and pick the gauge to add. It goes where you clicked, and Gauge Properties opens so you can pick its channel.

| Gauge | Description |
|---|---|
| Add Numeric Gauge | The channel's value as a number. |
| Add Bar Gauge | A bar filling from Display Min to Display Max. |
| Add Dial Gauge | A needle on a scale, with a second needle for a Secondary Parameter. |
| Add Target Gauge | A Control Parameter against a Target Parameter, such as a measured pressure against its target. |
| Add Runtime List | Several channels' values in rows. |
| Add Strip Chart | Several channels plotted over the last few seconds up to the cursor. |

You can also drag a channel from the Parameters window onto a gauge. A Numeric, Bar, Dial or Target gauge then shows that channel, and a Runtime List or Strip Chart adds it to its list.

A gauge whose channel isn't in the open log shows it dimmed, with "Not in this log", so a layout made for one logger still opens with another's logs.

## Moving and sizing
Drag a gauge to move it, and drag its bottom-right corner to size it. Gauges snap to a small grid so they line up.

Right-click a gauge for:

| Setting | Description |
|---|---|
| Lock Gauge | Stops the gauge being moved, sized or deleted by accident. |
| Delete Gauge | Removes the gauge, after asking. |
| Properties... | Opens Gauge Properties. |

The tab's right-click menu has Lock All and Unlock All, for every gauge on the tab at once.

A click or drag on a locked Strip Chart moves the cursor to that time, so a strip chart can be used to look along the log.

## Gauge Properties

| Setting | Description |
|---|---|
| Title | The heading of a Runtime List, Strip Chart or Target gauge. |
| Parameter | The channel a Numeric or Bar gauge shows. Click it to pick from the log's channels. |
| Primary Parameter, Secondary Parameter | A Dial's two needles. The second is optional. |
| Target Parameter, Control Parameter | What a Target gauge compares. |
| Parameters | A Runtime List's or Strip Chart's channels, with Add, Delete, Delete All, Move Up and Move Down, and each line's Colour on a Strip Chart. |
| Display Min, Display Max | The ends of a Bar, Dial or Target gauge's scale. |
| Warning Min, Warning Max | Where a Dial or Target gauge shows its warning colours. |
| Y Axis Range | A Strip Chart's vertical scale: Auto to fit the values shown, or Custom with a Min and Max. |
| Time Range | How many seconds a Strip Chart shows, from 2 to 240. |

A new Bar, Dial or Target gauge takes its Display Min and Display Max from the channel's range in the log, rounded to tidy steps, with zero at one end where it fits. Its warning limits start off. Limits you type stay when you pick another channel.

## Tabs
Click a tab to show it, and the + at the end of the tabs to add one. Right-click a tab for Add Tab..., Delete Tab, Move Tab Left, Move Tab Right and Properties..., where it's renamed.

## Saving gauges
The tabs and their gauges are saved in the layout, with the plots, so they come back whenever that layout is opened. Saving a layout needs a Data Studio Licence, as it does for plots.
