---
title: "Mectric Device Logs"
weight: 2
params:
    menuPre: '<i class="fa-solid fa-microchip"></i> '
---

Data Studio opens the logs Mectric's own apps save: TMtune's `.tmlog` logs from the TCM, MVICal's `.mviclog` logs from the MVIC, and MectriCal's `.mlf` logs. That includes the TCM's data logger downloads and the logs TMtune and MVICal save by themselves. Opening them is free.

Open one with File > Open Log..., by dropping it on the window, or from the welcome screen's recent list. Log Decode shows what the log is before it opens.

## Units and labels
A log holds each channel's values, but not its units, decimal places, colour or the labels of its values, such as the gear's R, N and 1st. Those come from the device's firmware definition, which Data Studio reads from TMtune, MVICal or MectriCal installed on the same PC. There's nothing to set up: install the app for the device and Data Studio finds it.

| Device | Firmware | App |
|---|---|---|
| TCM | 0.34 and later | TMtune |
| TCM | Before 0.34 | MectriCal |
| MVIC | 1.5 and later | MVICal |
| MVIC | Before 1.5 | MectriCal |
| uPDM4 | All | MectriCal |

Each log is shown with the definition of its own firmware version, such as TCM firmware 0.45, never a nearby one. An app has the definitions of the firmware released before it, so a log from newer firmware needs a newer TMtune or MVICal. Where two installed apps have the version, either is used, as they're the same.

Channels are shown as TMtune and MVICal show them before you pick other units: in metric units, or the units the definition gives the channel. Each channel has the definition's colour, and an enumerated channel such as the gear shows its labels at the cursor and on gauges.

## Without its definition
A log whose definition isn't installed still opens, with its channels as they were logged: their names, and their values as the device logged them with no units shown. An enumerated channel shows numbers, such as -1 for reverse. Log Decode says which app has the definition, for example "No definition for TCM firmware 0.45. Install or update TMtune." An app installed while Data Studio is open is used for the next log opened.

## What Log Decode shows
 - The device, its serial number and its firmware version.
 - When it was logged, and how long it runs.
 - The log's comments, and its details such as Vehicle, Driver and Venue.
 - The app whose definition it's shown with, or the app it needs.

## Markers
The log's markers are drawn on the plots as TMtune draws them: where logging started and stopped, and the markers added while logging.

## Channel names
With a Data Studio Licence, the TCM's and MVIC's common channels take the names ECUs' logs are given, such as Engine Speed, Throttle Position, Coolant Temperature, Transmission Temperature, Oil Pressure, Lambda, Battery Voltage, Vehicle Speed, Gear and the GPS channels. A TCM log overlaid on an ECU's log then lines up channel by channel, and one layout works with both. Hovering a renamed channel in the Parameters window shows the name it was logged with.

Map This Channel... in a channel's right-click menu gives a channel a name of your own, from the name TMtune or MVICal shows it by. Your names are kept in File > Options... > Channel Names..., and are used for logs opened after they're saved.
