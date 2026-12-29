# Goals

## The main goal

One operating system for many kinds of devices, from the server in a rack to the phone in a pocket, that keeps data intact and lets no program do more than it was allowed to.

## What TeKTXU OS wants to reach

1. **Data that stays right.** Damage on a disk is found and repaired. Later, a second disk takes over when one dies, and backups are tested by restoring them.
2. **Programs that stay in their place.** A program sees no file, network or device until it is given one, and the right can be taken back.
3. **Proof instead of hope.** Programs and drivers in SPARK are checked by proof, not only by tests.
4. **Hardware that sets itself up.** One system image starts on different computers. BC finds the devices, picks healthy hardware for each task and writes down why.
5. **Always running.** Updates without a restart, a way back to the old version, and a watchdog that restarts what hangs.
6. **Full speed.** Drivers use what the hardware can give. The next target is a full 10 Gbit/s network.
7. **Virtual servers.** An own small hypervisor runs Linux, Windows and container images as guests, with backup, a cluster of hosts and shared storage.
8. **Protection for existing Windows PCs.** BC runs as a thin layer below an installed Windows and guards its disk and network.
9. **A PC and a phone for everyone.** A calm desktop with windows, search, printing and sound, and a phone with calls, camera and messages. Both follow the same rules as the server.
10. **Every language, every person.** Text and keyboards of all languages, and screens that also work for people with poor sight, hearing or hand control, from the first screen on.
11. **Quantum machines.** The ordinary computer that controls a quantum computer should be able to run TeKTXU OS. See [Quantum computers](Quantum-computers.md).

## What it doesn't want to be

- Another Linux. No code of an older operating system is inside.
- A system with AI in its kernel. BC works by fixed rules: the same hardware and the same load always give the same choice.
- A promise that the whole system is proved. SPARK programs are proved for certain kinds of faults. The Rust kernel is tested hard, not proved.


---

[All pages](Home.md) | [Front page](../README.md)
