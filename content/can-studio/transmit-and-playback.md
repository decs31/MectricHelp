---
title: "Transmit and Playback"
weight: 7
params:
    menuPre: '<i class="fa-solid fa-paper-plane"></i> '
---

## Transmit
The Bus view's Transmit panel is a list of frames to send, which the project saves. Frame adds a frame of its own bytes, and the message picker adds a DBC message, sent from its signals' values. A frame's right-click menu in the Trace or Monitor adds it too. Select a row to edit it beside the list; its On box starts and stops it.

| Trigger | Sends |
|---|---|
| Periodic | Every period, a count of times or until it's stopped |
| Manual | Once each time its Send button or its key is pressed (F1-F7, F10-F12, 0-9, or a letter other than M) |
| On receive | Once each time a frame with an ID is received on its channel, after a delay |

A frame has its ID (standard or extended), length, data, and CAN FD and bit rate switch on an FD channel. A message's are its DBC's, and its signals' values are typed in, in their units or as their value descriptions. Edits to a frame that's sending take effect from its next frame.

 - **Counter**: a field, or a message's signal, counted up with each frame, between a minimum and maximum, by a step.
 - **Checksum**: a field worked out from the other bytes with each frame. The types are the TCM's CAN stream checksums: sum, difference and XOR over 8 or 4 bits, and CRC-8 with its polynomial, seed and final XOR, over chosen bytes, with a modifier.

Bus > Stop All Transmit (F9) stops everything, even while typing. A channel that closes stops its frames.

## Generators
A message's signal can have a generator in place of its value: a value that changes over time while the frame is sent. The generator button beside the signal opens it:

| Kind | |
|---|---|
| Points | Times and values, drawn and dragged in the preview, with straight lines between them (Interpolate) or each held until the next |
| Constant | One value |
| Ramp, Sine, Square, Triangle | Between Low and High over a Period |
| Random | Between Low and High, a new value every so often; the same seed gives the same values each time |
| From a Trace | A signal from the trace shown, decoded by the DBCs, from a start time, with a factor and offset |

Generators run on one clock, so signals stay in step: the Playback panel's Start, Pause and Stop, and Loop to start again after the longest. Stopped, each holds its first value.

## Trace replay
The Playback panel's Trace Replay sends the trace shown (an opened file, or the live trace) back onto the bus at its own timing:

 - From and To pick a part of it, in seconds.
 - Speed from x0.1 to x10, and Loop.
 - IDs replays only some of them: `100-1FF,7E0`, or an ID and mask.
 - Each of the trace's channels goes onto a channel, or is skipped.
 - Skip Tx leaves out the frames the trace's own channels sent.
