<div align="center">

<img src="https://raw.githubusercontent.com/RobotWorrier909/RobotWorrier909/main/assets/Linux%20Journey_%20Arch%20Workshop%20at%20Sunset.png" alt="Minecraft overworld expedition landscape" width="100%"/>

# LINUX JOURNEY

### A hands-on expedition through the layers of Linux.

`OVERWORLD` · `SYSTEMS` · `EXPERIMENTS` · `DISCOVERIES`

[![Platform](https://img.shields.io/badge/platform-Linux-1793D1?style=for-the-badge&logo=linux&logoColor=white)](https://www.linux.org/)
[![Focus](https://img.shields.io/badge/focus-Systems%20%26%20OS-73D7B2?style=for-the-badge)](#direction)
[![Status](https://img.shields.io/badge/status-in%20progress-E6A23C?style=for-the-badge)](PROGRESS.md)

</div>

---

> **This repository is my Linux engineering notebook.** It documents what I set up, what I tried, what broke, how I investigated it, and what finally worked. It is an honest record of progress—not a polished collection of tutorials.

## 🧭 Navigation

| Area | What lives here |
|---|---|
| [Journey timeline](JOURNEY.md) | Chronological milestones and notable discoveries |
| [Progress tracker](PROGRESS.md) | Current focus, completed milestones and next steps |
| [Foundations](01-Foundations/) | Linux basics, terminal, filesystem and core concepts |
| [Installation](02-Installation/) | Installation records and setup notes |
| [System administration](03-System-Administration/) | Services, users, networking, storage and maintenance |
| [Linux internals](04-Linux-Internals/) | Boot, processes, memory, kernel and system calls |
| [Kernel & OS](05-Kernel-and-OS/) | Kernel exploration, OS development and embedded Linux |
| [Experiments](06-Experiments/) | Small tests, scripts, configurations and investigations |

## 🚩 First milestone — Arch Linux in a VM

**Environment:** Ryoku Linux · Ryoport/QEMU · OVMF/UEFI · `Monkey-D-Arch`

The first major record is the manual Arch Linux VM installation, including the disk layout, EFI boot troubleshooting and the actual repair performed through the EFI Internal Shell.

→ **[Open the Arch Linux installation record](02-Installation/Arch-Linux/Arch-Raw-Setup.md)**

## 🧪 How this repository is organised

Each record belongs where it naturally fits. Commands stay beside the step where they were used; they are not copied into a detached command appendix. When something fails, the problem and its repair stay beside the relevant procedure.

For substantial experiments, record:

- **Goal** — what was being attempted.
- **Environment** — OS, hardware/VM, versions and tools.
- **Procedure** — commands and actions actually taken.
- **Observations** — output, behaviour and screenshots where useful.
- **Problem & diagnosis** — the error and how it was investigated.
- **Fix** — exact changes or commands and how the result was checked.
- **Result** — the final working state and remaining issues.

Use the templates in [`templates/`](templates/) when useful. Do not fill sections just for the sake of it, and distinguish confirmed actions from instructions added for future reference.

## 🎯 Direction

The long-term direction is to move from using Linux to understanding how it works: system administration, boot process, kernel internals, drivers, embedded Linux and operating-system development.

---

<div align="center">

*Document the process. Keep the mistakes. Verify the fixes. Keep building.*

</div>
