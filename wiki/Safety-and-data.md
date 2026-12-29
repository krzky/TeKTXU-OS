# Safety and data

## Data

| Danger | What TeKTXU OS does | State |
|---|---|---|
| A block on the disk is damaged | Finds it by its check value and repairs it from spare blocks | Built |
| Power fails while saving | The file is the old one or the new one, never half of each | Built |
| Someone deletes or spoils files | Daily backup, and restore | Built |
| A whole disk dies | A second disk takes over | Planned for the first real server |
| A disk is stolen | Encryption of the disk, with the key held by the computer's security chip (TPM) | Planned |

A check value finds accidents. It doesn't stop an attacker, who could write a matching one. Signatures and encryption are for that.

## The system

- **Signed updates.** An update without the right signature is refused.
- **Secure Boot.** The computer starts only a system that was signed. Tried with test keys, comes with version 2.
- **Separate programs.** A fault in one program or driver stays there.
- **Watchdog.** A program that hangs is restarted. A computer that hangs restarts itself.
- **Log.** It records what happened, when and in which program.

## People

- Each person has an own login and a role. A role says what a person may do.
- Access over the network goes through https or SSH, both encrypted.

## What is still missing

TeKTXU OS hasn't had a security review by anyone outside the project, and its disks aren't encrypted yet. Both are planned before it holds important data on a real computer. Until then, please see it as a system in development.


---

[All pages](Home.md) | [Front page](../README.md)
