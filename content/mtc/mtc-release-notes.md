---
title: "MTC Release Notes"
weight: 2
---

## MTC 0.43.2
*12/11/2026*
> When updating from below v0.38.0, bootloader will be updated after firmware update.**
 - DCT Limp home skip shifting.
 - Improved comms.
 - Table memory layout update allowing any axis/cell size that fits within the total bytes available (automatically migrated after update).
 - Improved data logger initialisation.
 - Fixed false positive 8V supply error.
 - Fixed User Function (A&B&C) behaving as (A&B only).
 - Added Clutch Gear Speed Factor tables to improve clutch slip & speed calculations (calculate using Gearbox Layout Tool).
 - Shift forks now hold off solenoids during settle time to stop bouncing around the centre position.
 - Massive improvement to IMU filtering and stability - Pitch & Roll now very stable even when the car is moving.
 - Minor bug fixes in auto shift scheduling.
 - Hill ascent/decent control now works very well with stable IMU signal.
 - Output shaft speed delta calculation error fixed.
 - Updated road output torque calculation.
 - Added Output Inertia Sync correction (in Shift Sync Phase setup) to feed reflected driveline torque into the clutch model.
 - Fixed integer overflow in brake pressure input translation.
 - Fixed digital input minimum speed calculation (for frequency input validation).
 - Fixed TC Lockup not releasing when lockouts become active.
 - Fixed TC Lockup dyno mode not activating.
 - Added TC Lockup temperature limits and slip error detection.
 - Fixed Manual Override Switch not releasing when it's active on startup.
 - Added Gear Request mode to Auto Shift.
 - Sport Mode Switch does not cause shift out of neutral by default (option in Drive Shift Setup).
 - Improved temporary (from paddle) manual mode logic.
 - Added Shift fork engagement phase control
 - Added per gear TC lockup tables.
 - Added TC lockup dyno mode.
 - Added Up/Down Shift Switch 2.
 - Improved takeup launch and transbrake lockout logic.
 - Improved clutch adaption model.
 - Updated bootloader to fix possibility of crashing device if power lost in first ~1 second of update writing process.
 - Added EmC scripting system (Requires build activation).
   - Read/Write runtime channels.
   - Full CAN Bus I/O.
   - Output Control (PWM & Current Control).
   - Torque model get/set functions.
 - Added 1st gear lockout to Street & Race preselection strategies.
 - Improved downshift clutch syncing smoothness (especially for high torque driven downshifts). *New settings in Down Shift Setup*.
 - Added shift fork slot exit hysteresis (+20% of deadband).
 - Improved timing of takeup shift torque limit application.
 - Fixed bug in logging power up initilisation.
 - Fixed bug in shift fork safety system that could cause the active clutch to momentarily release after a shift if the fork touched the edge of it's slot deadband.
 - Fixed incorrect shift phase time reporting.
 - Added data logging
   - 128MB to 8GB capacity selectable.
   - 500 channels, 1000 Hz.
   - One-shot or Circular.
 - Added 8 more User Switches (16 total).
 - Added Log Marker Switch.
 - Faster cal download on connection.
 - Updated torque model secondary injection calculation.
 - Fixed TC Lockup lockouts not working correctly.
 - Added Launch State to TC Lockup.
 - Added Touch Point table to TC Lockup Clutch.
 - Fixed takeup bleed off OSS max lockout.
 - Added pressure rate limit tables to Clutch By Wire.
 - Fixed inoperative CAN Rx timeouts **(check your channel settings!)**.
 - Added BMW F-Series Shifter integration.
 - Minor edits to edge case Takeup logic.

--- 

## MTC v0.34.0
*13/08/2026*

 - Added Transbrake function.
 - Added Launch Control function.
 - Added shift fork movement retry logic.
 - Added Takeup fast fill cooldown *(hard coded to 1.0 second)*.
 - Added solenoid current dither.
 - Improved solenoid fault detection and error codes.
 - Added Clutch "Fast Fill During Transfer" option to Fill Phase setup for faster shifting. 
 - Improved Takeup re-entry logic.
 - Added Clutch Status runtime enumerations to track which sub system is controlling it's pressure.
 - Clutch Active Pressure Target runtime now shows a pressure value when Clutch Pressure Control is in "Downstream Pressure Offset" mode. 
 - Added Analog Output functions.
 - Auxiliary Output current control can now work without a resistance value
 - Fixed Neutral to Drive brake pressure showing ON/OFF enumeration instead of Bar.
 - Added torque limit status runtime.
 - Added Auto Shift lead time compensation.
 - Auto Shift - Manual mode now has it's own Speed Reference selection (**MUST be set after update**).
 - Added Wheel speeds, vehicle speed, and steering angle to R35 GTR CAN data.
 - Fixed Clutch By Wire cooldown causing Takeup to be locked out the first time the car is put in gear.
 - Fixed rare bug causing aux currents to show 25A when off.

---

## MTC v0.29.1
*03/07/2026*

 - Added solenoid output pairing for > 1.5A current targets.
 - Added solenoid fault status detection.
 - **BREAKING CHANGE:** Converter lockup now torque based with lock/unlock request tables. *Import the included module file as a starting point.*
 - Refactored takeup system and added clutch by wire cooldown timer.
 - Fixed R35 Shifter D to R logic bug.
 - Made DI 1-8 pulldown control accessible from switch and analog input functions.
 - Clutch learned capacity scaler tables can now use Gear on the Y axis.
 - Rewrote shift fork management to allow a fork to control gears on both clutch axes (Required for GS7 DCT).
 - Clutch capacity calculation now differentiates between single sided and double sided clutch disc counts.
 - R35 GTR Build tested and working with OEM R35 ECU *(Requires Emtron build package)*.
 - Added supply voltage lockout to solenoid driver banks to avoid damage caused by incorrect wiring back-feeding voltage through flywheel diodes.
 - Fixed takeup up/down shift lockout not working.
 - Updated 8HP base cal file.
 - Updated GR6 base cal file.

---

## MTC v0.26.0
*10/06/2026*

 - Added 16x General Purpose User Inputs
 - Device Label now stays with the device and is not changed when a cal file is uploaded.
 - Renamed "Clutch Input Torque" to "Input Shaft Torque".
 - Updated torque converter torque model.
 - Added Takeup bleed off enable table.
 - Internal Torque Model Enabled *(Experimental)*.

---

## MTC v0.25.1
*19/05/2026*

 - Added Clutch Gear Load Factor Table
 - Updated 8HP Base calibration

---

## MTC v0.24.0
*07/05/2026*

**Public Beta Release**
Includes:
 - Nissan GR6 Base calibration
 - ZF 8HP Base Calibration