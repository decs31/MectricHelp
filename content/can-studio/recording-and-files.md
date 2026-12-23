---
title: "Recording and Trace Files"
weight: 4
params:
    menuPre: '<i class="fa-solid fa-circle-dot"></i> '
---

## Recording
Bus > Start Recording (F8) records every open channel to a CAN Studio log, until Stop Recording (F8). Recording keeps every frame, however many the trace keeps. The status bar shows the frames recorded and the time.

 - **Pause Recording** leaves frames out until it's resumed.
 - **Insert Marker** (M) puts a marker in the log and the trace: "Marker 1", "Marker 2" and so on.
 - **Recording Settings** chooses what's recorded (received and sent frames, error frames, every ID or a filter) and starts a new file every so many minutes or megabytes. Logs are named for the time they start. With a workspace open they go into its `Traces` folder (see [Workspaces](workspaces.md)), and otherwise into the logs folder (File > Options > Folders).

A CAN Studio log is an `.mtrc` file, which opens in CAN Studio when it's double-clicked. Inside it's CSV text, one frame a row, with the channels and start time in its first lines. Its numbers always use `.` for decimals, whatever Windows' regional settings.

## Opening traces
File > Open Trace opens a trace in place of the live frames, to look through, decode, plot or replay. Drop a file on the window to open it too. The Trace's own File menu, at the left of its toolbar, has the same commands as the main File menu: Open Trace, Open Recent Trace (the last ten traces opened or saved), Save Trace As and Close Trace. CAN Studio reads:

| Format | From |
|---|---|
| `.mtrc` | CAN Studio's logs |
| `.csv` | SavvyCAN's CSV, and logs from earlier versions of CAN Studio |
| `.trc` | PEAK PCAN-View and PCAN-Explorer, versions 1.0 to 2.1, CAN FD included |
| `.asc` | Vector CANoe and CANalyzer |
| `.log` | Linux candump |

The format is told from the file's contents. Close Trace goes back to the live frames, as does the Trace's toolbar button that clears it while live.

A project remembers the trace open when it's saved and opens it again with the project. Opening a different trace, or closing it, counts as a change to a saved project.

## Saving traces
File > Save Trace As saves the trace shown as a CAN Studio log (`.mtrc`), PEAK `.trc` 2.1, Vector `.asc` or SavvyCAN CSV, by the type chosen. Frames carry on arriving while it saves.
