---
title: "Getting Started"
weight: 1
params:
    menuPre: '<i class="fa-solid fa-play"></i> '
---

## Installing
Run the CAN Studio installer. It puts CAN Studio in `Program Files\Mectric MSE\CAN Studio` with a Start menu shortcut, and opens `.mcanprj` projects and `.mtrc` logs in CAN Studio.

CAN Studio needs Windows 10 or 11, 64-bit.

## CAN interfaces
CAN Studio uses each maker's own driver, which isn't included: install the ones for your interfaces.

| Interface | Driver |
|---|---|
| PEAK PCAN-USB, PCAN-USB FD and other PCAN interfaces | PEAK's device driver with PCAN-Basic, from peak-system.com |
| Mectric MCAN-FD | PEAK's device driver, as above |
| Kvaser interfaces | Kvaser's drivers (CANlib), from kvaser.com |
| Mectric TCM | None: over Ethernet, from TCM firmware 0.44 |
| Virtual bus | None: built in, for trying things out with no hardware |

CAN Studio starts without any of them, and the Connect window says which driver is missing, with a link to download it.

## The views
The tabs across the top switch between four views, each with panels you can move, dock together and close. View lists every panel, and Layout saves and loads the arrangement as a window layout.

| View | Panels |
|---|---|
| Bus | Workspace, Trace, Monitor, Signals, Bit View, Transmit, Playback |
| Database | Network, Workspace, Properties |
| Plots | Plots, Signal List, Workspace, Bit View |
| Scripts | Scripts, Workspace, Script Output |

## Projects
A project (`.mcanprj`) keeps a session's setup: the channels and their settings, the DBCs, the plot layout, the trace file open, the transmit list and generators, and the scripts. File > New Project starts one. Opening a project connects the channels that were connected when it was saved, if they're plugged in, and opens its trace file. DBCs, plot layouts, trace files and scripts are saved as their own files and the project refers to them, from the project's folder where it can.

A workspace is a project in a folder of its own, with the traces recorded in it: see [Workspaces](workspaces.md). The welcome screen's New Workspace makes one, and Open Workspace opens one.

The welcome screen lists the workspaces, projects, traces and DBCs opened or saved recently, newest first. Double-click one to open it, or right-click it to show it in its folder or take it off the list.

A project never opens with anything sending: the transmit list, generators, replays and scripts are started by hand each time.

## Folders
CAN Studio keeps its files in `Documents\Mectric\CAN Studio`, a folder for each kind (projects, workspaces, logs, databases, plot layouts, window layouts, scripts). File > Options > Folders chooses others.
