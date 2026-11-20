# Ubuntu 22.04 Setup on Mac — AMC Winter Camp 2026

> **For IIT (BHU) Aeromodelling Club Winter Camp participants**  
> **Goal:** Run Ubuntu 22.04 inside macOS, without deleting macOS or repartitioning your Mac.  
> **Next step:** After completing this guide, follow the separate ROS 2 + Gazebo installation guide.

## Before you start

**Mac users should use a virtual machine (VM), not the Windows dual-boot guide.** A VM runs Ubuntu in a window on your Mac. Your existing macOS files and operating system remain in place.

You will need:
- A Mac with **at least 8 GB RAM** (16 GB strongly preferred for 3D simulation).
- **At least 60 GB available storage** (80 GB or more preferred).
- A stable internet connection and roughly 1–2 hours for installation.
- A backup of important files, even though the procedure does not repartition your Mac.

> **Simulation warning:** ROS 2 Humble can run on Ubuntu 22.04 ARM64 or AMD64, but **Gazebo Harmonic 3D simulation and ROS–Gazebo integration may be unreliable or slow in a VM**. This is especially important on Apple Silicon. Contact AMC mentors if the simulation test fails; do not change Ubuntu versions or install random Gazebo packages to work around it.

## Optional YouTube tutorials (watch alongside this written guide)

The written instructions below are the **primary reference**. Videos may show different UTM/VMware versions or Ubuntu releases; **always use Ubuntu 22.04 and the correct CPU architecture specified here**, even if a video suggests another version.

### Apple Silicon (M1/M2/M3/M4/M5) — recommended video

