---
title: "CAN Studio"
weight: 6
hidden: true
params:
  menuPre: '<i class="fa-solid fa-wave-square"></i> '
---

![CAN Studio](/assets/can-studio/can_studio_bus.png)

CAN Studio is Mectric's PC tool for CAN and CAN FD buses. It watches and records a bus through PEAK and Kvaser interfaces or a Mectric TCM, decodes frames into signals with DBC databases, plots them, sends frames and messages, plays traces and generated signals back onto a bus, and simulates whole nodes with EmC scripts. Everything it does in its window it can also do from the command line.

## What it does
 - Monitors any number of channels at once, classic CAN and CAN FD, with a trace of every frame and a table of every ID.
 - Records to CAN Studio logs, and opens and saves PEAK `.trc`, Vector `.asc`, candump and SavvyCAN traces.
 - Edits DBC databases: nodes, messages, signals, value tables and multiplexing.
 - Plots signals live or from a trace, and shows a frame bit by bit to find unknown signals.
 - Sends frames and DBC messages periodically, by key or in reply to a frame, with counters and checksums.
 - Replays traces at their own timing, and drives signals from ramps, waveforms, points or a recorded signal.
 - Runs EmC scripts against the bus, including scripts written for the TCM.

{{% children sort="auto" depth=2 %}}
