---
title: "Gauge Designs"
weight: 8
params:
    menuPre: '<i class="fa-solid fa-palette"></i> '
---

A gauge design is what a [video overlay](video-overlays.md) looks like: a canvas with layers drawn on it in order, such as a backing, an arc, ticks, a needle and the value as text. Designs of the common gauges come with Data Studio, so most overlays start from one of those with its colours changed. Designs of your own can be anything from a single number to a full dash.

Your designs are kept as `.mgd` files in `Documents\Mectric\Data Studio\Gauges`.

## Presets
These come with Data Studio. Each is drawn in plain colours on a dark see-through backing, so it reads well over any video. A preset has no limits of its own: placed on the video, it takes its channel's range in the log.

| Preset | Description |
|---|---|
| Dial, Bar, Numeric, Target, Strip Chart, List | The Gauges window's six, looking as they do there. |
| Round Tacho | A round tacho with labels in thousands and a red zone above Warning High. |
| Speedometer | A round speedometer. |
| Sweep | A small sweep gauge, for a temperature or a pressure. |
| Arc Tacho | An open arc with the value in its middle and shift lights above it. |
| Digital | A large value with its units, such as road speed. |
| Gear | A gear indicator. |
| Horizontal Bar, Vertical Bar | A bar with its label and value. |
| Throttle and Brake | Twin bars for the throttle and brake. |
| Shift Lights | A strip of lights that light one by one as the value goes from Warning Low to Warning High. |
| Trace | A strip chart of one channel. |
| Traces | A strip chart of several channels, with a legend. |

A preset can't be changed, renamed or deleted. Duplicate one, or save a changed overlay's look with Save as Design..., to make a design of your own from it.

## The Designs window
View > Designs shows a thumbnail of each design: the presets, then My Designs. Filter... finds one by name. Drag a design onto the video to add an overlay of it, and double-click one to open it in the Design Editor.

| Setting | Description |
|---|---|
| New Design | Makes a design with a backing, its input's label and its value, to build on, and opens it in the Design Editor. |
| Edit (Enter) | Opens the selected design in the Design Editor. |
| Duplicate | Copies the design under a new name. |
| Rename (F2) | Renames one of your designs. |
| Delete (Del) | Deletes one of your designs, after asking. Overlays made from it keep their look. |
| Import... | Adds `.mgd` files to your designs. One whose name is taken gets a number added. |
| Export... | Saves a copy of the design as a `.mgd` file, to send to someone else. |

The same commands, with Add Overlay, are in each design's right-click menu.

## The Design Editor
The Design Editor (View > Design Editor) changes a design or one overlay's look. It opens with a design from the Designs window, or with Edit Look on an overlay. Editing an overlay's look, it follows the overlay selected on the video.

Its top row has the design's name with Save, Save As... and Revert. A preset's Save is off: Save As... makes your own copy. Editing an overlay's look, the top row has Save as Design... and Reset to Design instead, and the changes belong to the project. Undo and Redo (Ctrl+Z, Ctrl+Y) are beside them.

Saving a design doesn't change the overlays already made from it: each keeps its own look until Reset to Design takes the saved one.

Under it:
 - **Test Value** moves the design's first input from Low to High, so the needle, bars and colours can be checked across the scale. The play button beside it sweeps it up and down.
 - **Background** draws Checks, Dark, Bright or Video behind the preview. Video shows the frame under the overlay being edited, to choose colours that read well over the picture.

On the left is the layer list, top first, with the selected layer's settings under it. The preview fills the rest.

### Layers
Add Layer adds a layer of a kind over the selected one. The buttons beside it Duplicate (Ctrl+D), Bring Forward, Send Backward and Delete (Del) the selected layer, and its right-click menu also has Hide, Bring to Front and Send to Back. The eye beside each layer hides it, and dragging a row up or down changes the order the layers are drawn in.

Click a layer in the preview to select it. Drag it to move it, and drag a corner to size it, holding Shift to keep its shape. Layers snap to the canvas and to each other while you drag: hold Alt to drag without snapping.

The Design row at the top of the list holds the design's own settings:

| Setting | Description |
|---|---|
| Width, Height | The canvas's size in design units, which sets the overlay's shape. |
| Inputs | The design's inputs, each given a channel on the video. Most designs have a Value and a Secondary (a target or a second needle). A strip chart or list can have up to 8. |
| Own Limits | Limits an overlay of this design starts with: Low, Warning Low, Warning High and High. Without them, an overlay takes its channel's range in its log. |

Every layer has a Name, its Place on the canvas (X, Y, Width and Height), an Opacity and Hidden, and most have the Input they follow. A list or a trace can follow Every Input.

| Layer | Description |
|---|---|
| Shape | A rectangle with rounded corners, a circle, an ellipse, or a ring with its own start, sweep and thickness, with a fill, a border and its width. |
| Arc | A band around a circle, from Start for a Sweep in degrees. It either fills between two places on the scale (such as Low to the value, or Warning High to High for a red zone) or is a fixed track, with round or square ends. |
| Ticks | Major and minor ticks along an arc or a line, with their lengths, widths and colours, and labels with a font, decimals and Divide By (1000 for RPM in thousands). |
| Needle | A line, a tapered needle or a triangle that follows the value along an arc, with a tail and a cap over its pivot. |
| Bar | A bar across or up, filling between two places on the scale, solid or in segments. With Segment Colours, each lit segment takes the colour for its place on the scale, for shift lights. |
| Text | Fixed text, or the input's value, label, units or limits, with a font, size, alignment and decimals. It can read upwards. |
| Trace | A strip chart of the seconds up to the time shown, with a line width, a fill under the line, a grid, the values down its left, and a legend. Its range can follow the values in view. |
| Marker | A triangle or dot at a value along an arc or a line, such as a target. |
| List | The inputs' labels and values in rows, with their units. |
| Image | A PNG, such as a logo, kept in the design so it goes wherever the design does. Up to 4 MB. |

The places on a scale that arcs and bars fill between are Low, Warning Low, Warning High, High, Value, Zero and Secondary.

### Colours
Click a colour to change it. Every colour has an opacity, so a backing can be see-through. In the colour's menu:
 - **Channel's Colour** uses the colour of the channel the layer follows, as the plots show it, so a trace's lines and a list's values match the plots.
 - **Below Warning Low** and **Above Warning High** give the layer another colour past a warning limit, so a value can turn red, or shift lights can change colour in steps.

### Fonts
Text uses the fonts Data Studio comes with, Regular, Bold, Italic and Bold Italic, so a design looks the same on every PC and in every export.