**[How to install Ubuntu on Apple Silicon Macs — orailnoor (YouTube)](https://www.youtube.com/watch?v=hWH4n9zB7mk)**

This video demonstrates UTM virtualization, installing Ubuntu ARM Server, adding a graphical desktop, and configuring the VM. It closely matches **Path A** below. Its desktop-installation command may differ from our minimal-desktop command; follow the written guide for the camp's chosen commands.

**[UTM: Install Ubuntu 22 ARM on Apple Silicon — SYSADMIN102 (YouTube)](https://www.youtube.com/watch?v=q_RChUx6Xw8)**

An alternative focused specifically on Ubuntu 22 ARM, UTM, and installing a desktop after the server installation.

### Intel Mac — written guide recommended

Follow **Path B** below for VMware Fusion and Ubuntu 22.04 AMD64. We have not verified a YouTube walkthrough matching this exact Intel Mac + VMware Fusion + Ubuntu 22.04 combination, so we are not linking an unverified video. For additional visual reference, use the [official VMware Fusion documentation](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/fusion-pro.html) alongside the steps here. Screens and menu names may vary by VMware Fusion release.

> **Do not follow a video that installs Ubuntu directly onto the Mac's physical disk.** This camp guide uses a **virtual machine** for both Mac types. Never replace macOS or erase the physical Mac drive.

---

## Step 1 — Identify your Mac

1. Click the **Apple menu ()** in the top-left corner.
2. Select **About This Mac**.
3. Look for **Chip** or **Processor**:
   - **Apple M1, M2, M3, M4, M5 (or their Pro/Max/Ultra variants):** Follow **Path A — Apple Silicon**.
   - **Intel Core i5, i7, i9, Xeon, etc.:** Follow **Path B — Intel Mac**.
4. Check your available storage in **System Settings → General → Storage** (menu names may vary by macOS version).

**Checkpoint:** You know whether your Mac uses Apple Silicon or Intel, and you have enough free storage.

---

# Path A — Apple Silicon (M-series)

## A1 — Download UTM

1. Open the official UTM website: <https://mac.getutm.app/>.
2. Download UTM for macOS and install it by following the on-screen instructions.
3. Open UTM. If macOS asks for permission to open it, review the prompt and allow it if you downloaded it from the official website.

## A2 — Download Ubuntu 22.04 ARM64

1. Open the official Ubuntu 22.04 release archive: <https://cdimage.ubuntu.com/releases/22.04/release/>.
2. Find the **ARM64 server ISO** for Ubuntu 22.04 (filename similar to `ubuntu-22.04.5-live-server-arm64.iso`; point release may vary).
3. Download it to your **Downloads** folder.

**Important:** Apple Silicon requires **ARM64 / aarch64**, **not AMD64 / x86_64**. The ARM64 server ISO installs a command-line Ubuntu system; we will add a desktop in Step A5.

## A3 — Create the Ubuntu virtual machine

1. In UTM, click **Create a New Virtual Machine**.
2. Choose **Virtualize** (not Emulate).
3. Choose **Linux**.
4. Select the downloaded **Ubuntu 22.04 ARM64 server ISO** as the boot image. If offered a boot option such as **Use Apple Virtualization**, use the default Linux virtualization mode appropriate for your UTM version.
5. Suggested resources:
   - **Memory:** 4 GB minimum; 6–8 GB if your Mac has 16 GB or more.
   - **CPU cores:** 4 if available; leave enough resources for macOS.
   - **Virtual disk:** 60 GB or more.
6. Name the VM **AMC-Ubuntu-22.04** and save it.

> VM screens differ slightly across UTM releases. Do not choose an x86 emulation VM or an AMD64 image on an M-series Mac.

## A4 — Install Ubuntu Server inside the VM

1. Start the VM. The Ubuntu installer should appear.
2. Select your language and keyboard layout.
3. Keep the default network settings if networking is detected.
4. When asked about storage, choose **Use an entire disk** **only after confirming the listed disk is the VM's virtual disk** (roughly the size you assigned in A3). This does **not** refer to your Mac's physical SSD when running inside the correctly configured UTM VM.
5. Create a username and password. **Write down the password securely.**
6. Skip optional Ubuntu Pro and SSH server installation unless mentors request them.
7. Finish installation and select **Reboot Now**.
8. If the installer reappears instead of Ubuntu, shut down the VM, remove/detach the installation ISO from the VM's virtual CD/DVD drive in UTM settings, and start again.
9. Sign in using the Ubuntu username and password you created.

**Checkpoint:** You can log in to an Ubuntu text terminal inside the VM.

## A5 — Install the Ubuntu desktop

Run these commands **one at a time** in the Ubuntu VM terminal:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y ubuntu-desktop-minimal
sudo reboot
```

- `sudo` requests administrator permission; enter your Ubuntu password when prompted (the password may not appear while typing).
- `apt update` refreshes package information.
- `apt upgrade` installs available updates.
- `ubuntu-desktop-minimal` adds a graphical desktop without the full set of optional applications.

After rebooting, you should see a graphical Ubuntu login screen. Log in.

**Checkpoint:** Ubuntu opens to a desktop, and the mouse and keyboard work.

## A6 — Check internet and system architecture

Open **Terminal** inside Ubuntu (search for Terminal in the application menu) and run:

```bash
lsb_release -a
uname -m
ping -c 3 ubuntu.com
```

Expected results:
- Ubuntu version: **22.04**.
- Architecture: **aarch64**.
- `ping` receives replies. If it does not, test opening a website in the Ubuntu browser; some networks block ping.

**Path A complete.** Continue to the **Final checklist** below.

---

# Path B — Intel Mac

## B1 — Download a virtualization app

For Intel Macs, use a compatible release of **VMware Fusion**:

- Official product information: <https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion>

Download and install the version compatible with your macOS release. If the current release does not support your older Intel Mac/macOS version, **ask AMC mentors** rather than downloading an installer from an untrusted website.

## B2 — Download Ubuntu 22.04 AMD64

1. Open the official Ubuntu 22.04 download archive: <https://releases.ubuntu.com/22.04/>.
2. Download the **64-bit PC (AMD64) desktop ISO** (filename similar to `ubuntu-22.04.5-desktop-amd64.iso`).
3. Save the ISO in Downloads.

**Important:** Intel Macs need **AMD64 / x86_64**, not ARM64.

## B3 — Create a VMware Fusion virtual machine

1. Open VMware Fusion and choose to create a **new virtual machine**.
2. Select the downloaded Ubuntu 22.04 desktop ISO as the installation source.
3. Choose **Linux → Ubuntu 64-bit** if prompted for an operating system.
4. Suggested VM resources:
   - **RAM:** 4 GB minimum; 6–8 GB if the Mac has sufficient memory.
   - **CPU:** 2–4 virtual cores.
   - **Virtual disk:** 60 GB or more.
5. Save the VM as **AMC-Ubuntu-22.04**.
6. Start the VM.

> Interface names may vary with the VMware Fusion version. Leave graphics acceleration at the default initially; Gazebo performance will be tested separately.

## B4 — Install Ubuntu Desktop

1. At the Ubuntu welcome screen, choose **Install Ubuntu**.
2. Choose your language and keyboard layout.
3. Select **Normal installation** or the default installation type available in your installer. Downloading updates during installation is optional.
4. At **Installation type**, select **Erase disk and install Ubuntu** **only after verifying that you are inside the VMware virtual machine and the target is its virtual disk**. This erases the **VM's virtual disk**, not the physical Mac drive, when the VM has been correctly configured.
5. Choose your time zone.
6. Create your Ubuntu username and password.
7. Wait for installation, then restart when prompted.
8. If the installer starts again, disconnect the ISO from the virtual CD/DVD drive and reboot the VM.
9. Log in to Ubuntu.

**Checkpoint:** Ubuntu opens to a desktop inside VMware Fusion.

## B5 — Verify Ubuntu

Open Terminal inside Ubuntu and run:

```bash
lsb_release -a
uname -m
ping -c 3 ubuntu.com
```

Expected results:
- Ubuntu version: **22.04**.
- Architecture: **x86_64**.
- Internet works (or a website opens in the Ubuntu browser if ping is blocked).

**Path B complete.** Continue to the **Final checklist** below.

---

# Common problems and fixes

| Problem | What to try |
|---|---|
| Ubuntu installer starts again after reboot | Shut down the VM and detach the Ubuntu ISO from its virtual CD/DVD drive. |
| VM is extremely slow | Close heavy macOS applications; reduce VM memory/CPU allocation if macOS is starved of resources. |
| Ubuntu has no internet | Confirm macOS internet works; check the VM's network adapter is enabled and set to its default shared/NAT mode. |
| Ubuntu screen is small | Check display settings and available guest integration options in your virtualization software. |
| Ubuntu asks for a password in Terminal but nothing appears | This is normal; type the password and press Enter. |
| `sudo apt update` fails | Check network access, verify Ubuntu is 22.04, then share the exact error with a mentor. |
| Gazebo window is blank, crashes, or is very slow | VM graphics acceleration may be limited. Stop and ask an AMC mentor; do not blindly change graphics drivers or install other Gazebo versions. |
| Mac has only 8 GB RAM | Basic ROS exercises may work with a 4 GB VM, but 3D simulation may be impractical. Ask about an alternative lab computer. |

## What **not** to do

- Do **not** follow the Windows dual-boot partitioning instructions on a Mac.
- Do **not** erase or repartition the Mac's physical internal disk.
- Do **not** install an AMD64 ISO on Apple Silicon, or an ARM64 ISO on Intel.
- Do **not** install a different Ubuntu or Gazebo version without mentor approval.
- Do **not** assume that Ubuntu booting successfully means Gazebo 3D simulation will work.

# Final checklist — Before Week 2

- [ ] I identified my Mac as Intel or Apple Silicon.
- [ ] I installed Ubuntu **22.04** in a VM, without changing macOS partitions.
- [ ] I can log in to the Ubuntu desktop.
- [ ] I can open Ubuntu Terminal.
- [ ] `lsb_release -a` reports Ubuntu 22.04.
- [ ] `uname -m` reports `x86_64` (Intel) or `aarch64` (Apple Silicon).
- [ ] Ubuntu has internet access.
- [ ] I have at least 20 GB free **inside Ubuntu** for subsequent ROS packages and exercises.
- [ ] I know my Ubuntu password.

To check free space inside Ubuntu:

```bash
df -h /
```

Look at the **Avail** column for the `/` filesystem.

**You're ready for the next guide:** *ROS 2 Humble + Gazebo Harmonic Setup*. Your AMC mentors should test the specific ROS–Gazebo exercise on both VM types before requiring it from all Mac attendees.

---

## Official references

- [UTM for Mac](https://mac.getutm.app/)
- [Ubuntu 22.04 ARM64 release images](https://cdimage.ubuntu.com/releases/22.04/release/)
- [Ubuntu 22.04 AMD64 desktop release images](https://releases.ubuntu.com/22.04/)
- [VMware Fusion](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion)
- [ROS 2 Humble documentation](https://docs.ros.org/en/humble/)
- [Gazebo documentation](https://gazebosim.org/docs/harmonic/)

*AMC Winter Camp 2026 · Mac Ubuntu Setup Guide*
