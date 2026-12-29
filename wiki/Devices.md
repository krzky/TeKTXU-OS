# Devices

| Device | Processor | State |
|---|---|---|
| Server in a virtual machine | x86-64 | Runs, version 1 is in test |
| Server in a virtual machine | 64-bit ARM | The same kernel source starts |
| Real server | x86-64 | Next, with version 2 |
| Real ARM computer | 64-bit ARM | Planned |
| PC and laptop | x86-64 and ARM | Planned, on a few chosen models first |
| Phone and tablet | 64-bit ARM | Planned, after the PC |
| Computer that controls a quantum machine | x86-64 or ARM | Goal, see [Quantum computers](Quantum-computers.md) |

## Which hardware will work

| Hardware | What to expect |
|---|---|
| NVMe and SATA disks, USB keyboards | Drivers are built. They follow public standards, so one driver covers nearly every maker. Not yet tried on real devices |
| Screen | Text on nearly any screen, through the picture area that the firmware sets up |
| Wired network | One driver for each family of chips |
| Wi-Fi | Later, one family at a time. Most chips need firmware from their maker |
| Fast graphics | Later, one large driver for each maker |
| AI chips (NPU) | BC lists them. Use comes later, only for AI tasks |

## Windows and Linux programs

They don't run directly on TeKTXU OS. From step 8 of the [Roadmap](Roadmap.md) on, they are planned to run in a virtual machine on it.


---

[All pages](Home.md) | [Front page](../README.md)
