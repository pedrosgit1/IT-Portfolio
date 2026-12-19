# Linux Mint Virtual Machine Build.
**Skills shown:** virtualization (VirtualBox), BIOS/UEFI virtualization settings, Linux installation, SHA-256 file verification, system updates, snapshots

**Tools/equipment:** Windows 11 host PC, Oracle VirtualBox 7.2.14, Linux Mint 27 Cinnamon Edition, Linux Terminal

**CompTIA A+ connection:** Core 1 (220-1201) – Virtualization and Cloud Computing; Core 2 (220-1202) – Operating Systems

## Objective

Built a Linux Mint VM. VM's are important for things like training

## VM Build Record

| Item | My value |

|---|---|

| Host PC | PopOS! |

| Host RAM / CPU cores | 32 GB / 16 |

| VirtualBox version | 7.2.14 |

| Linux Mint version and edition | 27 |

| VM name | `LinuxMint-Lab` |

| VM memory / processors | [4096 MB / 2] |

| VM disk | [25 GB, dynamically allocated] |

| Network | NAT |

| Guest Additions working? | Yes |

| Snapshot name | [Fresh install - updated] |

## What I Did

### 1. Checked that virtualization was enabled

Opened terminal and typed: grep -m1 -o svm /proc/cpuinfo

### 2. Installed VirtualBox

A hypervisor is software than manages hardware in order to create or manage virtual machines

![VirtualBox version](screenshots/virtualbox-version.png)

### 3. Downloaded Linux Mint and verified the ISO

Checksums are used to verify data integrity by running the data through an algorithm, obtaining a unique ID of that data and comparing it to the value that the developer posts

```bash

sha256sum ~/Downloads/linuxmint-27-cinnamon-64bit.iso

```

![Bash hash matching the official checksum](screenshots/iso-hash-check.png)

### 4. Created and configured the virtual machine

4 GB RAM, 2 processors, 50 GB disk, 128 MB video, NAT network

![VM wizard summary](screenshots/vm-wizard-summary.png)

### 5. Installed Linux Mint

Selected my language, location and user info. It's safe to install on disk because it only affects the space I allocated on Virtual Box, not the entire drive

![Installation complete](screenshots/install-complete.png)

### 6. Updated the system, checked Guest Additions, and took a snapshot

```bash

sudo apt update && sudo apt upgrade -y

```

sudo gives temporary root privileges, apt update uses apt to update our repositories, apt upgrade installs any updates found, -y auto selects Y (yes) when asked if we want to install the updates 

![Updates complete](screenshots/updates-complete.png)

![Linux Mint version info](screenshots/mint-version-info.png)

![Snapshot of the clean install](screenshots/snapshot-fresh-install.png)

## Problems & Troubleshooting

**Problem:** N/A

**Cause:** N/A

**Fix:** N/A
