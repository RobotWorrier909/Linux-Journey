# Journey Log

A chronological index of significant Linux milestones. Add a new entry when a meaningful setup, experiment or discovery happens. Keep entries factual and link to the detailed record.

---

## 2027-01-01 · Arch Linux virtual machine

**Milestone:** Manual Arch Linux installation in a QEMU virtual machine.

- **Host:** Ryoku Linux.
- **VM:** `Monkey-D-Arch`, launched through Ryoport/QEMU with OVMF/UEFI.
- **Work recorded:** VM preparation, Arch ISO boot, disk partitioning, EFI/swap/root layout, base system installation, system configuration and systemd-boot setup.
- **Troubleshooting highlight:** A boot entry contained an unfinished root identifier. The entry was repaired from the EFI Internal Shell by locating the EFI filesystem and editing the loader entry.
- **Outcome recorded:** The minimal Arch system successfully booted to a root prompt.

**Detailed record:** [Arch Linux — Installation Record](02-Installation/Arch-Linux/Arch-Raw-Setup.md)

> This is the start of the public repository record. Future entries should be added when work is completed, not pre-filled as achievements.

---

## New entry

Copy this compact structure for the next milestone:

```markdown
## YYYY-MM-DD · Milestone title

**Goal:**
**Environment:**
**Work completed:**
**Problem / discovery:**
**Outcome:**
**Detailed record:** [link](relative/path/to/file.md)
```
