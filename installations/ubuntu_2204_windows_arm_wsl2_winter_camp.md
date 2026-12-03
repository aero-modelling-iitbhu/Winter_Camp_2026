# Ubuntu 22.04 on Windows ARM laptops (WSL2) — AMC Winter Camp 2026

**Aeromodelling Club, IIT (BHU) Varanasi**

This guide installs **Ubuntu 22.04** on a **Windows laptop with an ARM processor** (Qualcomm Snapdragon) using **WSL2**, so you can follow the camp's ROS 2 guide.

> **Is this guide for you?** Only if your Windows laptop has an **ARM-based processor**. Check in **Settings → System → About**:
> - **System type: "ARM-based processor"** (processor name contains *Snapdragon*) → **use this guide**.
> - **System type: "x64-based processor"** (Intel or AMD) → **do not use this guide**. Use the [Ubuntu 22.04 dual-boot guide](ubuntu_2204_windows_dual_boot_winter_camp.md) instead.

---

## 0. Why WSL2 and not dual boot or a virtual machine?

- **Dual boot does not work:** Ubuntu 22.04 does not support Snapdragon laptops. Support for these chips only started arriving in much newer Ubuntu versions, and it is still incomplete.
- **A virtual machine is hard to set up:** Windows Home (which most laptops come with) does not include Microsoft's virtual machine tool, and the popular free virtual machine apps have weak or no support for ARM Windows.
- **WSL2 (Windows Subsystem for Linux) is built into Windows 11.** It runs a real Ubuntu system inside Windows, installs with one command, and shows Linux windows (such as RViz and Gazebo) directly on your Windows desktop.

Nothing on your Windows side is deleted or changed. Ubuntu lives inside Windows like an app.

---

## 1. Requirements

| Item | Requirement |
|---|---|
| Windows | **Windows 11**, fully updated |
| RAM | 8 GB minimum, **16 GB recommended** |
| Free disk space | **At least 40 GB** on the C: drive |
| Internet | A stable connection (several GB will be downloaded) |
| Account | You must be able to run programs **as Administrator** |

---

## 2. Update Windows

**Why:** WSL2 and its graphics support need recent Windows updates.

1. Open **Settings → Windows Update**.
2. Click **Check for updates** and install everything offered.
3. Restart if asked, and repeat until no more updates appear.

---

## 3. Install WSL2 and Ubuntu 22.04

**Where:** Windows **PowerShell as Administrator**. Right-click the **Start** button → **Terminal (Admin)** (or **Windows PowerShell (Admin)**), then click **Yes** when Windows asks for permission.

Run:

```powershell
wsl --install -d Ubuntu-22.04
```

**What it does:** turns on WSL2 and downloads **Ubuntu 22.04** for your ARM processor. Type the name exactly as shown: `Ubuntu-22.04`. Plain `Ubuntu` would install a different (newer) version that the camp does not use.

**Expected:** download and installation progress, ending with a message that the operation was successful and that you need to **restart**.

**Restart your laptop** when it finishes.

> If you see an error mentioning **virtualization** or **Virtual Machine Platform**, see the Troubleshooting section at the end.

---

## 4. First start: create your Ubuntu user

After restarting, a window titled **Ubuntu 22.04** should open by itself. If it does not, open **Ubuntu 22.04** from the **Start** menu.

It finishes installing, then asks:

```text
Enter new UNIX username:
```

1. Type a **username**: lowercase letters only, no spaces (for example `rahul`).
2. Type a **password** and press **Enter**. **Nothing appears on screen while you type the password**; this is normal. Type it again when asked.

**Remember this password.** You will type it every time a command starts with `sudo`.

**Expected:** a prompt like this, which means Ubuntu is ready:

```text
rahul@LAPTOP-NAME:~$
```

---

## 5. Update WSL and confirm it is version 2

**Where:** Windows **PowerShell as Administrator** again.

```powershell
wsl --update
wsl --list --verbose
```

**Why:** `wsl --update` installs the latest WSL, which is what lets Linux programs open windows on your desktop. The second command lists your Linux systems.

**Expected:** a line like this, with **2** in the VERSION column:

```text
  NAME            STATE           VERSION
* Ubuntu-22.04    Running         2
```

If the VERSION shows **1**, run:

```powershell
wsl --set-version Ubuntu-22.04 2
```

---

## 6. Give Ubuntu enough memory

**Why:** later, in the ROS guide, you will **build the ROS–Gazebo bridge from source** (Step 5.1b), which needs several GB of memory. By default, WSL2 may not get enough on laptops with 8 GB of RAM.

**Where:** Windows **PowerShell** (Administrator not needed). This opens Notepad on the WSL settings file:

```powershell
notepad "$env:USERPROFILE\.wslconfig"
```

If Notepad asks whether to create a new file, click **Yes**. Paste in:

```ini
[wsl2]
memory=6GB
swap=8GB
```

- If your laptop has **16 GB of RAM or more**, use `memory=8GB` instead.
- Save the file (**Ctrl + S**) and close Notepad. Make sure it is saved as `.wslconfig`, not `.wslconfig.txt`.

Then restart WSL so the setting takes effect:

```powershell
wsl --shutdown
```

Open **Ubuntu 22.04** from the Start menu again.

---

## 7. Update Ubuntu

**Where:** the **Ubuntu 22.04** window.

```bash
sudo apt update
sudo apt upgrade -y
```

**Why:** installs the latest security and bug fixes. Type your Ubuntu password when asked (it stays invisible).

