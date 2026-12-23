---
title: "Trace, Monitor and Bit View"
weight: 3
params:
    menuPre: '<i class="fa-solid fa-list"></i> '
---

## Trace
The Trace lists every frame from every open channel as it arrives: its time, channel, direction (Rx, Tx, or TCM for a TCM's own frames), ID, its message's name from the DBCs, length and data. Error frames and markers are rows of their own.

 - **Time** is seconds from the start of the trace, the time of day, or Delta: seconds since the frame before with the same ID.
 - **Hex** and **Decimal** change how IDs and data are shown.
 - **Filter IDs** shows only some IDs: `100-1FF,7E0`, or an ID and mask such as `18FEF100/1FFFFF00`. The channels, directions and error frames shown are picked beside it.
 - **Find** goes to the next frame with an ID or data.
 - **Follow** keeps the newest frames in view. Scrolling up holds the view still while frames are still captured.
 - A frame's arrow, or a double-click, shows its signals under it. The toolbar shows every frame's.
 - **Clear** empties the trace and the Monitor.

The trace keeps the last 10 million frames by default (File > Options > Trace), dropping the oldest. Record to a log to keep everything (see [Recording and Trace Files](recording-and-files.md)).

## Monitor
The Monitor has a row for each ID on each channel: its message, how many frames, the period between them (the average over about the last second, so a change of rate shows within a second or two, and the minimum, maximum and jitter since the stats were cleared), its length and its latest data. Clear Stats counts from now without clearing the trace.

## Signals
The Signals panel shows the latest value of every signal in the frames received, decoded by the DBCs, with each message's raw bytes. It can show every node's messages, or only the ones a node sends.

## Right-click menu
A frame's right-click menu, in the Trace or the Monitor, copies it, shows only its ID in the Trace, shows its message in the Database view, defines a new message for its ID in a DBC, adds it to the transmit list, or opens it in the Bit View.

## Bit View
The Bit View shows one ID's frames as a grid of bits, byte by byte, as they arrive. Click an ID's row in the Monitor to show it, or pick one in the Bit View itself:

 - Each bit's latest value, with a light that fades when it changes.
 - Bits that have never changed dimmed, and those always 0 or always 1 marked, which narrows down where a signal can be.
 - The DBC's signals drawn over the bits, from their least to their most significant bit. For a multiplexed message, the page picker shows the signals one multiplexor value chooses.
 - With Hide known signals ticked, the bits the DBC's signals already decode are hatched over, without their values or arrows, so the bits still to define stand out. Hover a hatched bit to see which signal has it.

Drag across bits to read them as a number, Intel or Motorola, signed or unsigned, live. Once the bits cross a byte the two orders take different bits: click the Intel or Motorola row under the grid to choose. The Bit View starts with the order the message's signals use in its DBC. Create Signal adds the bits to the message as a new signal in the order chosen, and defines the message first if no DBC has it.

In an opened trace, the Bit View shows the frame at the plots' cursor: the ID's last frame at or before it, with the bits that changed in the two seconds before it lit. Changes counts the whole trace. Selecting a frame in the Trace shows its ID in the Bit View and moves the cursor to it. The Plots view has a Bit View too, so dragging the cursor, or playing the plots, steps through the frames.

## Status bar
The status bar shows how many channels are open, the worst bus state among them (error active, warning, passive or bus off), frames per second and bus load, and the recording.
