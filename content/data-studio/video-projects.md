---
title: "Video Projects"
weight: 6
params:
    menuPre: '<i class="fa-solid fa-film"></i> '
---

A video project is one video, the logs that drive its overlays, and the overlays themselves. It has a workspace of its own for placing gauges over the video and exporting the video with them drawn in. A project can take more than one log, such as an ECU's and a TCM's, each synced to the video on its own, and one overlay can show channels from both.

Opening and playing a project is free, with its overlays drawn. Making, changing and saving a project, its overlays and gauge designs need a Data Studio Licence. Auto Sync and exporting need it too.

## Starting a project
 - **New Video Project** on the welcome screen or in the File menu asks for the video. Add the logs once it's open.
 - **Open Video Project** opens a saved project (`.mvp`). Dropping a project file on the window opens it too, and the welcome screen's recent list shows projects beside logs, each with its own icon.
 - **From a log:** with a log open and its video synced, right-click the Video window and pick New Video Project. The project starts with that video, that log and their sync.

A video recorded in HEVC (H.265), as many phones and action cameras record, needs Microsoft's HEVC Video Extensions from the Microsoft Store before Windows, and so Data Studio, can play it.

One log or one project is open at a time. Opening a project closes the open log, asking to save its layout first, and opening a log closes the project, asking to save it first.

## The workspace
The project's windows are in the View menu. They first open with the Video window in the middle, Overlays and Channels on the left, Properties on the right and the Timeline along the bottom. Designs and the Design Editor dock in with them. The project's window layout is kept apart from the one used for logs, so each comes back as you left it.

| Window | Description |
|---|---|
| Video | The video with its overlays, played with the Timeline's controls or its own. Right-click it for the overlay commands, Replace Video..., Show Video Time, Export Video... and Save Frame as PNG. |
| Overlays | Every overlay, top first. See [Video Overlays](video-overlays.md). |
| Channels | Each log's channels, under its label, to drag onto an overlay. Filter... finds a channel by name. |
| Properties | The selected overlay's settings. With nothing selected, the project's video and logs. |
| Timeline | The video's length, with the playhead, the In and Out marks, and a lane for each log. |
| Designs | The gauge designs, to drag onto the video. See [Gauge Designs](gauge-designs.md). |
| Design Editor | Changes a design, or one overlay's look. |

Preview (P), in the View menu and the Video window's menu, hides the guides, the safe area and the selection, to show the video as it will export.

## Logs
Add a log with File > Add Log..., Add Log... in Properties, or by dropping a log file on the window. Any log Data Studio opens can be added, with the same decode options as opening it. Each is read in the background, showing "Reading..." until it's ready.

With no overlay selected, Properties shows the video (its file, size, frame rate and length, with Replace Video...) and each log:

| Setting | Description |
|---|---|
| Label | Shown before the log's channels' names. It starts as the file's name: rename it "ECU" or "TCM" to tell the logs apart. |
| File | The log file. Rest the pointer on it to see where it is. |
| Span | The log's start and end times. Rest the pointer on it to see where they fall in the video. |
| Locate... | Shown when the file can't be found: points the project at where it is now. |
| Replace... | Uses another file for this log. Its overlays keep their channels, found by name in the new file, so a layout of overlays can be reused on the next run's log. |
| Remove | Takes the log out of the project. If overlays show its channels, it asks first. |

## Syncing logs to the video
The video is the clock: the playhead moves through the video, and each log follows at its own time for the frame shown. Each log has its own sync, shown in its lane as the log time at the video's start.

A log that was already synced to this video in a log's own Video window starts with that sync. Any other log starts with its start at the playhead, so move the playhead to where the log starts before adding it.

To sync a log:
 - **Drag its lane** along the timeline until what the overlays show lines up with the picture. The time moves as you drag.
 - **Sync Here:** right-click a point of the lane, such as the start of a launch in its trace, and that moment goes on the frame shown.
 - **Start at the Playhead:** from the same menu, puts the log's start on the frame shown.
 - **Nudge it** a frame at a time with the arrows beside its time (Ctrl for ten frames), or click the time to type it.
 - **Auto Sync...:** from the same menu, matches the engine heard on the video against an engine speed channel. Pick the channel under Match engine sound to, then Find. It shows the offset found, and the camera's clock drift if it has any, and Apply uses them. It needs the video's sound and at least 30 seconds of it.

The overlays update as a log moves, so the easiest check is by eye: step through a moment with a clear event, such as a gear change, and see that the gauges change on the frame the picture does.

The project keeps its own syncs. A sync made for a log in its own Video window isn't changed by the project.

## The timeline
| Control | Description |
|---|---|
| Play / Pause (Space) | Plays the video with its sound. |
| Previous and next frame (Left, Right) | Steps a frame. Hold Ctrl for ten. |
| In (I), Out (O) | Marks the playhead as the start or end of the span to export. Outside them the timeline is shaded. Drag a mark along the ruler to move it. |
| Clear (the cross after Out) | Clears In and Out, to export the whole video. |
| Fit (the button after it) | Shows the whole video. |

Click or drag along the ruler to move the playhead. The mouse wheel zooms in and out around the pointer, and Shift with the wheel scrolls along.

Under the ruler, each log has a lane showing one of its channels where the log covers the video, with its label and sync at the left. The button under its time picks the channel the lane shows. It starts as the log's engine speed, or its first channel. A log that starts or ends out of view says when, with an arrow towards it.

## Saving
File > Save Project (Ctrl+S) saves the project as a `.mvp` file, offered beside the video and named after it the first time. A changed project shows `*` after its name, and closing one asks to save it. Edit > Undo and Redo (Ctrl+Z, Ctrl+Y) step back through changes to the overlays, the logs and their syncs.

The project keeps where its video and logs are. Files in the project's folder, or in folders under it, are kept relative to it, so the folder can be moved or copied to another PC whole. A file that isn't where the project says is looked for beside the project by name. One still missing shows as not found, with Locate..., and the rest of the project opens.

The overlays are saved in the project with their looks, so a project sent to someone else draws the same overlays without their gauge designs.