**Expected:** a list of packages being downloaded and installed, then the prompt returns. This can take several minutes.

---

## ✅ Checkpoint A: confirm your Ubuntu version and processor

**Where:** the **Ubuntu 22.04** window. Paste this whole line and press **Enter**:

```bash
. /etc/os-release; echo "Your system: $PRETTY_NAME ($VERSION_CODENAME)"; if [ "$VERSION_CODENAME" = "jammy" ]; then echo "✅ CORRECT: Ubuntu 22.04 — you can continue with the ROS 2 guide."; else echo "❌ WRONG UBUNTU VERSION: the camp needs Ubuntu 22.04 (jammy). ROS 2 Humble cannot be installed on $VERSION_CODENAME. Reinstall Ubuntu using the 22.04 ISO from releases.ubuntu.com/22.04"; fi
```

**Expected:** `✅ CORRECT: Ubuntu 22.04`. If you see ❌, you installed the wrong version (usually by typing `Ubuntu` instead of `Ubuntu-22.04`). Repeat Step 3 with the exact name.

Then check the processor type:

```bash
uname -m
```

**Expected:** `aarch64`. This means ARM, so in the ROS guide you will use **Step 5.1b** for the bridge.

---

## ✅ Checkpoint B: test that Linux windows open

**Where:** the **Ubuntu 22.04** window.

```bash
sudo apt install -y x11-apps
xeyes
```

**Expected:** a small window with a pair of eyes that follow your mouse opens on your Windows desktop. Close it to continue.

If no window opens, see the Troubleshooting section.

---

## 8. Everyday use

| Task | How |
|---|---|
| Open Ubuntu | Start menu → **Ubuntu 22.04** |
| Open another Ubuntu terminal | Open **Ubuntu 22.04** again from the Start menu, or open a new tab in Windows Terminal |
| See your Ubuntu files in Windows | File Explorer → **Linux** in the left sidebar → **Ubuntu-22.04** → `home` → your username |
| Open the current Ubuntu folder in File Explorer | Run `explorer.exe .` in Ubuntu (note the dot) |
| Shut Ubuntu down completely | Run `wsl --shutdown` in PowerShell |

> Keep your camp work **inside Ubuntu's own folders** (your home folder, `~`), not in Windows folders such as `/mnt/c/...`. Building and running ROS code from Windows folders is much slower.

---

## 9. Next step: install ROS 2

Your Ubuntu is ready. Open the [ROS 2 setup guide](ros2_winter_camp_setup.md) and follow it from **Step 2**, typing all commands in the **Ubuntu 22.04** window.

**Remember:** because your processor is ARM (`aarch64`), use **Step 5.1b** (build the bridge from source) in Step 5, the same as Apple Silicon Mac users.

---

## 10. Troubleshooting

| Problem | Fix |
|---|---|
| Error `0x80370102`, or a message about enabling **virtualization** | Virtualization is turned off. Open **Task Manager → Performance → CPU** and check **Virtualization: Enabled**. If it says Disabled, it must be turned on in the laptop's firmware (UEFI) settings; ask a mentor before changing them. |
| Message: *Please enable the Virtual Machine Platform Windows feature* | Search Start for **Turn Windows features on or off**, tick **Virtual Machine Platform** and **Windows Subsystem for Linux**, click OK, restart, then repeat Step 3. |
| `wsl --install` says the distribution name is not found | Run `wsl --list --online` and use the exact name shown for Ubuntu 22.04 (normally `Ubuntu-22.04`). |
| Checkpoint A shows ❌ (for example `noble` or `resolute`) | The wrong Ubuntu version was installed. In PowerShell, remove it with `wsl --unregister <name>` (this deletes that Linux system and its files), then repeat Step 3 with `Ubuntu-22.04`. |
| Forgot your Ubuntu password | In PowerShell run `wsl -d Ubuntu-22.04 -u root`, then `passwd your-username` to set a new one, then `exit`. |
| `xeyes` (or RViz, Gazebo) does not open a window | In PowerShell run `wsl --update`, then `wsl --shutdown`, then reopen Ubuntu and try again. Make sure Windows is fully updated. |
| Gazebo crashes or shows a black window | In Ubuntu, run `export LIBGL_ALWAYS_SOFTWARE=1`, then start Gazebo again in the same terminal. This is slower but more reliable. |
| `Killed signal terminated program cc1plus` while building in the ROS guide | Ubuntu ran out of memory. Increase `memory=` in `.wslconfig` (Step 6), run `wsl --shutdown`, reopen Ubuntu and repeat the build. |
| No internet inside Ubuntu (for example `Temporary failure resolving`) | Check that Windows itself is online, then run `wsl --shutdown` in PowerShell and reopen Ubuntu. If you use a VPN, disconnect it and try again. |

When asking for help in the Winter Camp WhatsApp group, send a screenshot of the **full** error, the step number, and the output of Checkpoint A.

---

## 11. Final checklist

- [ ] Windows 11 is fully updated.
- [ ] `wsl --list --verbose` shows **Ubuntu-22.04** with VERSION **2**.
- [ ] `.wslconfig` gives Ubuntu enough memory (6–8 GB).
- [ ] Checkpoint A prints **✅ CORRECT: Ubuntu 22.04** and `uname -m` shows **aarch64**.
- [ ] Checkpoint B: the `xeyes` window opens.
- [ ] Next: [ROS 2 setup guide](ros2_winter_camp_setup.md), using **Step 5.1b** for the bridge.
