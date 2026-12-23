---
title: "Exporting Video"
weight: 9
params:
    menuPre: '<i class="fa-solid fa-file-export"></i> '
---

A [video project](video-projects.md) exports its video as an MP4 with its overlays drawn in, ready to share or post. The export is made from the video's own frames, with each frame's overlays drawn at each log's time for that frame, so the gauges match the picture exactly as they did while playing it. The sound is the video's own, trimmed to the span, and stays in step.

Exporting needs a Data Studio Licence.

## Exporting
Pick File > Export Video..., or Export Video... in the Video window's right-click menu.

| Setting | Description |
|---|---|
| Span | Whole Video, or In to Out, the span between the timeline's In and Out marks. With only one mark set, the span runs from it to the video's end, or from the video's start to it. The length is shown beside them. |
| Size | The video's own size (up to 3840 x 2160), 1920 x 1080 or 1280 x 720, turned around for a portrait video. Sizes bigger than the video are off. |
| Bit Rate | Standard suits most videos, and is about 12 Mbit/s at 1920 x 1080 and 30 frames a second, more for bigger sizes and higher frame rates. High is twice Standard's, for fast moving pictures such as onboard footage on a rough road. Custom takes a rate from 1 to 200 Mbit/s. |
| Sound | Includes the video's sound. Off when the video has none. |
| Overlays | Draws the overlays in. Off, the video is only trimmed to the span. |

Export... asks where to save the file. It starts in the folder used last (the video's own the first time), named after the video with " overlay" added. The video can't be saved over its own file.

The size, bit rate, sound and folder are remembered for the next export.

## While it exports
The progress window shows the frames done, the time left, and whether the PC's graphics card or Windows' software encoder is making the video. The graphics card's encoder is used where there is one, and is much faster. Data Studio keeps working while it exports, and an export carries on with the window minimised.

Cancel, or Escape, stops the export and deletes the part-made file. Closing Data Studio while it exports asks first.

When it's done, Show in Folder opens the folder with the new video selected.

The video is H.264 with AAC sound, at the video's own frame rate, which plays on almost anything. Data Studio uses the encoders that come with Windows, so nothing else needs installing.

## Saving a still frame
File > Save Frame as PNG, also in the Video window's right-click menu, saves the frame shown as a PNG image, with its overlays, at the video's own size up to 3840 x 2160. It's named after the video with the frame's time. It's a quick way to check how the overlays will look in the export, or to share a single moment.
