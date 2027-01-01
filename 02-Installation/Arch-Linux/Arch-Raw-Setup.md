---
title: "Arch Linux — Installation Record"
aliases:
  - Monkey-D-Arch
  - Arch Raw Setup
tags:
  - linux/arch
  - linux/installation
  - journal/technical
cssclasses:
  - arch-field-notes
---

<div align="center">

# ARCH LINUX
## Installation Record · `Monkey-D-Arch`

`RYOKU LINUX`  /  `QEMU + OVMF`  /  `SYSTEMD-BOOT`

---

**PERSONAL TECHNICAL JOURNAL**

*Setup details · installation procedure · problems · repairs · final state*

</div>

> [!abstract] DOCUMENT PURPOSE
> A record of the Arch Linux VM installation: the environment used, the procedure followed, the commands needed to repeat it, and the problems encountered with their actual fixes. This is a practical reference to return to later—not a replacement for the official installation documentation.

> [!info] OFFICIAL REFERENCES · START HERE
> - **[ArchWiki — Installation guide](https://wiki.archlinux.org/title/Installation_guide)** — primary reference for the manual installation process.
> - **[Arch Linux — Download](https://archlinux.org/download/)** — official ISO downloads and verification information.

> [!warning] MACHINE-SPECIFIC VALUES
> The recorded disk identifiers and VM settings belong to this installation. A new installation will generate different identifiers. Never reuse the historical PARTUUID in a new boot entry. Verify the current disk with `lsblk` and `blkid`.

> [!tip] QUICK NAVIGATION
> - **Preparation:** environment, VM files and booting the ISO.
> - **Installation:** live environment, disk, partitions, filesystems, base system and configuration.
> - **Boot:** systemd-boot, boot entry and the EFI Shell repair.
> - **After installation:** first boot, update and verification.

## CONTENTS

| Ref. | Section |
|:---:|---|
| `01` | [[#01 · Preparation]] |
| `02` | [[#02 · Booting the live environment]] |
| `03` | [[#03 · Identify the virtual disk]] |
| `04` | [[#04 · Partition and format the disk]] |
| `05` | [[#05 · Mount the new system]] |
| `06` | [[#06 · Install the base system]] |
| `07` | [[#07 · Enter the installed system]] |
| `08` | [[#08 · Configure the system]] |
| `09` | [[#09 · Install and configure systemd-boot]] |
| `10` | [[#10 · Finish installation and reboot]] |
| `11` | [[#11 · First steps after boot]] |
| `12` | [[#12 · Quick troubleshooting checklist]] |

---

## 01 · Preparation

### 1.1 What was used

| Item | Setup |
|---|---|
| Host operating system | Ryoku Linux (Arch-based) |
| VM manager / launcher | Ryoport (QEMU) |
| VM name | `Monkey-D-Arch` |
| Installation ISO | `archlinux-2026.12.01-x86_64.iso` |
| Virtual disk | `Monkey-D-Arch/disk.qcow2` |
| Firmware | UEFI through OVMF |
| RAM | 8 GB |
| CPU | 2 cores × 2 threads (4 virtual CPUs) |

### 1.2 Files in the VM folder

The VM directory contained these files:

```text
Monkey-D-Arch/
├── archlinux-2026.12.01-x86_64.iso
├── disk.qcow2
├── Monkey-D-Arch.conf
├── Monkey-D-Arch.sh
├── Monkey-D-Arch.log
├── OVMF_VARS.fd
└── other QEMU runtime files (sockets / PID files)
```

- `*.iso` — the live Arch installer image.
- `disk.qcow2` — the virtual hard drive where Arch is installed.
- `Monkey-D-Arch.sh` — QEMU launch script.
- `Monkey-D-Arch.conf` — VM configuration.
- `Monkey-D-Arch.log` — QEMU log.
- `OVMF_VARS.fd` — UEFI variable storage. It keeps firmware settings and boot entries for the VM.

> [!important] Keep the VM safe
> Do not delete the virtual disk, OVMF variables, or snapshots while troubleshooting. Existing snapshots included `LIMINE`, `Somethin Done`, and `Before-Limine-Fix`. Preserve the working state before experimenting.

### 1.3 Before booting the installer

1. Open Ryoport and select `Monkey-D-Arch`.
2. Confirm that the VM uses UEFI/OVMF firmware.
3. Confirm that `disk.qcow2` is attached as the virtual hard disk.
4. Attach `archlinux-2026.12.01-x86_64.iso` as the virtual CD/DVD.
5. Start the VM and choose the Arch Linux installation medium from the boot menu.

The ISO starts a temporary live Linux environment. It is not yet the installed operating system. The virtual disk is where the installed system will be written.

---

## 02 · Booting the live environment

### 2.1 Check that the installer booted in UEFI mode

Run:

```bash
cat /sys/firmware/efi/fw_platform_size
```

**Purpose:** Reads the firmware platform width exposed by the running kernel.

**Expected:** `64` for a 64-bit UEFI boot.

If the file does not exist, the live environment may have booted in legacy BIOS mode. Stop and correct the VM firmware/boot selection before creating a UEFI installation.

### 2.2 Check the network

```bash
ip link
ping -c 4 ping.archlinux.org
```

- `ip link` lists network interfaces and their state.
- `ping -c 4 ...` sends four test packets to check connectivity and DNS resolution.

A QEMU virtual Ethernet interface normally receives network access through the host. If the ping fails, inspect the interface state and VM network configuration before continuing. `iwctl` is mainly for connecting to Wi-Fi; it is usually unnecessary for a VM with working virtual Ethernet.

### 2.3 Check the system clock

```bash
timedatectl
```

Check that the date and time are reasonable. Correct time helps package downloads and certificate validation.

> [!note] LIVE ENVIRONMENT STATUS
> At this point, Arch is running from the ISO in memory. I have checked that the VM booted in UEFI mode, can reach the network, and has a reasonable system clock. Nothing has been installed to the virtual disk yet.

---

## 03 · Identify the virtual disk

Before partitioning, identify the target disk carefully:

```bash
lsblk
fdisk -l
```

- `lsblk` shows disks, partitions, sizes, and mount points.
- `fdisk -l` prints partition-table information for detected disks.

Find the virtual disk by its size and device name. In a VM it may appear as `/dev/vda` or `/dev/sda`; do not assume either name. **Do not partition the host's real disk.**

> [!danger] DESTRUCTIVE STEP
> Partitioning and formatting erase data on the selected disk. Confirm the device name and size before proceeding.

> [!info] WHY THIS CHECK MATTERS
> A whole disk such as `/dev/vda` is different from its partitions such as `/dev/vda1`. Confirm the disk and its size before opening `fdisk`.

---

## 04 · Partition and format the disk

For this VM, use a GPT partition table with three partitions:

| Partition | Purpose | Example size | Type / format |
|---|---|---:|---|
| 1 — EFI System Partition (ESP) | UEFI boot files | 1 GiB | EFI System / FAT32 |
| 2 — Swap | Extra virtual memory when RAM is under pressure | 4 GiB | Linux swap |
| 3 — Root (`/`) | Arch Linux system and files | Remaining space | Linux filesystem / ext4 |

The sizes are examples. With an 8 GiB RAM VM, a 4 GiB swap partition is a reasonable simple setup; it is not a requirement to make swap equal to RAM. Swap is disk space used as memory support, so it is much slower than RAM. It does not replace physical memory.

> [!info] PARTITION ROLES
> - **EFI (ESP):** UEFI firmware needs a FAT-formatted partition from which it can load the boot manager.
> - **Swap:** Linux can move less-active memory pages to this disk area when needed. It is slower than RAM.
> - **Root (`/`):** The main Linux filesystem. System directories, installed programs, configuration and user data live under this filesystem unless separate mounts are created.

### 4.1 Create the partitions with `fdisk`

Start `fdisk` on the disk you identified in Step 3. Replace the example device with the actual disk:

```bash
fdisk /dev/DEVICE
```

Inside `fdisk`, enter these commands one at a time. Press **Enter** after each command:

1. `g` — create a new GPT partition table.
2. `n` — create partition 1. Accept the default partition number and first sector. Enter `+1G` for the last sector.
3. `t` — set partition 1's type. Select **EFI System** (in `fdisk`, the type may be listed as `EFI System`).
4. `n` — create partition 2. Accept the default partition number and first sector. Enter `+4G` for the last sector.
5. `t` — select partition 2 if prompted, then choose **Linux swap** as its type. If `fdisk` asks for a type code, use the menu's listed code rather than guessing.
6. `n` — create partition 3. Accept the default partition number and first sector, then accept the default last sector to use the remaining space.
7. `p` — print the planned partition table and check the sizes and types.
8. `w` — write the partition table to disk and exit.

> [!warning] CHECK BEFORE `w`
> `g` replaces the disk's existing partition table. Do not continue unless `/dev/DEVICE` is definitely the VM's virtual disk. The `w` command commits the changes.

After `fdisk` exits, inspect the result:

```bash
lsblk
```

For a disk such as `/dev/vda`, the three partitions will usually be `/dev/vda1`, `/dev/vda2`, and `/dev/vda3`. For `/dev/sda`, they will usually be `/dev/sda1`, `/dev/sda2`, and `/dev/sda3`. Use the names actually shown by `lsblk`.

### 4.2 Format the partitions and enable swap

Replace the example partition names with the real names from `lsblk`:

```bash
mkfs.fat -F 32 /dev/DEVICE1
mkswap /dev/DEVICE2
mkfs.ext4 /dev/DEVICE3
swapon /dev/DEVICE2
```

What each command does:

- `mkfs.fat -F 32` creates the FAT32 filesystem required by the EFI partition.
- `mkswap` prepares partition 2 to be used as swap space. Do not use `mkfs.ext4` on the swap partition.
- `mkfs.ext4` creates the ext4 filesystem for the root partition.
- `swapon` activates the swap partition in the live installer. This lets `genfstab` record it later when you generate `/mnt/etc/fstab`.

**Check the result:**

```bash
lsblk -f
swapon --show
```

You should see partition 1 as `vfat`, partition 2 as `swap`, and partition 3 as `ext4`. `swapon --show` should list the swap partition as active.

> [!info] IMPORTANT DISTINCTION
> Partitioning creates the boundaries. Formatting prepares a filesystem or swap area inside a partition. `swapon` activates swap for the running environment. These are separate operations.

> [!warning] Historical accuracy
> The partition layout above is the documented layout for this guide. The exact interactive `fdisk` keystrokes are provided as a repeatable procedure; do not assume every keystroke was confirmed in the earlier session unless it appears in the original terminal history.

---

## 05 · Mount the new system

Mount the root partition first, then mount the EFI partition inside it:

```bash
mount /dev/DEVICE3 /mnt
mkdir -p /mnt/boot
mount /dev/DEVICE1 /mnt/boot
```

- `/mnt` is the temporary installation root.
- Mounting the EFI partition at `/mnt/boot` means the installed system's boot files will live in `/boot` after booting.

Check the mount points:

```bash
lsblk
```

The root partition should be mounted at `/mnt` and the EFI partition at `/mnt/boot`. The swap partition is not mounted as a directory; it was activated with `swapon` in Step 4.

> [!info] MOUNTING NOTE
> Mounting connects a filesystem to a directory in the current directory tree. `/mnt` is used as the temporary root of the system being installed. Mounting the EFI partition at `/mnt/boot` makes its contents appear at `/boot` after the installed system starts. Swap is different: it is enabled with `swapon`, not mounted at a directory.

---

## 06 · Install the base system

### 6.1 Install packages

A minimal base installation can be installed with:

```bash
pacstrap -K /mnt base linux linux-firmware nano networkmanager
```

- `pacstrap` installs packages into the new system rooted at `/mnt`.
- `-K` initializes a separate pacman keyring in the target system.
- `base` provides the basic Arch userspace.
- `linux` installs the standard Linux kernel.
- `linux-firmware` provides firmware files for supported hardware.
- `nano` provides a simple terminal text editor.
- `networkmanager` provides network management after installation.

Wait for the package installation to finish without errors.

### 6.2 Generate the filesystem table

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

This records the mounted partitions and the active swap partition so the installed system can use them during startup. `-U` uses filesystem UUIDs for filesystems; `genfstab` also writes the swap entry. `>>` appends the output to the file.

Inspect the result:

```bash
cat /mnt/etc/fstab
```

> [!info] WHY `fstab` MATTERS
> The kernel and early boot process bring up the root filesystem first. The system then uses `/etc/fstab` to know which other filesystems and swap areas should be enabled. UUID-based entries are more stable than relying on device names such as `/dev/vda3`, which can vary between environments.

> [!warning] AVOID DUPLICATE ENTRIES
> If you run the `genfstab` command again, `>>` appends another copy. Inspect the file before repeating it. Do not blindly run the command multiple times.

---

## 07 · Enter the installed system

```bash
arch-chroot /mnt
```

This changes the working root to the new installation. Commands now configure the installed Arch system rather than the temporary live environment.

Your prompt should change to show that you are operating inside the installed system.

> [!info] `chroot` NOTE
> `chroot` changes the apparent root directory for the process and its children. After entering `/mnt`, paths such as `/etc` refer to `/mnt/etc` from the live environment. This lets configuration commands work on the new installation as if it were the running system.

---

## 08 · Configure the system

### 8.1 Set the timezone

For India:

```bash
ln -sf /usr/share/zoneinfo/Asia/Kolkata /etc/localtime
hwclock --systohc
```

- `ln -sf` makes `/etc/localtime` point to the selected timezone file.
- `hwclock --systohc` writes the system time to the hardware clock.

### 8.2 Configure the language

Open the locale list:

```bash
nano /etc/locale.gen
```

Find and uncomment this line by removing the `#` at the beginning:

```text
en_US.UTF-8 UTF-8
```

Save with **Ctrl+O**, press **Enter**, then exit with **Ctrl+X**.

Generate the locale:

```bash
locale-gen
```

Set the default language:

```bash
nano /etc/locale.conf
```

Add:

```text
LANG=en_US.UTF-8
```

Save and exit.

### 8.3 Set the hostname

```bash
nano /etc/hostname
```

Enter:

```text
monkey-d-arch
```

The hostname is the machine's name on the system and network.

### 8.4 Set the root password

```bash
passwd
```

Enter the new password twice. The terminal does not display characters while you type; that is normal.

### 8.5 Enable networking at startup

If `networkmanager` was installed in the `pacstrap` command:

```bash
systemctl enable NetworkManager
```

This enables NetworkManager to start automatically when Arch boots.

> [!info] CONFIGURATION NOTE
> The timezone, locale, hostname and root password define basic system identity and behaviour. Enabling NetworkManager tells systemd to start the network service automatically on later boots; installing a package and enabling its service are separate actions.

---

## 09 · Install and configure systemd-boot

The bootloader used for this installation was **systemd-boot**. Do not substitute Limine in this procedure.

Install it to the EFI System Partition mounted at `/boot`:

```bash
bootctl install
```

This places systemd-boot's EFI program and supporting files on the EFI partition and creates/updates the firmware boot entry.

### 9.1 Find the root partition identifier

Before creating the boot entry, inspect the installed disk identifiers:

```bash
blkid
```

Find the root partition and record its **PARTUUID** if the entry will use `root=PARTUUID=...`.

Important difference:
- `UUID` identifies the filesystem.
- `PARTUUID` identifies the partition in the partition table.

They are not interchangeable. Use the identifier type that matches the boot entry's `root=` option.

### 9.2 Create the boot entry

Create a file under `/boot/loader/entries/`, for example:

```bash
nano /boot/loader/entries/arch.conf
```

A standard entry for the usual Arch kernel and initramfs looks like this:

```text
title   Arch Linux
linux   /vmlinuz-linux
initrd  /initramfs-linux.img
options root=PARTUUID=REPLACE_WITH_CURRENT_PARTUUID rw
```

Replace the placeholder with the **current** root partition's PARTUUID from `blkid`. Do not reuse the historical value in the repair section below.

The `linux` and `initrd` paths assume that the EFI partition is mounted at `/boot` and that the kernel files were installed there. Check that the files exist:

```bash
ls /boot
```

> [!info] BOOT SEQUENCE
> UEFI firmware starts an EFI program from the EFI System Partition. Here, that program is systemd-boot. systemd-boot reads an entry, loads the Linux kernel and initramfs, and passes the kernel command-line options. The `root=` option tells the kernel which partition contains `/`. The initramfs helps prepare and locate that root filesystem before switching into it.

Also check the loader configuration:

```bash
cat /boot/loader/loader.conf
```

A simple configuration can contain:

```text
default arch.conf
timeout 3
editor no
```

`editor no` disables editing boot options from the systemd-boot menu. This is separate from editing the entry file directly through the EFI Shell.

### 9.3 Actual boot problem and repair — EFI Internal Shell

> [!warning] HISTORICAL IDENTIFIER
> The PARTUUID below is the value used in the earlier VM repair. It is included to preserve the exact troubleshooting record, **not** as a value to copy into a fresh installation.

#### What went wrong

The systemd-boot entry contained an unfinished root parameter:

```text
root=UUID=YOUR-ROOT-UUID
```

That text was only a placeholder. The kernel needs a real identifier for the root partition. Because the entry did not point to the actual root partition, Arch could not boot normally.

The boot entry editor in the systemd-boot menu was disabled, so the entry was edited through the VM's **EFI Internal Shell** instead.

#### Repair procedure

1. Restart the VM and enter the firmware interface.
2. Open **EFI Internal Shell**.
3. Switch to the EFI filesystem:

   ```text
   FS0:
   ```

4. Display the filesystem mappings:

   ```text
   map -v -b
   ```

5. List the systemd-boot entry directory:

   ```text
   ls loader\entries
   ```

6. Open the relevant entry file. Replace `<filename>.conf` with the actual file shown by the previous command:

   ```text
   edit loader\entries\<filename>.conf
   ```

7. Find the incorrect `root=` option and replace the placeholder with the recorded root partition PARTUUID:

   ```text
   root=PARTUUID=ee08d9e6-652d-436c-a930-ecd9c8871ffd
   ```

8. Save the file with **F2**, then press **Enter** to confirm.
9. Exit the editor with **F3**.
10. Restart the firmware/VM:

    ```text
    reset
    ```

11. The VM then booted into Arch and reached the root prompt:

    ```text
    [root@monkey-d-arch ~]#
    ```

> [!note] Partition detail from the repair record
> The recorded PARTUUID was associated with partition 3. Verify the partition mapping with `lsblk` and `blkid` on any future installation rather than assuming the same partition number.

#### Why this fixed the boot

The boot entry tells the kernel where the root filesystem is. The placeholder did not identify a real partition. Replacing it with the actual `PARTUUID` gave the kernel a valid partition identifier, allowing it to find and mount the root filesystem.

#### EFI Shell versus Linux terminal

The EFI Internal Shell runs before Linux. It is not a Linux terminal.

| EFI Internal Shell | Linux terminal |
|---|---|
| `FS0:` selects a mapped filesystem | `cd` changes directory |
| `map -v -b` lists firmware filesystem mappings | `lsblk` lists block devices |
| `ls` lists files | `blkid` displays filesystem and partition IDs |
| `edit` edits a text file in the shell | `nano` edits a text file in Linux |
| `reset` restarts the system | `reboot` restarts Linux |

Commands such as `pacman`, `lsblk`, `blkid`, and `systemctl` do not run in the EFI Shell because Linux has not started yet.

> [!info] BOOT SEQUENCE CHECK
> A successful boot means the firmware found the boot manager, the boot manager found the kernel and initramfs, and Linux was able to locate and mount the root filesystem. If one of these links is wrong, the machine may stop before reaching the login prompt.


---

## 10 · Finish installation and reboot

Leave the chroot:

```bash
exit
```

Unmount the installed system:

```bash
umount -R /mnt
```

Then reboot:

```bash
reboot
```

Detach/eject the installation ISO from the VM so it boots from `disk.qcow2`, not back into the live installer. Select the Arch Linux systemd-boot entry if the firmware menu appears.

**Successful result:** Arch starts and reaches a login prompt. The recorded successful root prompt was:

```text
[root@monkey-d-arch ~]#
```

---

## 11 · First steps after boot

After reaching the installed system, update the package database and installed packages:

```bash
pacman -Syu
```

This synchronizes package databases and upgrades installed packages. Review the transaction before confirming it.

Basic navigation commands:

| Command | Meaning |
|---|---|
| `pwd` | Show the current directory |
| `ls` | List visible files and folders |
| `ls -la` | List all entries, including hidden ones, with details |
| `cd /` | Go to the filesystem root |
| `cd /etc` | Go to `/etc` |
| `cd ..` | Move to the parent directory |
| `cd ~` | Go to the current user's home directory |
| `clear` | Clear the terminal display |

---

## 12 · Quick troubleshooting checklist

- **VM boots back into the installer:** Detach the ISO and boot from the virtual disk.
- **No Arch entry appears:** Check that systemd-boot was installed to the mounted EFI partition and that the firmware boot entry exists.
- **Boot entry cannot find the root filesystem:** Boot into a suitable live environment, inspect the actual root partition with `lsblk -f` and `blkid`, then correct the `root=` option. Match `UUID` with UUID or `PARTUUID` with PARTUUID.
- **EFI Shell cannot find `loader\entries`:** Check the mappings from `map -v -b`; the EFI partition may not be `FS0:`. Try the filesystem mapping that corresponds to the EFI partition.
- **A command is not recognized in EFI Shell:** Confirm whether the machine is still in firmware shell. Linux commands only work after booting Linux.
- **Network is unavailable after installation:** Confirm NetworkManager is installed and enabled, then inspect the interface and service from Linux.

> [!success] RECORDED FINAL STATE
> The VM successfully booted into Arch and reached `[root@monkey-d-arch ~]#` after the systemd-boot entry was corrected through EFI Internal Shell. Preserve the working virtual disk and snapshots as recovery points.

---

<div align="center">

`END OF INSTALLATION RECORD`

*Update this note when the actual configuration changes. Keep old repairs as historical records; mark new machine-specific values clearly.*

</div>
