# Ubuntu 22.04 LTS + Windows Dual-Boot Installation Guide

**Aeromodelling Club, IIT (BHU) — Winter Camp 2026**  
**For:** Windows 10/11 users with an Intel or AMD 64-bit PC  
**Goal:** Keep Windows, install Ubuntu 22.04 LTS alongside it, and choose either operating system when starting your laptop.

> **Read before beginning:** Installing a second operating system changes disk partitions and boot settings. Mistakes can cause data loss or prevent Windows from booting. **Back up your important files first.** If any screen differs from this guide, **stop and ask a club mentor** instead of guessing. Do not select any option that erases the disk.

> ### ⬇️ Download Ubuntu **22.04** (Intel/AMD laptops)
> **[Click here to download ubuntu-22.04.5-desktop-amd64.iso](https://releases.ubuntu.com/22.04/ubuntu-22.04.5-desktop-amd64.iso)** (about 4.8 GB)
>
> Do **not** download 24.04 or 26.04, even though Ubuntu's main website offers them first. The camp's ROS 2 Humble works only on **22.04**. Check that the file name starts with `ubuntu-22.04`.

## Choose how you want to follow this guide

**Option A — Watch a video while following the written checkpoints.**

**Recommended video:** [Dual Boot Workstation — Windows 11 & Ubuntu 22.04, DroneBot Workshop](https://www.youtube.com/results?search_query=DroneBot+Workshop+Dual+Boot+Workstation+Windows+11+Ubuntu+22.04). This is a detailed ~51-minute walkthrough specifically covering **Windows 11 and Ubuntu 22.04**. The creator also provides [an accompanying written article](https://dronebotworkshop.com/dual-boot/). Useful chapters:

| Video time | What to watch |
|---|---|
| 09:47 | Obtaining installation files |
| 13:40 | Making a bootable USB |
| 19:58 | BIOS/UEFI settings |
| 26:20 | Preparing Windows and disk space |
| 32:44 | Installing Ubuntu 22.04 |
| 37:07 | Bootloader options |
| 39:23 | Using both operating systems |

**Alternative shorter video:** [How to Dual Boot Ubuntu and Windows 11 — Ksk Royal](https://www.youtube.com/watch?v=UUh6v08UPlc) (published December 2025). It covers shrinking Windows partitions, encryption, USB preparation, installation and boot selection. **It does not specifically target Ubuntu 22.04**, so use the ISO and safety instructions in this written guide rather than copying its Ubuntu-version choices.

> **Videos are visual aids, not permission to click through unfamiliar disk screens.** Hardware and installer screens vary. If a video differs from the written safety checks below, follow the written guide and ask a mentor. Never select *Erase disk and install Ubuntu*.

**Option B — No video required.** Follow Sections 0–15 below in order. Every action is described in writing, and each checkpoint tells you when it is safe to continue. Keep this page open on your phone while the laptop restarts.

---

## 0. Is dual boot right for you?

Dual boot is recommended if you have a Windows laptop with sufficient free disk space and are comfortable following system setup instructions. Ubuntu runs directly on your hardware, which is useful for ROS 2 and simulation. It is **not mandatory**: if your device is managed by your institution, storage is limited, or you cannot safely change its disk partitions, contact a mentor about an alternative.

**This guide is NOT for:** Apple Silicon Macs, Intel Macs, ARM-based Windows laptops, or systems that already have complex Linux/multi-boot configurations. Ask a mentor for a separate setup route.

### What you need

- A Windows 10 or 11 laptop with an **Intel/AMD x86-64 processor**.
- **8 GB RAM recommended** for later simulation (4 GB may work for basic Ubuntu/ROS but is limiting).
- **At least 60 GB unallocated for Ubuntu; 80–100 GB is better** if you can spare it. Keep enough free space for Windows too.
- An **empty 8 GB or larger USB flash drive**. Creating installation media erases it.
- A stable internet connection and charger connected throughout installation.
- A second device (phone) to read this guide while the laptop restarts.
- Your Windows account credentials, and access to any BitLocker/device-encryption recovery key.

**Expected duration:** About 1–3 hours, depending on download speed, hardware and troubleshooting. Do not start immediately before a class or deadline.

## 1. Back up Windows before changing anything

1. Copy your important folders (Desktop, Documents, Downloads, Pictures, projects and any other important files) to external storage or a trusted cloud account.
2. Open a few copied files to **verify that the backup works**.
3. If your laptop belongs to an organization or has managed security policies, **ask its administrator before proceeding**.
4. Keep your laptop plugged in. Disconnect nonessential external drives to avoid choosing the wrong disk during installation; keep only the installer USB when needed.

**Checkpoint:** You can access your important files from somewhere other than the laptop's internal drive.

## 2. Check Windows system information

### 2.1 Confirm processor architecture

Open **Settings → System → About** and look for **System type**. It should say something like **64-bit operating system, x64-based processor**. If it says ARM-based, stop: this guide is not applicable.

### 2.2 Check whether Windows uses UEFI

1. Press **Win + R**, type `msinfo32`, press Enter.
2. Find **BIOS Mode**.
3. Ideally it says **UEFI**. Record what it says.

This guide assumes an existing **UEFI Windows installation**. If it says **Legacy**, stop and ask a mentor for guidance; do not switch firmware modes at random.

### 2.3 Inspect the disk, without modifying it

1. Press **Win + X → Disk Management** (or search for **Create and format hard disk partitions**).
2. Locate the main Windows partition, usually **C:**, and note which physical disk contains it.
3. Look for small **EFI System**, **Recovery**, and possibly **MSR** partitions. **Do not delete, format, or resize these manually.**
4. If you have multiple internal disks or unusual partition layouts, ask a mentor to check your setup.

**Checkpoint:** You have confirmed x64 + UEFI and identified your Windows C: drive.

## 3. Check BitLocker / Device Encryption — important

Windows 11 (and some Windows 10 devices) may use **BitLocker** or **Device Encryption**. Changing boot configuration can trigger a recovery-key prompt, and Ubuntu's installer may not be able to safely resize an encrypted Windows partition.

1. In Windows, search for **Manage BitLocker**, or go to **Settings → Privacy & security → Device encryption** (the exact screen depends on your edition).
2. Check the encryption status for the Windows drive.
3. **If encryption is enabled, locate and safely save your recovery key before doing anything else.** For personal Microsoft accounts, see [Find your BitLocker recovery key](https://support.microsoft.com/windows/find-your-bitlocker-recovery-key-6b71ad27-0b89-49c0-9b5e-3b6d5b5f0b36). Organizational devices may have keys held by IT.
4. **If encryption is enabled, turn it off before partitioning.** Only after the key is saved: in **Settings → Privacy & security → Device encryption**, switch it **Off**, or in **Manage BitLocker** choose **Turn off BitLocker**. Suspending protection is **not** enough.
5. **Wait for decryption to finish.** It can take from a few minutes to a few hours, so keep the charger connected. To check, open **PowerShell as administrator** and run `manage-bde -status C:`. Continue only when it shows **Fully Decrypted**.
6. If you cannot obtain the recovery key, or cannot turn encryption off (common on college or work laptops), **stop** and ask a mentor.

> **Never share your recovery key in a public form, GitHub issue, or club chat.** A mentor can help without needing the key itself.

**Checkpoint:** Either encryption was never enabled, or you saved your recovery key, turned encryption off and `manage-bde -status C:` shows **Fully Decrypted**. You can turn it back on after both Windows and Ubuntu start correctly.

## 4. Make space for Ubuntu from inside Windows

**Do this in Windows Disk Management, not by deleting partitions in the Ubuntu installer.**

1. Open **Disk Management**.
2. Right-click the large **C:** partition → **Shrink Volume**.
3. Enter the amount to shrink in **MB**. Suggested examples:
   - 60 GiB ≈ **61,440 MB** (minimum target for this camp).
   - 80 GiB ≈ **81,920 MB** (recommended).
   - 100 GiB ≈ **102,400 MB** (comfortable).
4. Click **Shrink** and wait.
5. You should see a block marked **Unallocated** of approximately the requested size.
6. **Leave it unallocated. Do not create a new Windows volume, format it, or assign it a drive letter.**

If Windows cannot shrink enough, do **not** delete recovery partitions or use random partition tools. Free up files in Windows and ask a mentor if the limit remains too small.

**Checkpoint:** Disk Management shows the intended amount of **Unallocated** space and Windows still works normally.

## 5. Download the correct Ubuntu ISO

Use **Ubuntu 22.04 LTS (Jammy Jellyfish), Desktop, AMD64/x86-64** — not Ubuntu 24.04, 26.04, or ARM64.

1. Download the ISO with this direct link: **[ubuntu-22.04.5-desktop-amd64.iso](https://releases.ubuntu.com/22.04/ubuntu-22.04.5-desktop-amd64.iso)**.
2. If the link stops working, open the [official Ubuntu 22.04 release page](https://releases.ubuntu.com/22.04/) and choose the **desktop AMD64** ISO whose name starts with `ubuntu-22.04`.
3. Wait for the download to finish completely. The ISO is several gigabytes.
4. **Recommended integrity check:** On the release page, obtain the official `SHA256SUMS` file. In PowerShell, run:

   ```powershell
   Get-FileHash "C:\path\to\ubuntu-22.04.x-desktop-amd64.iso" -Algorithm SHA256
   ```

   Replace the example path with your actual downloaded file. Compare the full hash with the matching ISO entry in the official `SHA256SUMS` file. If it differs, **do not use that download**.

**Checkpoint:** You have the Ubuntu 22.04 Desktop AMD64 ISO, ideally with its checksum verified.

## 6. Create a bootable Ubuntu USB

We recommend **Rufus** for Windows.

1. Download Rufus from its [official website](https://rufus.ie/).
2. Plug in the USB drive. **Everything on this USB will be erased.**
3. Open Rufus. Under **Device**, carefully select the intended USB drive — not an external drive containing important data.
4. Under **Boot selection**, choose the Ubuntu ISO you downloaded.
5. For the UEFI setup covered here, select **GPT** as the partition scheme and **UEFI (non CSM)** as the target system, if those choices are shown.
6. Leave other settings at their defaults unless the tool requires a choice.
7. Click **Start**, read the warnings and confirm only after checking the correct USB is selected. If Rufus asks about ISO mode versus DD mode, try its recommended/default ISO mode first.
8. Wait until Rufus says **READY**, then safely eject the USB.

### If Rufus says “Revoked UEFI bootloader detected”

This is a **warning, not an error**, and you can see it with the official Ubuntu 22.04.5 ISO. It means a fully updated laptop with Secure Boot on may show **“Security Violation”** when starting from the USB.

1. Make sure your ISO came from the [official release page](https://releases.ubuntu.com/22.04/) and that its checksum matches (Step 5). If it does not match, delete it and download again.
2. Click **OK** and continue creating the USB.
3. Only if **“Security Violation”** appears when you boot the USB: turn **Secure Boot off** in the BIOS/UEFI settings and try again. Save your BitLocker recovery key first.
4. After installing, run `sudo apt update && sudo apt upgrade` in Ubuntu, then try turning Secure Boot back on. If Ubuntu no longer starts, turn it off again.

Do **not** switch to Ubuntu 24.04 to avoid this warning: the camp needs 22.04.

**Checkpoint:** You have a bootable Ubuntu installer USB.

## 7. Prepare Windows for reboot

### 7.1 Disable Windows Fast Startup

Fast Startup can leave Windows filesystems in a hibernated state, causing problems when accessing shared Windows drives from Ubuntu.

1. Search Windows for **Control Panel** → **Power Options**.
2. Choose **Choose what the power buttons do**.
3. Click **Change settings that are currently unavailable**, if present.
4. Uncheck **Turn on fast startup (recommended)**, if present.
5. Save changes.

If you cannot find the setting, ask a mentor; it may already be disabled.

### 7.2 Understand Secure Boot and storage-controller settings

- **Do not disable Secure Boot by default.** Ubuntu 22.04 normally supports UEFI Secure Boot; special third-party drivers may require additional steps. If you see “Security Violation” when booting the USB, follow the note at the end of Step 6.
- **Do not change SATA mode, Intel RST/RAID, or VMD settings blindly.** Changing them can prevent Windows from booting. If the Ubuntu installer cannot see your internal disk or warns about Intel RST, **stop and contact a mentor**. The fix is device-specific and may require preparing Windows first.

### 7.3 Shut down Windows fully

Save your work and perform a full shutdown. You can use **Shift + Shut down** from the Windows power menu. Connect the Ubuntu USB before starting the laptop again.

## 8. Boot the laptop from the USB

1. Turn on the laptop and open its **one-time boot menu**. The key varies by manufacturer (commonly **F12, F9, F10, Esc, or F8**). The startup screen or laptop manual will show the correct key.
2. Choose the entry for the USB that begins with **UEFI:**, if the menu shows multiple entries.
3. When the Ubuntu menu appears, choose **Try or Install Ubuntu**.
4. If the USB does not appear, restart and check the USB creation steps; do not change random firmware settings.

### Test Ubuntu before installing

When available, choose **Try Ubuntu** first. Check that the display, keyboard, touchpad, Wi-Fi and basic graphics work. A few hardware drivers may need attention later; if major hardware does not work, ask a mentor before installing.

**Checkpoint:** You can reach the Ubuntu live desktop from the USB.

## 9. Install Ubuntu alongside Windows — most important section

> **Critical:** Read every installer screen. Screens and wording may vary slightly between Ubuntu 22.04 point releases. **Never choose “Erase disk and install Ubuntu.”**

1. On the live desktop, open **Install Ubuntu 22.04 LTS**.
2. Choose your language and keyboard layout. Test typing in the keyboard field.
3. Connect to Wi-Fi if available.
4. When asked about installation type, **Normal installation** is fine for beginners. You may choose to download updates and install third-party drivers if offered and appropriate; this may increase installation time.
5. At **Installation type**, look for **Install Ubuntu alongside Windows Boot Manager**.
   - If it appears and clearly identifies your Windows installation, this is usually the simplest option. Review the proposed disk changes and confirm that Windows will be preserved.
   - If it does **not** appear, **stop and ask a mentor**. Do not select **Erase disk** or attempt manual **Something else** partitioning without supervision.
6. If the installer offers a size slider, allocate the intended free space to Ubuntu. Confirm that it is **not** proposing to erase Windows or another disk.
7. If prompted for a disk, verify that you have selected the correct **internal drive** and not the installer USB or another storage device.
8. Read the **final summary of partition changes** carefully. If you see formatting/deleting of your Windows C: partition, an unfamiliar disk, or any other unexpected change, **cancel**.
9. Choose your time zone (for IIT BHU, **Kolkata / India Standard Time**).
10. Enter your name, a simple computer name, a username and a **strong password**. Save the password securely; you will need it for installing ROS packages.
11. Start the installation and wait. Do not unplug the charger or force a shutdown.
12. When prompted, click **Restart Now**. Remove the USB **only when instructed** and press Enter if requested.

### What if you only see “Erase disk” or “Something else”?

**Stop.** This can happen due to encryption, Intel RST/VMD, UEFI/Legacy mismatch, unusual partition layouts, or installer detection issues. A mentor should inspect the disk layout and choose the correct safe approach. **Never use Erase disk to make the installation proceed.**

**Checkpoint:** Installation finishes without warnings about unexpected disk erasure.

## 10. First reboot: choose Ubuntu or Windows

After reboot, many laptops show a **GRUB** boot menu with entries such as **Ubuntu** and **Windows Boot Manager**. Choose **Ubuntu** to finish setup.

If the menu does not appear:

- Some devices boot directly into Ubuntu or Windows due to UEFI boot order.
- Use your laptop's **one-time boot menu** to see whether an **ubuntu** boot entry exists.
- **Do not delete Windows boot entries, format EFI partitions, or run random boot-repair commands.** Ask a mentor to inspect the UEFI boot order safely.

Log in to Ubuntu using the password you created.

## 11. Update Ubuntu and confirm the version

Open Terminal with **Ctrl + Alt + T** and run each command separately:

```bash
lsb_release -a
```

You should see **Ubuntu 22.04** (the point release may vary).

```bash
sudo apt update
```

This refreshes the package lists. When prompted, type your Ubuntu password; **nothing appears on screen while typing the password**, which is normal.

```bash
sudo apt upgrade -y
```

This installs available updates. Wait until it finishes. Reboot if prompted.

**Do not run `do-release-upgrade`**: the Winter Camp ROS 2 Humble guide targets **Ubuntu 22.04**, not a newer Ubuntu release.

## 12. Verify both operating systems — required

1. Restart and boot **Ubuntu**. Confirm you can log in, connect to Wi-Fi, open Terminal, and run `lsb_release -a`.
2. Restart again and boot **Windows Boot Manager** using GRUB or your firmware boot menu.
3. Confirm Windows signs in normally and your files are present.
4. If Windows asks for a BitLocker recovery key, use **your own securely stored key**. Do not post it publicly. If you cannot unlock Windows, stop and seek help.
5. Restart once more into Ubuntu.

**Checkpoint:** Both Windows and Ubuntu boot and your important files remain accessible.

## 13. Common problems and safe next steps

| Symptom | What it might mean | What to do |
|---|---|---|
| USB does not appear in boot menu | USB creation or firmware boot selection issue | Recheck Rufus, USB port, and manufacturer boot-menu instructions |
| Installer does not detect Windows | Encryption, firmware mode mismatch, unusual layout | **Stop; do not erase disk**. Ask a mentor |
| Installer cannot detect internal SSD | Intel RST/RAID/VMD or storage-driver issue | **Stop**. Do not change storage-controller mode without a Windows-safe procedure |
| Only “Erase disk” appears | Windows not detected or unsupported layout | **Stop**. Do not continue with erase |
| Ubuntu screen is black or frozen | Graphics-driver/boot issue | Photograph the error and ask a mentor; avoid random boot flags |
| Laptop boots straight to Windows | UEFI boot order may prefer Windows | Try one-time boot menu for `ubuntu`; ask mentor if missing |
| Laptop boots straight to Ubuntu | GRUB may be hidden or boot order changed | Use one-time boot menu for Windows; ask mentor to inspect |
| Windows requests recovery key | Boot environment changed | Use your saved BitLocker key; do not share it |
| Wi-Fi or touchpad fails in Ubuntu | Missing hardware-specific drivers | Record laptop model and issue; contact mentor |
| Not enough room to shrink C: | Windows has unmovable files or insufficient free space | Free space; do not delete EFI/Recovery partitions |

## 14. Final checklist before starting ROS 2

- [ ] I backed up my important Windows files and verified the backup.
- [ ] I confirmed my laptop is x64 and uses UEFI.
- [ ] I checked BitLocker/device encryption, saved my recovery key, and turned encryption off (**Fully Decrypted**) before partitioning.
- [ ] I left at least 60 GB for Ubuntu (80–100 GB preferred).
- [ ] I installed **Ubuntu 22.04 LTS**, not a different release.
- [ ] Ubuntu boots, Wi-Fi works, and I can open Terminal.
- [ ] Windows still boots and my files are present.
- [ ] `lsb_release -a` reports Ubuntu 22.04.
- [ ] `sudo apt update` and `sudo apt upgrade -y` completed successfully.

**All boxes checked?** You're ready for the separate **Week 2: ROS 2 Humble + Gazebo Harmonic Setup Guide**.

## 15. How to ask for help

If you get stuck, **stop before making disk or firmware changes**. Send a mentor:

1. Your laptop **brand and model** (not its serial number).
2. Which numbered step you reached.
3. A **photo or screenshot of the error screen**, hiding personal information and recovery keys.
4. Whether Windows still boots.
5. Whether you are using Windows 10 or 11, and whether BitLocker/device encryption is enabled (**never share the key**).

A mentor can then help you choose the safest next step.

---

### Official resources

- [Ubuntu 22.04 official ISO downloads](https://releases.ubuntu.com/22.04/)
- [Ubuntu Desktop installation tutorial](https://ubuntu.com/tutorials/install-ubuntu-desktop)
- [Rufus official website](https://rufus.ie/)
- [Microsoft: Find your BitLocker recovery key](https://support.microsoft.com/windows/find-your-bitlocker-recovery-key-6b71ad27-0b89-49c0-9b5e-3b6d5b5f0b36)

*Guide prepared for Winter Camp 2026. A club member should test these steps on a representative Windows 11 UEFI laptop before publication. Device firmware and installer screens vary.*
