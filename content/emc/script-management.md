---
title: "Script Management"
weight: 2
---

The MVIC runs scripts written in [*EmC*](emc-language.md), Mectric's in-house scripting language. Scripts can do almost anything, from advanced CAN integrations to special control functions for vehicle systems. They're written, compiled and added to the MVIC in MVICal.

![EmC IDE](/assets/emc/emc_ide.png)

>[!INFO]
>Building EmC scripts needs an **EmC Licence** on your MecNet account, and the MVIC needs its own **EmC Licence** build, installed with the Build Manager. See [Activation](#activation).

---

## EmC
[*EmC*](emc-language.md) is a statically-typed, heap-less, C-style scripting language for 32-bit embedded systems. Source files (`.emc`) compile to a compact bytecode binary (`.emcbin`) that runs on a stack-based virtual machine inside the host device.

>[!TIP]Intellectual Property
>EmC is compiled before it reaches the hardware, so developers can distribute their own proprietary compiled code without the user having or requiring access to the source code.
**Once an EmC binary is uploaded to the device, it cannot be read back and exported for redistribution without the original file.**

Because EmC is statically typed, a lot of error checking is done at compile time, reducing the chance of runtime errors or undefined behavior.

See the [EmC Language](emc-language.md) documentation for more detail, and [System Functions](system-functions.md) for what a script can do on the MVIC.

 - Up to 8 compiled scripts can live in the MVIC at once.
 - All scripts total up to 64 KB of compiled binary size.
 - The scripts share 64 KB of stack memory. Each script is given up to 32 KB of it.
 - Each script runs on its own thread.
 - Scripts can interact with each other by reading and writing [Runtime](../mvic/runtimes.md) channels.

---

## Activation
Two things are needed before MVICal will build a script for an MVIC:

 - **Your account:** log in to MVICal with your [MecNet](https://net.mectricmse.com) account (the account button at the top right). Mectric gives the account its EmC Licence.
 - **The MVIC:** Mectric applies the EmC Licence build to your MVIC's serial number on MecNet. With the MVIC open, use **MVIC > Build Manager** and **Install** the EmC Licence.

![Build Manager - EmC Licence](/assets/emc/emc_licence_install.png)

Without both, **Compile** still checks a script for errors and warnings, but doesn't write a binary, and the editor says what's missing.

---

## EmC IDE
The EmC development environment is the **EmC** tab, shown when a cal file is open or an MVIC is online. It can also be opened without a device or cal file with **EmC > Open EmC IDE**.

![EmC Toolbar](/assets/emc/emc_toolbar.png)

### Compiling
Press **Compile** (F7) on the toolbar to compile the script, along with any `.emc` files it includes. The compiler's result is shown in the output panel.

When a compile succeeds, **Add to Device** adds the script to the MVIC's script list, ready to write (see [Device Script Management](#device-script-management)).

**Errors** shown in the compiler output are also highlighted in red in the editor.
**Warnings** shown in the compiler output are also highlighted in yellow in the editor.

### Debug Output
What a script prints (`System::Print` and the other print functions) is shown in the **Debug Output** panel while the MVIC is open, for scripts whose **Debug** option is ticked in the script list.

---

## Device Script Management
![Device Script Manager](/assets/emc/script_manager.png)

The **Script Management** page (**Scripting > Script Management** in the navigation tree) shows the scripts either in the device or staged for upload.

>[!INFO]
>In order to upload changes to the script memory, the script system must be stopped.

 - `Stop` halts the script system, ready to upload changes.
 - `Start` starts a halted system and starts all scripts running.
 - `Read` reads the script memory from the device.
 - `Write` sends the current script memory and configuration to the device and starts the system.
 - `Import` imports a compiled EmC binary file (`.emcbin`). This can be used to import compiled 3rd party scripts without the source files.
 - `Delete` removes the selected script from the list.

Each script's **Stack Size** and **Debug** option are set in the list. The page also shows how much of the script memory and stack the scripts use.

The **VM Status** runtime shows the state of the script system. From MVIC firmware 1.6, each script also has its own status runtime (**Script 1 Status** to **Script 8 Status**). A successfully running script's status shows "OK".

![Script Status Runtimes](/assets/emc/script_status.png)
