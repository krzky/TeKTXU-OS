# Roadmap

Each step ends with a test that passes or fails. The next step doesn't build on one whose test hasn't passed.

| Step | What is built | Done when | State |
|---|---|---|---|
| 1. Checked disk | Hardware list, automatic drivers, checked and repaired blocks | Damaged blocks and power cuts never give wrong data | Built, in virtual machines |
| 2. Files | Files, backup and restore | Power cuts at random moments never leave broken files | Built, in virtual machines |
| 3. Runs by itself | Restarts, limits for each program, log, planned jobs, command line | A program that hangs is restarted, and a greedy one doesn't block the others | Built, in virtual machines |
| 4. Network | Network drivers, firewall, https, login over the network | People open and save files from another PC over an encrypted connection | In version 1 |
| **Version 1** | All of this as a server in a virtual machine | 7 days without lost data or an unexplained restart | **In test, earliest 4 January 2027** |
| 5. First real server | Secure Boot, installer, rescue, a second disk that takes over, health and temperature, alerts | It installs from a USB stick and starts 100 times in a row | Secure Boot begun. The rest is planned |
| 6. Security | TPM, disk encryption, outside security review | A changed system doesn't get the key of the disk, and a removed disk can't be read | Planned |
| 7. Pilot | One real job on that server | 30 days without lost data or an unexplained restart | Planned |
| 8. Virtual servers | Own hypervisor, screens to manage it, backup server, app store, then a cluster, automatic restart on another host, and shared storage | A hostile guest can't read or stop another one | Planned, screens are drawn |
| 9. ARM machine | Drivers for one real ARM computer | It passes the same tests as the first real server | Planned. The kernel already starts on 64-bit ARM in a virtual machine |
| 9b. Guarded Windows PC | BC below an installed Windows | Volunteers work on their own Windows for a month without lost data | Planned |
| 10. PC and phone | Windows, graphics, touch, Wi-Fi, Bluetooth, sound, camera, printing, sleep, battery, calls | A person who has never seen TeKTXU OS does five everyday tasks without help | Planned, screens are drawn |

Version 2 is steps 5 to 7, earliest March or April 2027. See [Release dates](Release-dates.md).

Between these steps come smaller things: trusted time from the network, IPv6, keyboards of more countries, a trash for deleted files and a checksum tool.


---

[All pages](Home.md) | [Front page](../README.md)
