---
title: "Channels"
weight: 2
params:
    menuPre: '<i class="fa-solid fa-plug"></i> '
---

The Connect button beside the menus opens the Connect window, as does Bus > Connect. It lists every channel of every interface CAN Studio finds, with its key (`pcan:1`, `kvaser:0`, `tcm:1`), whether it has CAN FD, its settings and its state. Tick the channels to use and press Connect, or double-click one. Any number can be open at once, and every one feeds the same trace.

The button shows Connected while a channel is open. To close a channel, press the button again and then Disconnect beside the channel. Hover the number of open channels at the left of the status bar for each one's bit rate and frames per second.

An interface unplugged while connected shows Reconnecting, and its channel opens again with the same settings once it's back. In the Connect window, hover a channel's name for its driver and serial number, and its state for its error counters and frames the adapter dropped.

## Channel Settings
The settings button beside each channel opens Channel Settings. They're kept for that interface, whichever USB port it's in, and the project saves them too.

| Setting | |
|---|---|
| Classic CAN / CAN FD | CAN FD needs an interface that has it |
| Nominal Bitrate, Sample Point | The arbitration phase, and the whole frame for classic CAN |
| Data Bitrate, Data Sample Point | CAN FD's data phase |
| Listen only | Receives without acknowledging frames or sending anything |
| Termination | The Mectric MCAN-FD's 120 ohm terminator |
| Bus-off recovery | Back on the bus by itself after bus off |

CAN Studio works out the bit timing for the interface's clock. Advanced shows the timing it chose, and Explicit timing sets the prescaler, Tseg1, Tseg2 and SJW yourself, for a bus whose timing has to match exactly. Save As keeps a set of settings by name, to load on another channel or give to the console with `--config`.

{{% notice style="info" %}}
A bus needs at least two nodes to work: one to send and one to acknowledge. With Listen only on, CAN Studio's channel doesn't acknowledge, so on a bus with only one other node that node's frames go unacknowledged.
{{% /notice %}}

## Mectric MCAN-FD
The MCAN-FD is a PEAK-compatible interface. It's named as one as soon as it's plugged in, unless another program has it open. Termination switches its terminator, and once it's connected its state's tooltip shows its supply voltage.

## A TCM as an interface
A Mectric TCM on the PC's Ethernet (firmware 0.44 on) is two channels, `tcm:1` and `tcm:2`, its CAN 1 and CAN 2, found by itself like a USB interface. TMtune can stay connected to the TCM at the same time.

 - The TCM's own settings are used: its CAN buses are set up in TMtune, and Channel Settings shows them without changing them. A bus that's off in the TCM's configuration shows Off and won't connect.
 - Frames the TCM sends itself are shown as received frames, with TCM in the Trace's direction column.
 - Frames sent through the TCM come from the TCM. It won't send one with an ID it sends itself.
 - Listen only means nothing is sent through the TCM.

## Virtual bus
Tick Virtual channels in the Connect window to show them there and wherever a channel is picked, such as the Transmit panel. They're one bus inside CAN Studio: a frame sent on one is received by the others. Use it to try out a DBC, a transmit list or a script with no hardware.
