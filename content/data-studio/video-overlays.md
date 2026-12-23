---
title: "Video Overlays"
weight: 7
params:
    menuPre: '<i class="fa-solid fa-layer-group"></i> '
---

An overlay is a gauge drawn over a [video project's](video-projects.md) video: a gauge design placed on the picture, with its channels and its limits. Overlays scale with the video, and what's on the screen is what's exported, so they're built and checked by playing the video.

## Adding an overlay
 - **Add Overlay** at the top of the Overlays window lists the gauge designs, presets first, then your own.
 - **Right-click the video** and pick a design from Add Overlay. It goes where you clicked.
 - **Drag a design** from the Designs window onto the video. It goes where you drop it.

Then give it its channels in Properties: click a channel's box to pick from the logs' channels, or drag a channel from the Channels window onto the box. With more than one log in the project, the channels are listed under each log's label, so one overlay can show the ECU's engine speed beside the TCM's gear.

A new overlay takes its limits from its channel's range in its log, rounded to tidy steps, unless its design has limits of its own.

## Values on the video
Each channel shows its own log's value at that log's time for the frame shown, so the values match the picture frame by frame. A channel that's smooth between samples is drawn smoothly between them, so a needle moves at the video's frame rate even from a 10 Hz channel. A gear or other enumerated channel changes on the sample.

Where its log doesn't cover the video, an overlay shows dashes, or nothing if Hide Without Data is ticked. A channel its log doesn't have shows "Not in this log" when you rest the pointer on its box.

## Moving and sizing
Click an overlay to select it. Drag it to move it, and drag a corner to size it. An overlay keeps its shape as it's sized, so circles stay round. While you drag, it snaps to the edges and centre of the picture, to the other overlays and to the safe area, the margin shown inside the picture's edge. Hold Alt to drag without snapping.

With an overlay selected, the arrow keys move it a step (Shift for ten), and Escape clears the selection.

An overlay keeps its place relative to its anchor, a corner, an edge or the centre of the picture, and its size relative to the picture. It looks the same whatever size the video is exported at, and on a portrait phone video too.

## The Overlays window
The Overlays window lists every overlay, top first, by its name, or its design's and first channel's names until it has one. Click one to select it here and on the video. The eye hides it and the lock locks it. Drag a row up or down to change which overlays are drawn over which.

Right-click an overlay, in the list or on the video, for:

| Setting | Description |
|---|---|
| Preview (P) | Hides the guides, the safe area and the selection, to see the video as it will export. |
| Add Overlay | Adds an overlay of a design. |
| Arrange | Bring to Front, Bring Forward, Send Backward and Send to Back. |
| Edit Look | Opens the overlay's look in the Design Editor. |
| Lock Overlay | Stops the overlay being moved, sized or deleted. |
| Hide Overlay | Leaves the overlay off the video and the export, keeping it in the project. |
| Copy (Ctrl+C), Paste (Ctrl+V) | Copies an overlay, to paste in this project or another. |
| Duplicate (Ctrl+D) | Adds a copy of the overlay. |
| Delete Overlay (Del) | Removes the overlay, after asking. |

## Properties
With an overlay selected, the Properties window shows its settings.

| Setting | Description |
|---|---|
| Name | The overlay's name in the list. Left empty, it's named after its design and first channel. |
| Design | The design it's drawn from. Picking another keeps its channels and place. |
| Edit Look | Changes how this overlay looks, in the Design Editor. |
| Save as Design... | Keeps this overlay's look as a design of its own, to use again. |
| Reset to Design | Takes the design's look again, undoing changes made with Edit Look. |
| Channels | The channel for each of the design's inputs, such as Value and Secondary, or a strip chart's lines. |
| Low, High | The ends of the overlay's scale. |
| Warning Low, Warning High | Where the design shows its warning colours, such as a tacho's red zone or shift lights. |
| From Channels | Sets round limits that take in the channels' values in this log. |
| Anchor | What the overlay keeps its place from on any size of video: a corner, an edge's middle or the centre. |
| X, Y | Where it is from the anchor, in 1080ths of the video's shorter side. |
| Width, Height | Its size, in the same units. Changing one changes the other, keeping its shape. |
| Locked | Stops it being moved, sized or deleted. |
| Hidden | Leaves it off the video and the export. |
| Hide Without Data | Hides it where its logs don't cover the video, rather than showing dashes. |

## Changing an overlay's look
Each overlay keeps its own copy of its design. Edit Look opens that copy in the Design Editor, so its colours, fonts and layers can be changed for this overlay alone without changing the design or other overlays of it. Save as Design... keeps the changed look in your designs, and Reset to Design goes back to the design's own look. See [Gauge Designs](gauge-designs.md) for the Design Editor.

Because the project keeps each overlay's look, a project opens with the same overlays on another PC, even without your designs.
