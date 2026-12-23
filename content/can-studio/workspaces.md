---
title: "Workspaces"
weight: 4
params:
    menuPre: '<i class="fa-solid fa-folder-open"></i> '
---

A workspace is a folder that keeps a project together with the traces recorded with it, and its DBCs, plot layouts and scripts. Recordings made in a workspace go into its `Traces` folder, and the Workspace panel shows them with the rest of the folder, telling when each started, how long it runs, its channels and its note. A dyno day or a test session stays in one place, and the folder can be moved, copied or sent to another PC whole.

## Making a workspace
File > New Workspace, or New Workspace on the welcome screen, asks for:

| Setting | Description |
|---|---|
| Name | The workspace's name, which is also its folder's name. |
| Location | Where its folder goes. It starts in the workspaces folder (File > Options > Folders). |
| Project | The open project, with its channels, DBCs, plot layout, transmit list and scripts, or an empty one. |
| Copy the project's files in | Copies the open project's DBCs, plot layout and scripts into the workspace, so its folder has all it needs. Unticked, the workspace uses them where they are. |
| Copy traces | Starting from another workspace, copies its traces in too, in the background. |

Create makes the folder with a `Traces` folder inside, and saves the project into it as `<Name>.mcanprj`. Files copied in go into `Databases`, `Layouts` and `Scripts`.

File > Open Workspace, or Open Workspace on the welcome screen, opens a workspace's folder. The welcome screen also lists recent workspaces with the projects, under their folder's name. Double-clicking a workspace's `.mcanprj` in Explorer opens it too.

With a workspace open, the title bar shows its name, and File has Save Workspace, Save Workspace As and Close Workspace in place of the project commands. Save Workspace As makes a new workspace from this one, with Copy Traces to bring its traces along.

The trace shown is remembered for each Windows user rather than saved in the project, so showing another trace isn't a change to save, and the workspace opens again on the trace that was shown last.

## Recording into a workspace
With a workspace open, Bus > Start Recording (F8) records into its `Traces` folder, with each log named for the time it starts. Recording Settings shows where recordings go. With no workspace open, they go to the logs folder as before.

## The Workspace panel
The Workspace panel is in every view: on the left of the Bus view, a tab beside Network in the Database view and beside the Signal List in the Plots view, and on the left of the Scripts view. It shows the workspace's folder as a tree, like the file explorer in a code editor, with folders first and names in order (`run 2` before `run 10`):

 - **Traces**: every trace in `Traces` and the folders in it. The trace shown is highlighted, and a trace being recorded is red.
 - **Databases**, **Layouts** and **Scripts**: the workspace's own DBCs, plot layouts and scripts. The project's files from elsewhere are listed here too, with a link mark, or a warning mark if they aren't there any more. The plot layout in use is highlighted. A file the project doesn't use is dimmed: Add to Project, in a DBC's right-click menu, adds it.

Rest the pointer on a trace to see when it started, how long it runs, its channels, its size and its note. A trace with a note has a note mark at the right. Rest it on any other file to see where it is.

Double-click a file, or select it and press Enter, to open it: a trace in the trace view, a DBC in the Database view, a plot layout as Layout > Open does and a script in the Scripts view. A trace opened from the Plots view's panel stays in the Plots view, keeping the plot layout and the Signal List's choices.

The arrow keys move through the tree, and Left and Right close and open folders. The buttons above it are Add Traces, New Folder, Collapse All, which closes every folder, and Refresh, which reads the folder again. Type in Filter to show only the files whose names or notes match, in their folders.

The tree keeps up with the folder: a trace copied in, renamed or deleted in Explorer shows within a second or so. Only the start and end of each trace are read, so a workspace with hundreds of traces is listed quickly. A trace that doesn't say when it started shows when it was last written instead. A file OneDrive keeps only in the cloud says so, and isn't downloaded until it's opened. Files in `Traces` that aren't traces are dimmed.

## Managing traces
| Action | How |
|---|---|
| Add traces | Add Traces copies traces from elsewhere into the selected folder, leaving the originals where they are. Traces dropped on the panel are copied in too, into the folder under the pointer. DBCs, plot layouts and scripts dropped on it go into their own folders. |
| New folder | New Folder makes a folder in the selected one, ready to name. |
| Rename | Press F2, or choose Rename in the right-click menu. The extension stays as it was. |
| Move | Drag a trace or folder onto a folder in `Traces`, or onto `Traces`. |
| Delete | Press Delete, or choose Delete in the right-click menu, to move it to the Recycle Bin. |

A trace's note goes with it when it's renamed, moved, copied in or deleted, and an open trace stays open under its new name. The trace being recorded can't be renamed, moved or deleted.

## Notes
Note, in a trace's right-click menu, keeps a note with the trace: the conditions, what changed, what to look at. A trace with a note has a note mark, and the note shows when the pointer rests on the trace. The note is saved in a `.notes` file beside the trace, so it goes with the trace wherever the folder goes.

## Moving and sending a workspace
A workspace refers to the files in its folder by their place in the folder, so the folder can be moved, renamed, copied to another PC or zipped and sent, and it opens wherever it is.

Before sending one, look in the Workspace panel for files with a link mark: they're outside the folder, so they won't go with it. Copy into Workspace, in their right-click menu, copies one in and points the project at the copy.
