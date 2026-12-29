<p align="center"><img src="pictures/banner.png" alt="TeKTXU OS: a new operating system in Rust and SPARK" width="100%"></p>

# TeKTXU OS

TeKTXU OS is a new operating system, written from the ground up. It is not based on Linux, Windows or any other system. Its kernel is written in **Rust**. Its programs and drivers are written in **SPARK**, a language whose programs can be checked by mathematical proof.

The goal is one system for servers, PCs, tablets and phones, on x86 and ARM processors, and for the ordinary computers that control quantum machines.

> **State on 29 December 2026:** version 1 is still in test. So far TeKTXU OS has run only in virtual machines, never directly on a real computer. This page holds no source code, and there is nothing to download yet.

## Release dates

Version 1 has no date yet. A new date will follow here. The other versions come after it, so their dates are open too.

| What | Earliest |
|---|---|
| **Version 1**: a server in a virtual machine | no date yet |
| **Version 2**: the first real server | no date yet |
| **Desktop** to try in a virtual machine | no date yet |
| **PC for daily use**, on a few chosen models | no date yet |

More in [Release dates](https://github.com/krzky/TeKTXU-OS/wiki/Release-dates).

## What makes it different

- **Nothing is allowed by default.** Every program runs in its own protected memory and can use only what it was given. A driver is an ordinary program too, so a faulty driver can't take the system down with it.
- **Data is checked and repaired.** Every block on the disk carries a check value. Damage is found when the block is read, and repaired from spare blocks.
- **Proof where it helps most.** Programs in SPARK are checked by proof, before they are shipped, for faults such as reading past the end of a list.
- **It knows its own hardware.** The kernel, called Base Conscious (BC), lists every device and finds the driver by itself. It follows fixed rules and has no AI inside.
- **Updates without a restart.** Updates are signed. If a new version doesn't start well, the old one comes back by itself.

## What works today

In virtual machines: files, a text editor, backup and restore, network with firewall, https and SSH, people with roles and passwords, signed updates, a log, planned jobs and a watchdog. The same kernel source starts on x86-64 and on 64-bit ARM.

The full list, with what is still missing, is in [What is built](https://github.com/krzky/TeKTXU-OS/wiki/What-is-built).

## How it will look

The pictures are design drawings of goals, with sample data. None of these screens is built yet. Today there is a command line.

| | |
|---|---|
| ![Desktop, design drawing](pictures/desktop.png) | ![Screen for virtual servers, design drawing](pictures/host.png) |
| Desktop for the PC *(drawing, sample data)* | One screen for all virtual servers *(drawing, sample data)* |
| ![Backup server, design drawing](pictures/backup.png) | ![Installer, design drawing](pictures/installer.png) |
| Backup server *(drawing, sample data)* | Installer *(drawing, sample data)* |

<p align="center"><img src="pictures/phone-home.png" alt="Phone, design drawing" width="260"><br>Phone <em>(drawing, sample data)</em></p>

More screens are in [UI design](https://github.com/krzky/TeKTXU-OS/wiki/UI-design).

## Wiki

- [Name and brand](https://github.com/krzky/TeKTXU-OS/wiki/Name-and-brand)
- [Release dates](https://github.com/krzky/TeKTXU-OS/wiki/Release-dates)
- [What is built](https://github.com/krzky/TeKTXU-OS/wiki/What-is-built)
- [Goals](https://github.com/krzky/TeKTXU-OS/wiki/Goals) and [Roadmap](https://github.com/krzky/TeKTXU-OS/wiki/Roadmap)
- [Rust and SPARK](https://github.com/krzky/TeKTXU-OS/wiki/Rust-and-SPARK)
- [How the system is made](https://github.com/krzky/TeKTXU-OS/wiki/How-the-system-is-made)
- [Safety and data](https://github.com/krzky/TeKTXU-OS/wiki/Safety-and-data)
- [Devices](https://github.com/krzky/TeKTXU-OS/wiki/Devices)
- [Quantum computers](https://github.com/krzky/TeKTXU-OS/wiki/Quantum-computers)
- [UI design](https://github.com/krzky/TeKTXU-OS/wiki/UI-design)
- [Questions and answers](https://github.com/krzky/TeKTXU-OS/wiki/Questions-and-answers)

## Licence

TeKTXU OS is closed source. The texts and pictures here are for reading only. All rights reserved, see [LICENSE.md](LICENSE.md).
