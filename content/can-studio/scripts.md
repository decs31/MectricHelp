---
title: "Scripts"
weight: 8
params:
    menuPre: '<i class="fa-solid fa-code"></i> '
---

CAN Studio runs EmC scripts against the bus: to simulate an ECU, answer requests, translate between buses, or run a test and print what happened. EmC is the C-like language Mectric devices are scripted in, and scripts written for the TCM run in CAN Studio unchanged.

![CAN Studio's Scripts view](/assets/can-studio/can_studio_scripts.png)

## The Scripts view
The Scripts panel has a tab for each script, with the editor: colours, completion as you type, the declaration and description of a name under the mouse, and the compiler's errors marked as you type.

 - **New**, **Open** and **Save** (Ctrl+S) work on `.emc` files. The project keeps the scripts that are open.
 - **Run** (F5) compiles the script and runs it. **Stop** (Shift+F5) stops it.
 - **CAN1** and **CAN2** pick the channels the script's `CAN1` and `CAN2` are. CAN1 is the first connected channel unless one is picked; CAN2 is none. They can be changed while it runs.

The Script Output panel shows what scripts print, with the time and the script's name, and when each started and stopped. Problems lists the shown script's errors and warnings, each going to its line when clicked.

A script hears its channels as a node on the bus would: not the frames this PC sends on them. Several scripts can run at once, each on its own.

A script that hasn't yielded for 2 seconds (`System::Yield`, `System::YieldUntil`) is stopped, and an error such as a division by zero stops it too. Script Output says why.

## Functions
`#include "canstudio.emc"` for the names below.

| Function | |
|---|---|
| `System::Print`, `PrintLine`, `PrintInt`, `PrintFloat`, `PrintFormat` | Print to Script Output |
| `System::NowMs`, `NowUs` | Milliseconds and microseconds since CAN Studio started |
| `System::Yield(ms)` | Sleep |
| `System::YieldUntil(last, ms)` | Sleep to a fixed period: `last = System::YieldUntil(last, 10);` |
| `CAN::Send(node, id, data, length)` | Send a frame: extended for an ID over 0x7FF, CAN FD for more than 8 bytes on an FD channel |
| `CAN::Read(node, id, data, length)` | The latest frame with an ID, or -1 before one has come |
| `CAN::Subscribe(node, match, mask, handler)` | Call `handler(uint id, byte data[], int length)` for each frame whose ID matches, from `CAN::Poll` |
| `CAN::Unsubscribe(node, match, mask)` | |
| `CAN::Poll()` | Call the handlers for the frames received since the last call |
| `Studio::SendFrame(node, id, data, length, flags)` | Send with `FRAME_EXTENDED`, `FRAME_FD` and `FRAME_BRS` |
| `Studio::GetSignal(signal, data, length)` | A DBC signal's value in a frame's data |
| `Studio::SetSignal(signal, data, length, value)` | Put a value into a frame's data |
| `Studio::Transmit(id, on)` | Start or stop the Transmit panel's frames with an ID |
| `Studio::Marker(text)` | A marker in the trace and the recording |

`node` is `CAN1`, `CAN2`, or `CAN_BOTH` to subscribe on both. `ID_EXACT` is the mask that matches one ID only.

## DBC names
Each open DBC gives scripts a file of names to include, named for the DBC: `#include "Vehicle.emc"` for `Vehicle.dbc`. For each message it has `MSG_<message>` (its ID), `MSG_<message>_LENGTH` and `MSG_<message>_FLAGS`, and for each signal `SIG_<message>_<signal>`, for `Studio::GetSignal` and `SetSignal`. It's made again whenever the DBC changes.

```cpp
#include "canstudio.emc"
#include "Vehicle.emc"

byte data[MSG_Engine_LENGTH];
float rpm = 800.0;

void OnGear(uint id, byte frame[], int length) {
    System::Print("Gear ");
    System::PrintInt(frame[0]);
    System::PrintLine("");
}

CAN::Subscribe(CAN1, MSG_Gear, ID_EXACT, OnGear);

uint last = System::NowMs();
while (true) {
    CAN::Poll();
    rpm = rpm + 10.0;
    if (rpm > 7000.0) {
        rpm = 800.0;
    }
    Studio::SetSignal(SIG_Engine_Speed, data, MSG_Engine_LENGTH, rpm);
    Studio::SendFrame(CAN1, MSG_Engine, data, MSG_Engine_LENGTH, MSG_Engine_FLAGS);
    last = System::YieldUntil(last, 10);
}
```

## Simulate Node
Right-click a node in the Database view's Network panel and choose Simulate Node for a script that stands in for it: it sends the node's messages at their cycle times from their signals' start values, and calls a handler for each message the node receives. Change it from there.

## TCM scripts
A script that includes the TCM's `tm16.emc` or `mtc.emc` is a TCM script: it can call what the TCM's scripts can, and nothing of CAN Studio's own. Its CAN functions work on the bus as on the TCM. What it sets with `Runtime::`, `Torque::` and `Output::` is kept and read back, and listed in Script Output's Values tab. `CAN::SetupNode` does nothing, as the channel's settings are CAN Studio's.
