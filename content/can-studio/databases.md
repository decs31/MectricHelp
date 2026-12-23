---
title: "Databases"
weight: 5
params:
    menuPre: '<i class="fa-solid fa-database"></i> '
---

CAN Studio's databases are DBC files, the format most CAN tools read and write, so a database made in CAN Studio opens in other tools and theirs open in CAN Studio. What CAN Studio doesn't use from a file is kept and written back as it was.

File > Open DBC opens one, File > Open Recent DBC one opened or saved before, and File > New DBC starts one. Any number can be open, and each decodes every channel or the channels ticked in its properties. A frame's message is the first open DBC's that decodes its channel and has its ID.

## The Database view
The Network panel shows each open DBC as a tree: its nodes, the messages each node sends, and their signals. Find filters it by message or signal name. The Properties panel edits whatever is selected:

| Item | Properties |
|---|---|
| DBC | The channels it decodes, its version and encoding, its value tables and attribute definitions, and its issues |
| Node | Name and comment |
| Message | Name, ID, extended ID, length, CAN FD and bit rate switch, cycle time, transmitter (and others that send it), comment |
| Signal | Name, start bit, length, byte order, signed or unsigned, integer, float or double, factor, offset, minimum, maximum, unit, receivers, value descriptions, multiplexing, comment |

A signal's start bit is its least significant bit for both byte orders, as CANdb++ shows it by default. The DBC file itself holds a Motorola signal's most significant bit, so a big endian signal's start bit in the file can differ from the one shown.

Right-click in the tree to add or delete nodes, messages and signals, or drag a message onto another node. Edit > Undo and Redo (Ctrl+Z, Ctrl+Y) step back through the changes. CAN Studio asks to save a changed DBC before it closes.

The DBC's issues list what other tools would refuse or read differently: two messages with one ID, a signal past the end of its message, signals sharing bits, a multiplexed signal with no multiplexor, and so on.

## Multiplexing
A multiplexor signal's value chooses which multiplexed signals a frame carries. Set a signal's Multiplexing to Multiplexor, and each signal it chooses to Multiplexed with its Multiplexor value. A multiplexed signal can be a multiplexor itself (extended multiplexing), and choose by value ranges.

## From a frame
A frame's right-click menu, in the Trace or Monitor, defines a message for its ID in a DBC. The Bit View makes signals from the bits dragged across.

## Importing
The Network panel's import button reads:

 - MectriCal CAN networks (`.mcn`).
 - TCM CAN streams (`.csf`), as TMtune saves them. A stream file doesn't hold its CAN ID, so CAN Studio asks for it and whether it's extended.

Either goes into a new DBC or into one that's open.
