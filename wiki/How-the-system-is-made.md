# How the system is made

```mermaid
flowchart TB
    A["Programs in SPARK<br>files, web, login, backup"] --> K
    D["Drivers in SPARK<br>disk, network, keyboard"] --> K
    K["Base Conscious (BC)<br>the kernel, in Rust"] --> H["Hardware<br>x86-64 or 64-bit ARM"]
```

## The kernel: Base Conscious

BC does only what nothing else can do safely: it shares out the processor and the memory, passes messages, and decides which program may use which device.

It also knows the hardware. In three steps:

1. **List.** BC asks the processor, the firmware and every device what is there.
2. **Set up.** It finds the driver by the type of device and gives the driver only that device. Many disks and USB controllers follow a public standard, so one driver covers nearly every maker.
3. **Choose** (planned). A program says what it needs, such as safe storage. BC picks by health, speed and load, and writes the reason to the log.

A device that BC doesn't know is listed as "found, no driver" and left alone.

## Programs and drivers

Each one has its own memory and can't look into another. A driver isn't part of the kernel. When it fails, it is restarted and the rest goes on.

## Permissions

A program starts with nothing. It gets a **token** for each thing it may use, for example one folder or one connection. A token can't be made up, and it can be taken back.

On the later desktop this means that an app sees no file until a person gives it one.

## One command for everything

Every action has a command. The later screens are made from the same descriptions as the commands, so each button can show the command that does the same.

## Updates

An update is signed. The running system checks it, takes over the new parts without a restart where that is possible, and keeps the old version. If the new one doesn't start well, the old one comes back by itself.


---

[All pages](Home.md) | [Front page](../README.md)
