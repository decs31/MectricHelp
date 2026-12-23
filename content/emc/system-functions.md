---
title: "System Functions"
weight: 3
---

This is a reference for every native function callable from an EmC script running on the MVIC, including:
 - General-purpose functions under `System::` for debugging and time management.
 - MVIC functions under `Runtime::`, `Device::` and `CAN::` for reading live device state, talking to the CAN buses and identifying the device.

---

## Quick Reference

### Strings & Debugging (`System::`)

| Function | Signature | Purpose |
|---|---|---|
| [System::Print](#systemprint) | void Print(string str) | Debug-print a string, no newline |
| [System::PrintLine](#systemprintline) | void PrintLine(string str) | Debug-print a string plus newline |
| [System::PrintInt](#systemprintint) | void PrintInt(int i) | Debug-print an integer |
| [System::PrintFloat](#systemprintfloat) | void PrintFloat(float f) | Debug-print a float |
| [System::PrintFormat](#systemprintformat) | void PrintFormat(string str, float f) | Debug-print a format string with one float |
| [System::PrintBuffer](#systemprintbuffer) | void PrintBuffer(byte buf[], int capacity) | Debug-print a byte buffer's null-terminated content |
| [System::StrLength](#systemstrlength) | int StrLength(byte buf[], int capacity) | Length of a buffer's content up to its null terminator |
| [System::StrCopy](#systemstrcopy) | void StrCopy(byte dest[], int destCapacity, string src) | Copy a string constant into a buffer, truncating to fit |
| [System::StrAppend](#systemstrappend) | void StrAppend(byte dest[], int destCapacity, string src) | Append a string constant onto a buffer's content, truncating to fit |
| [System::IntToStr](#systeminttostr) | void IntToStr(byte dest[], int destCapacity, int value) | Format an integer as decimal text into a buffer |
| [System::StrEquals](#systemstrequals) | bool StrEquals(byte a[], int capacityA, byte b[], int capacityB) | Compare two buffers' null-terminated contents |

### Time
| Function | Signature | Purpose |
|---|---|---|
| [System::NowMs](#systemnowms) | uint NowMs() | Device uptime in milliseconds (wraps every ~49.7 days) |
| [System::NowUs](#systemnowus) | uint NowUs() | Device uptime in microseconds (wraps every ~71.58 min) |

### Script Yielding
| Function | Signature | Purpose |
|---|---|---|
| [System::Yield](#systemyield) | void Yield(uint t) | Pause the script for t milliseconds |
| [System::YieldUntil](#systemyielduntil) | uint YieldUntil(uint lastTime, uint delay) | Fixed-period pause that returns the updated lastTime for the next call |

### Runtime Channels (`Runtime::`)

| Function | Signature | Purpose |
|---|---|---|
| [Runtime::Read](#runtimeread) | int Read(uint id) | Read a live channel value as an integer with the decimal point removed (123.4 reads as 1234) |
| [Runtime::ReadReal](#runtimereadreal) | float ReadReal(uint id) | Read a live channel value as a float in real units |
| [Runtime::Write](#runtimewrite) | bool Write(uint id, int value) | Write a writeable channel value as an integer with the decimal point removed |
| [Runtime::WriteReal](#runtimewritereal) | bool WriteReal(uint id, float value) | Write a writeable channel value as a float in real units |

### CAN Bus (`CAN::`)

| Function | Signature | Purpose |
|---|---|---|
| [CAN::SetupNode](#cansetupnode) | bool SetupNode(uint node, bool enable, uint bitrateSelect, bool termination, bool listenOnly) | Enable/disable a CAN node and set its bitrate, termination and listen-only mode |
| [CAN::Send](#cansend) | void Send(uint node, uint id, byte buffer[], int length) | Send a raw frame on CAN 1 or CAN 2 |
| [CAN::Read](#canread) | int Read(uint node, uint id, byte buffer[], int length) | Poll the latest received frame for a node/id pair |
| [CAN::Subscribe](#cansubscribe) | void Subscribe(uint node, uint idMatch, uint idMask, func(uint id, byte data[], int length) handler) | Register a callback for received frames matching an id/mask |
| [CAN::Unsubscribe](#canunsubscribe) | void Unsubscribe(uint node, uint idMatch, uint idMask) | Cancel a subscription registered with the same node/match/mask |
| [CAN::Poll](#canpoll) | int Poll() | Fire the handlers for any frames received since the last call |

### Device Information (`Device::`)

| Function | Signature | Purpose |
|---|---|---|
| [Device::ReadSerialNumber](#devicereadserialnumber) | uint ReadSerialNumber() | Read the device's serial number |
| [Device::ReadVendorKey](#devicereadvendorkey) | uint ReadVendorKey(int keyId) | Read one of two vendor keys (keyId 1 or 2), typically used to lock a script to a specific device |

---

## Calling Convention

Every native function is called through its namespace.

```cpp
float rpm = Runtime::ReadReal(RT_ENGSPD);
CAN::Poll();
System::Yield(10);
```

Calling a native bare (`Yield(10);`, `Poll();`) or through the wrong namespace (`System::Runtime::Read(1);`) fails to compile. Function names are case-sensitive and must match the names in this manual exactly.

A callback handler passed to `CAN::Subscribe` (a `func`-typed parameter) is the one exception: it's a bare script function name, not called through any namespace - see [CAN Receive Callbacks](#can-receive-callbacks).

Runtime ids (the `uint id` arguments to the `Runtime::` functions) are plain numbers assigned by the device's `.mdef`. Rather than hard-coding them, `#include "mvic.emc"` and use the `RT_` names it defines - see [Included Device Definition Files](#included-device-definition-files).

Every `CAN::` function takes a `node` as its first argument, zero indexed: `0` is **CAN 1** and `1` is **CAN 2**. `CAN::Subscribe` and `CAN::Unsubscribe` also accept `2` for both buses; everywhere else `2` is rejected. The include file provides `CAN1`, `CAN2` and `CAN_BOTH` for these.

---

## Included Device Definition Files

Device header file(s) ship alongside the compiler, so a script can refer to channels, buses, bitrates, etc by name instead of by number. Include it at the top of the script:

```cpp
#include "mvic.emc"
```

The file name is the device's name in lower case: `mvic.emc` for the MVIC. The compiler already knows where the shipped headers live, so the plain file name works wherever the script itself is saved. Including the same file more than once (e.g. from two of your own include files) is harmless.


| Group | Names | Meaning |
|---|---|---|
| CAN buses | `CAN1`, `CAN2`, `CAN_BOTH` | The `node` argument of the `CAN::` functions (`0`, `1`, `2`) |
| CAN Bitrates | `CAN_BITRATE_125KBITS`, `CAN_BITRATE_250KBITS`, `CAN_BITRATE_500KBITS`, `CAN_BITRATE_1MBITS`, `CAN_BITRATE_CUSTOM` | The `bitrateSelect` argument of `CAN::SetupNode` |
| Runtime Channels | `RT_ENGSPD`, `RT_BATTVOLTS`, `RT_USERCH1`, ... | The Runtime ID of every channel, for the `Runtime::` functions |

A runtime channel's name is `RT_` followed by its abbreviation in upper case (the "Engine Speed" channel becomes `RT_ENGSPD`). Each define carries the channel's full label as a trailing comment, so the quickest way to find a channel is to open the header and search for the channel name.

You are free to define your own constants too.

```cpp
#include "mvic.emc"

#define FAN_ON_TEMP 95.0

float rpm = Runtime::ReadReal(RT_ENGSPD);
CAN::SetupNode(CAN2, true, CAN_BITRATE_500KBITS, true, false);
bool fanOn = Runtime::ReadReal(RT_ENGTEMP) > FAN_ON_TEMP;
```

The header only provides names - it doesn't change what any function does. A channel that isn't writeable still refuses `Runtime::Write` whether it's addressed by `RT_` name or by number.

>[!INFO]
>`#define` is used in preference to `const uint` declarations because unused defines have no effect on the compiled output. If you create 100 variable declarations (`const` or not), you will add 100 variables to the compiled script binary, that must also take up space on the stack when running.

---

## String/Debug Output

`Print`, `PrintLine`, `PrintInt`, `PrintFloat`, `PrintFormat` and `PrintBuffer` all write to the same destination: a debug message sent over USB to MVICal's **Debug Output** panel, rate-limited so a busy loop can't flood it. None of them do anything unless *all* of the following are true:
- MVICal is connected to the device and has debug output active, AND
- The specific script has its "Debug" option enabled in its configuration.

>[!IMPORTANT]
>Always disable debug when it's no longer required.

```cpp
System::Print("state=");
System::PrintInt(state);
System::PrintLine(" (idle)");
System::PrintFormat("battery: %f V\n", batteryVolts);
```

`str` in `Print`/`PrintLine`/`PrintFormat` must be a `string` - a compile-time string constant, not a `byte[]` buffer. Use `PrintBuffer` for buffer content instead (see [String Buffers](#string-buffers)).

#### System::Print
```cpp
void System::Print(string str)
```
Prints a string literal with no newline.
```cpp
System::Print("hello");
```

#### System::PrintLine
```cpp
void System::PrintLine(string str)
```
Prints a string literal followed by a newline. Use it for the last piece of a line built up from several `Print`/`PrintInt` calls. `PrintLine("")` prints just the newline.
```cpp
System::PrintLine("hello");
System::PrintLine("");
```

#### System::PrintInt
```cpp
void System::PrintInt(int i)
```
Prints `i` as a single integer value.

```cpp
int i = 100;
System::PrintInt(i); // 100
```

#### System::PrintFloat
```cpp
void System::PrintFloat(float f)
```
Prints `f` as a decimal float (`%f` format).
```cpp
float f = 123.4;
System::PrintFloat(f); // 123.4
```

#### System::PrintFormat
```cpp
void System::PrintFormat(string str, float f)
```
Prints `str` as a `printf`-style format string with `f` as its one and only argument, so only a single `%f`-style specifier makes sense. Anything else in the string that consumes an argument is undefined, the same way a mismatched `printf` format is in C.
```cpp
System::PrintFormat("The value is %f", 123.4); // The value is 123.4
```

#### System::PrintBuffer

```cpp
void System::PrintBuffer(byte buf[], int capacity)
```
Prints `buf`'s contents up to its null terminator, or up to `capacity` bytes, whichever comes first.
See [String Buffers](#string-buffers).

---

### String Buffers

`string` constants are immutable and can't be built or modified at runtime - for text a script assembles itself (formatting a value, building a label from CAN data, etc.) it needs a `byte[]` buffer instead, plus the five string natives that operate on it. All five are C `snprintf`-style: every one takes an explicit capacity and truncates rather than overflowing.

```cpp
byte msg[32];
System::StrCopy(msg, 32, "state=");

byte num[16];
System::IntToStr(num, 16, 42);

// StrAppend's source is a string constant only - buffer-to-buffer append isn't supported
System::StrAppend(msg, 32, "42");

System::PrintBuffer(msg, 32);   // msg is byte[] - use PrintBuffer, not Print/PrintLine
```

Two easy mistakes to make:
 - `StrCopy`/`StrAppend`'s source (`src`) is always a `string` **constant**, never another `byte[]` buffer. There's no buffer-to-buffer append.
 - A `byte[]` buffer can never be passed where a `string` parameter is expected. A freshly declared buffer is zero-filled, so `StrLength` on one that's never been written returns `0`.

#### System::StrLength
```cpp
int System::StrLength(byte buf[], int capacity)
```
Scans up to `capacity` bytes for a `\0` and returns how many bytes precede it: `0` if `buf` starts with `\0`, `capacity` if no terminator is found.

#### System::StrCopy
```cpp
void System::StrCopy(byte dest[], int destCapacity, string src)
```
Copies `src` into `dest`, truncating and null-terminating to fit within `destCapacity`.

#### System::StrAppend
```cpp
void System::StrAppend(byte dest[], int destCapacity, string src)
```
Appends `src` onto `dest`'s existing null-terminated content, truncating and null-terminating to fit within `destCapacity`.

#### System::IntToStr
```cpp
void System::IntToStr(byte dest[], int destCapacity, int value)
```
Formats `value` as decimal text into `dest`, truncating and null-terminating to fit within `destCapacity`.

#### System::StrEquals
```cpp
bool System::StrEquals(byte a[], int capacityA, byte b[], int capacityB)
```
Returns `true` if `a` and `b`'s null-terminated contents are identical, each scanned up to its own capacity.

---

## Timing
```cpp
uint nowMs = System::NowMs();
uint nowUs = System::NowUs();
```
`NowMs`/`NowUs` read the device's uptime, but with different wrap periods.

>[!TIP]
>Write comparisons the wraparound-safe way (unsigned subtraction) rather than assuming `now` only ever increases:
>`(now - start) >= threshold`

#### System::NowMs
```cpp
uint System::NowMs()
```
Uptime in milliseconds. Wraps every ~49.7 days (2^32 milliseconds), which makes it the safer default for a script tracking longer-running state (e.g. time since ignition-on).

#### System::NowUs
```cpp
uint System::NowUs()
```
Uptime in microseconds. Wraps every ~71.58 minutes (2^32 microseconds).
Because the two clocks wrap at different points, `NowMs()` and `NowUs() / 1000` only agree with each other for the first ~71.58 minutes after boot - once `NowUs` has wrapped, `NowMs` keeps counting while `NowUs` has reset near zero, so don't rely on them staying numerically related.

#### System::Yield
```cpp
void System::Yield(uint t)
```
Pauses the calling script for `t` milliseconds, letting other threads (and the rest of the script scheduler) run. This is the standard way to pace a script's own loop instead of spinning:

```cpp
while (1) {
    // ... do work ...
    System::Yield(20);   // ~50 Hz loop
}
```

#### System::YieldUntil
```cpp
uint System::YieldUntil(uint lastTime, uint delay)
```
A fixed-period yield: sleeps until `lastTime + delay`, then returns the new `lastTime` (`lastTime + delay`) for the caller to feed back in on the next iteration. Unlike `Yield`, which always sleeps for a fixed duration from *now*, this keeps a loop's period accurate even if the loop body's own work takes a variable amount of time each iteration:

```cpp
uint lastWake = System::NowMs();
for (;;) {
    // ... do work ...
    lastWake = System::YieldUntil(lastWake, 20);   // 20 ms period, not 20 ms + work time
}
```
The function takes and returns `lastTime` explicitly rather than updating it in place (EmC has no reference parameters) - always reassign the return value back onto the variable you pass in, or the period will drift.

---

## Runtime Channels

Runtime channels are the live values used throughout the MVIC (engine speed, values received on CAN, user channels, user functions and so on). Each is identified by its Runtime ID, available by name as `RT_...` from the device's [include file](#included-device-definition-files).

>[!TIP]
>See the [Runtimes](../mvic/runtimes.md) reference document for a list of all runtime channels, their `#define` names, factors, decimals etc.

Channels come in two flavours from a script's point of view:
 - `Read`/`Write` work in the channel's integer representation: the real value with its decimal point removed, so a channel displayed as `123.4` (one decimal place) reads as `1234`, and writing `1234` sets it to `123.4`. A channel with no decimal places reads and writes as-is.
 - `ReadReal`/`WriteReal` work in floating point units (`123.4`) and are the simpler choice unless you specifically want integer maths. The MVIC has a hardware FPU, so floating point operations are fast.

Reads of an ID that doesn't resolve to anything return `0`. Writes only succeed (return `true`) if the target channel is writeable.

>[!IMPORTANT]
>The MVIC's own status channels (CPU, supplies, uptime, constants, CAN status, script status and keypad status) refuse writes. A keypad's buttons only take them while its **Source** is **CAN (User)**, from MVIC firmware 1.6. Other channels can be written, but a channel that a CAN stream, user function or math expression also sets is overwritten the next time that updates it. User Channels are the place for a script's own values.

```cpp
#include "mvic.emc"

void main() {
    // Engine Speed has no decimal places, Vehicle Speed has 1
    int rpm     = Runtime::Read(RT_ENGSPD);           // 6500 rpm reads as 6500
    int speedX10 = Runtime::Read(RT_VEHICLESPEED);    // 123.4 km/h reads as 1234
    float speed = Runtime::ReadReal(RT_VEHICLESPEED); // 123.4

    Runtime::WriteReal(RT_USERCH1, rpm + 100.0);
    Runtime::WriteReal(RT_USERCH2, speed * 0.621);    // mph
}

main();
```

#### Runtime::Read
```cpp
int Runtime::Read(uint id)
```
Reads the channel as an integer with the decimal point removed. Returns `0` if `id` is unknown.
```cpp
int anv1 = Runtime::Read(RT_ANV1); // 3DP: 1.234V = 1234
```

#### Runtime::ReadReal
```cpp
float Runtime::ReadReal(uint id)
```
Reads the channel as a float in its real units. Returns `0` if `id` is unknown.
```cpp
float anv1 = Runtime::ReadReal(RT_ANV1); // 3DP: 1.234V = 1.234
```

#### Runtime::Write
```cpp
bool Runtime::Write(uint id, int value)
```
Writes `value`, an integer with the decimal point removed, to the channel. Returns `true` if the channel accepted the write, `false` if `id` is unknown or the channel is not writeable.
```cpp
// Vehicle speed is 1DP so 1234 = 123.4 km/h
if (!Runtime::Write(RT_VEHICLESPEED, 1234)) {
    System::Print("Vehicle Speed can't be written");
}
```

#### Runtime::WriteReal
```cpp
bool Runtime::WriteReal(uint id, float value)
```
Writes `value`, a float in the channel's real units.
Returns `true` if the channel accepted the write, `false` if `id` is unknown or the channel is not writeable.
```cpp
if (!Runtime::WriteReal(RT_VEHICLESPEED, 123.4)) {
    System::Print("Vehicle Speed can't be written");
}
```

---

## CAN Bus

Every `CAN::` function takes a `node` as its first argument (0 indexed):
 - `0` = CAN 1,
 - `1` = CAN 2
 - `Subscribe`/`Unsubscribe` also accept `2` = both buses.

The MVIC is CAN FD capable: a frame can carry up to 64 bytes on a bus set up for CAN FD in the MVIC's CAN configuration, and up to 8 on a classic CAN bus.

### Node Setup

#### CAN::SetupNode

```cpp
bool CAN::SetupNode(uint node, bool enable, uint bitrateSelect, bool termination, bool listenOnly)
```
Configures and restarts a CAN node from the script, replacing the node's settings from the calibration.
Returns `true` on success, `false` if `node` is not `0` or `1`.

- `enable` - `false` turns the node off entirely (no transmit, no receive). The other arguments are still stored but have no effect until the node is enabled again.
- `bitrateSelect` - the node's (nominal) bit rate:
    - `0` = Custom bit timing
    - `1` = 125 kbit/s
    - `2` = 250 kbit/s
    - `3` = 500 kbit/s
    - `4` = 1 Mbit/s
- `termination` - switches the node's on-board 120R termination resistor on or off.
- `listenOnly` - `true` puts the node in silent mode: it receives frames but never transmits or acknowledges, the node's configured CAN transmit channels are stopped, and `CAN::Send` on it does nothing. Use it to read from a bus the MVIC must not disturb.

The node's CAN FD settings (whether it uses CAN FD, and its data bit rate) stay as they are in the calibration.

```cpp
// CAN 2: enabled, 500 kbit/s, termination on, normal (not listen-only) mode
bool canOk = CAN::SetupNode(CAN2, true, CAN_BITRATE_500KBITS, true, false);
```

Calling it restarts the node, so any frames in flight on that bus are lost.
Call it once at script start, NOT from inside the loop.
The new settings are not saved to flash by the call itself, so a script that depends on them should apply them every time it starts.

### Raw CAN I/O (polling)
`Send`/`Read` are the simple, polling pair. Both target one bus, so `node` must be `0` or `1`. `2` is rejected (`Send` does nothing, `Read` returns `-1`).

```cpp
#include "mvic.emc"

byte txBuf[8];
byte rxBuf[8];

void doCan() {
    txBuf[0] = 1;
    CAN::Send(CAN1, 0x100, txBuf, 8);

    int n = CAN::Read(CAN2, 0x200, rxBuf, 8);
    if (n > 0) {
        System::PrintInt(rxBuf[0]);
    }
}

doCan();
```

#### CAN::Send
```cpp
void CAN::Send(uint node, uint id, byte buffer[], int length)
```
Queues a CAN message with identifier `id` and the first `length` bytes of `buffer` for transmission on `node`. An `id` above `0x7FF` is sent as a 29-bit extended frame. The call returns as soon as the frame is queued; it does nothing if `node` is not `0` or `1` or `length` is `0`.

`length` can be up to 64 on a CAN FD bus. CAN FD frames longer than 8 bytes come in set sizes (12, 16, 20, 24, 32, 48 and 64 bytes), so use one of those: any other length is sent as the next size up. On a classic CAN bus a frame carries at most 8 bytes.
```cpp
byte txBuf[8] = { 0, 1, 2, 3, 4, 5, 6, 7 };
CAN::Send(CAN1, 0x100, txBuf, 8);
```

#### CAN::Read
```cpp
int CAN::Read(uint node, uint id, byte buffer[], int length)
```
Copies the most recently received frame with identifier `id` on `node` into `buffer`, up to `length` bytes, and returns the number of bytes copied. Returns `-1` if no frame with that id has been seen on that bus yet.

```cpp
byte rxBuf[8];
int read = CAN::Read(CAN2, 0x200, rxBuf, 8);
if (read > 2) {
    int engineSpeed = (rxBuf[1] << 8) | rxBuf[0]; // 0DP
    Runtime::Write(RT_ENGSPD, engineSpeed);       // 0DP
}
```
The device keeps the latest frame for each node/id pair a script has asked about, and each `Read` call copies out of that store, so reading a frame doesn't consume it: the same frame is returned again until a newer one arrives. The system holds a fixed number of node/id pairs (16, shared across all running scripts); once it's full, `Read` on a pair it isn't already tracking returns `-1`. This is fine for a handful of ids a script cares about. If you need every frame on a range of ids, or lower latency, use the callback API below instead.

### CAN Receive Callbacks
`CAN::Subscribe` registers a script function to be called for every received frame whose id matches an id/mask pair, on CAN 1, CAN 2 or both. One subscription can cover many ids (see [Id/Mask Matching](#idmask-matching)). Handlers don't run the instant a frame arrives: matching frames are queued for the script, and `CAN::Poll()` - called from the script's own loop - runs each handler in turn on the script's own thread. This means a callback can never delay real CAN traffic, but also means it only ever fires when the script calls `CAN::Poll()`.

```cpp
void onEngineData(uint id, byte data[], int length) {
    if (length >= 2) {
        Runtime::Write(RT_TPS, (data[0] << 8) | data[1]);
    }
}

CAN::Subscribe(CAN1, 0x0CF00400, 0x1FFFFF00, onEngineData);

while (true) {
    CAN::Poll();
    System::Yield(10);
}
```

#### CAN::Subscribe
```cpp
void CAN::Subscribe(uint node, uint idMatch, uint idMask, func(uint id, byte data[], int length) handler)
```
Subscribes a handler to a range of CAN messages:
- `node` - `0` = CAN 1, `1` = CAN 2, `2` = both (`CAN1`, `CAN2`, `CAN_BOTH` from the include file).
- `idMatch`/`idMask` - a frame matches when `(frame.id & idMask) == (idMatch & idMask)`. A mask of `0` matches every id on the node.
- `handler` - a bare script function name (no parentheses, no namespace), which must be declared with exactly this signature:

```cpp
void handler(uint id, byte data[], int length) { ... }
```

`id` is the received frame's identifier, `data` holds its payload and `length` is how many of those bytes are valid (0-64, as the MVIC is CAN FD capable). A handler with the wrong parameter count or types is rejected at compile time.

`data` is only valid until the handler returns. Index it, or pass it straight on to another function that takes a byte array (such as `CAN::Send`), but copy it into a script-declared array if you need the bytes afterwards. Each frame delivered to a handler also uses a little extra script stack on top of the handler's own locals, so a script running very close to its stack limit can halt with a stack-overflow fault on delivery rather than silently missing the callback.

Each script can hold up to 8 subscriptions. Calling `Subscribe` again with the same `node`/`idMatch`/`idMask` replaces the existing subscription's handler rather than adding a second one.

#### CAN::Unsubscribe

```cpp
void CAN::Unsubscribe(uint node, uint idMatch, uint idMask)
```
Removes a subscription. Pass the exact same three values it was registered with.

#### CAN::Poll
```cpp
int CAN::Poll()
```
Runs the handlers for matching frames received since the last call, oldest first, and returns how many handlers were fired. A subscribing script must call it once per loop iteration, before yielding, or queued frames simply sit until the next call.

Each call runs at most 8 handlers, so a flood of frames can't keep the script from its own yield; the rest wait for the next call. The queue holds 7 frames per script. If a script falls behind a busy bus (e.g. it's blocked doing other work), frames that arrive while its queue is full are dropped rather than the queue growing. Keep the loop tight and call `Poll()` regularly if you're subscribing to high frequency message(s) or a wide mask. Calling `Poll()` from inside a handler (directly or indirectly) does nothing and returns `0`.

### Id/Mask Matching
The match is a bitwise AND against both sides, not a range check:
```cpp
(frame.id & idMask) == (idMatch & idMask)
```
 - Bits set in `idMask` are the ones that must match.
 - Bits clear in `idMask` are don't-care and match any value.

**A few common patterns:**
```cpp
CAN::Subscribe(CAN1, 0x100, 0xFFFFFFFF, handler1);   // exact id 0x100 only
CAN::Subscribe(CAN1, 0x100, 0x700,      handler2);   // every id from 0x100-0x1FF
CAN::Subscribe(CAN1, 0,     0,          handler3);   // every id on CAN 1 (not recommended)
```

The frame's actual ID is always passed to the handler as its first argument, so a single wide-mask subscription can still tell which specific id triggered each call:

```cpp
void handler2(uint id, byte data[], int length) {
    if (id == 0x101) { ... }
    else if (id == 0x150) { ... }
}
```

---

## Device Identity

```cpp
uint serial = Device::ReadSerialNumber();
uint key1   = Device::ReadVendorKey(1);
uint key2   = Device::ReadVendorKey(2);   // any keyId other than 1 or 2 returns 0
```

A common use is locking a script to a specific device or vendor: compare the serial number and/or a vendor key that only the vendor knows and gives to the user, against an expected value at script start and refuse to run if it doesn't match.

```cpp
bool AuthorizeScript(uint serial, uint key) {
    // Some kind of non trivial cypher...
    const uint expected = ((serial & 0xAA55AA55) << 16) + (serial ^ 0xDEADBEEF);
    return key == expected;
}

const uint serial = Device::ReadSerialNumber();
const uint key1   = Device::ReadVendorKey(1);

if (!AuthorizeScript(serial, key1)) {
    // Invalid key
    System::Print("Key Invalid. Script will not run.");
    return; // Returning from the scripts top level will terminate execution.
}
```

#### Device::ReadSerialNumber
```cpp
uint Device::ReadSerialNumber()
```
Returns the device's serial number.

#### Device::ReadVendorKey
```cpp
uint Device::ReadVendorKey(int keyId)
```
Returns one of two general-purpose 32-bit calibration values ("Script Vendor Hardware Key 1/2"), set like any other calibration value. `keyId` is `1` or `2`; any other value returns `0`.

>[!INFO]
>The `Script Vendor Hardware Key #` variables are kept at the device level. This means that uploading a cal file with different values in the keys, will not change the values in the device. They will be ignored from the cal file data. This stops the sharing of cal files that run the same scripts from breaking script execution when uploaded.
