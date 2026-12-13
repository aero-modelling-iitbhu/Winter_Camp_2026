# ROS 2 & Gazebo Setup Guide — AMC Winter Camp 2026

**Week 2 · Aeromodelling Club, IIT (BHU) Varanasi**  
**Goal:** Install Ubuntu 22.04, ROS 2 Humble, Gazebo Harmonic, and the ROS–Gazebo bridge; verify that everything works before starting the tasks.

> **Read this first:** Follow the steps **in order**. Copy one command block at a time into the **Ubuntu Terminal** (open it with **Ctrl + Alt + T**). Press **Enter** and wait for the command to finish before moving on. Your password may appear invisible when typed into the terminal; this is normal. If a command fails, **stop and read Troubleshooting** rather than continuing blindly.

## 0. What will you install?

| Tool | Purpose |
| --- | --- |
| **Ubuntu 22.04 LTS (Jammy)** | Linux operating system used for the camp |
| **ROS 2 Humble** | Communication framework for robot software |
| **Gazebo Harmonic** | 3D robot simulation |
| **ROS–Gazebo bridge** | Lets ROS 2 and Gazebo exchange messages |
| **colcon** | Builds ROS 2 projects |

**Important compatibility note:** Humble's default Gazebo integration targets **Gazebo Fortress**, not Harmonic. This camp deliberately uses **Gazebo Harmonic**, so we install the special `ros-humble-ros-gzharmonic` package from the Gazebo repository. **Do not install** `ros-humble-ros-gz`, `ros-humble-gazebo-ros`, or Gazebo Classic for this guide. If you already have another Gazebo installation, ask a mentor before changing packages.

> **Apple Silicon Mac users (M1/M2/M3/M4):** Ubuntu, ROS 2 and Gazebo Harmonic all install normally on your Mac (Steps 1–4). Only the ROS–Gazebo bridge package (`ros-humble-ros-gzharmonic`) is not published for ARM64, so in Step 5 you **build the bridge from source** using **Step 5.1b** instead of Step 5.1. It takes about 30–60 minutes, mostly waiting.

### Before starting: checklist

- [ ] Laptop plugged into power, reliable Wi-Fi, and administrator (`sudo`) access
- [ ] **8 GB RAM or more recommended** (16 GB preferable for virtual machines and simulations)
- [ ] **At least 50 GB free disk space** for an Ubuntu installation; allow extra for projects
- [ ] Back up important files **before** changing partitions or installing a second OS
- [ ] About **1–2 hours** for downloads and installation, potentially longer on slow networks

## 1. Get Ubuntu 22.04 running

**Already using Ubuntu 22.04?** Skip to **Step 2**. **Ubuntu 24.04 or 26.04 is not interchangeable** with the version required by this guide. Do not try to install Humble packages on those versions.

### Windows laptop — choose one option

> ### ⬇️ Download Ubuntu **22.04** (Intel/AMD laptops, for dual boot or a virtual machine)
> **[Click here to download ubuntu-22.04.5-desktop-amd64.iso](https://releases.ubuntu.com/22.04/ubuntu-22.04.5-desktop-amd64.iso)** (about 4.8 GB)
>
> Do **not** download 24.04 or 26.04, even though Ubuntu's main website offers them first. The camp's ROS 2 Humble works only on **22.04**. Check that the file name starts with `ubuntu-22.04`.

**Option A: Dual boot (best native performance).** Install Ubuntu alongside Windows, then choose the OS when your laptop starts. This changes disk partitions and boot configuration, so **back up your files**, ensure you have the Windows recovery/BitLocker key if applicable, and ask a mentor for help if you have never partitioned a disk. Follow Ubuntu's [official desktop installation tutorial](https://ubuntu.com/tutorials/install-ubuntu-desktop) and select the **Ubuntu 22.04 LTS** image specifically from [Ubuntu 22.04 releases](https://releases.ubuntu.com/22.04/). Do not erase Windows accidentally.

**Option B: Virtual machine (no disk partitioning).** Use [Ubuntu's VirtualBox tutorial](https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox) and select the **Ubuntu 22.04 LTS** ISO. If your computer has enough memory, allocate **at least 4 GB RAM** (preferably 8 GB), **2–4 CPU cores**, **50 GB dynamically allocated disk**, and enable supported 3D acceleration. Gazebo may be slow or fail to display correctly in a VM; use native Ubuntu if simulation performance is inadequate.

**Not recommended:** WSL as the default camp setup, because GUI and GPU behavior may vary. Participants already experienced with WSL can ask a mentor about it.

### Intel-based Mac

A Linux VM may work; use an **Ubuntu 22.04 amd64** image and a virtualization application compatible with your macOS version. Gazebo GUI acceleration can be limited. Ask a mentor if the VM has graphics problems.

### Apple Silicon Mac (M1/M2/M3/M4 and later)

Use a VM application such as [UTM](https://mac.getutm.app/) with an **Ubuntu 22.04 ARM64** image. **Do not use the amd64 ISO.** Obtain an appropriate ARM64 Ubuntu 22.04 image from the [Ubuntu Jammy ARM64 image archive](https://cdimage.ubuntu.com/releases/22.04/release/), following UTM's documentation. Apple Silicon users should **confirm with a mentor that their Ubuntu ARM64 VM and Gazebo graphics work before proceeding**: the software architecture and graphics behavior differ from standard x86_64 laptops. We do not promise identical GUI performance on all Macs.

**VM settings for Apple Silicon:** give the VM **at least 6 GB of RAM (8 GB if your Mac has 16 GB or more)**, **4 CPU cores** and **at least 60 GB of disk**. Building the bridge in Step 5.1b needs the extra memory. Follow every step as written, except that in **Step 5 you use Step 5.1b** instead of Step 5.1.

### Checkpoint A — confirm your Ubuntu version and architecture

Open **Terminal** in Ubuntu and paste this whole line, then press **Enter**:

```bash
. /etc/os-release; echo "Your system: $PRETTY_NAME ($VERSION_CODENAME)"; if [ "$VERSION_CODENAME" = "jammy" ]; then echo "✅ CORRECT: Ubuntu 22.04 — you can continue with the ROS 2 guide."; else echo "❌ WRONG UBUNTU VERSION: the camp needs Ubuntu 22.04 (jammy). ROS 2 Humble cannot be installed on $VERSION_CODENAME. Reinstall Ubuntu using the 22.04 ISO from releases.ubuntu.com/22.04"; fi
```

**Continue only if it prints ✅ CORRECT.** If it prints ❌ (for example `resolute` = Ubuntu 26.04, or `noble` = Ubuntu 24.04), **stop**: nothing in this guide will install. Reinstall Ubuntu with the 22.04 ISO.

Then check your processor type:

```bash
uname -m
```

`x86_64` = most Windows and Intel laptops. `aarch64` = ARM64 (Apple Silicon Macs); see the Apple Silicon note in Section 0.

## 2. Prepare Ubuntu

### 2.1 Update the system

```bash
sudo apt update
sudo apt upgrade -y
```

This may take several minutes. If Ubuntu asks you to reboot after updates, **reboot now** and reopen Terminal.

### 2.2 Set UTF-8 locale

```bash
sudo apt install -y locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
locale
```

The last command should show UTF-8 locale settings. A locale helps ROS tools handle text correctly.

### 2.3 Enable required Ubuntu repository and utilities

```bash
sudo apt install -y software-properties-common curl gnupg lsb-release git
sudo add-apt-repository -y universe
sudo apt update
```

## 3. Install ROS 2 Humble

### 3.1 Add the official ROS 2 package repository

ROS 2 uses a software repository (a trusted catalog of installable packages). The official `ros2-apt-source` package configures the repository and signing keys.

```bash
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
echo "$ROS_APT_SOURCE_VERSION"
```

The second command must print a release version (something like `1.3.0`). **If it prints nothing, stop and ask a mentor** (the network may be blocking GitHub).

```bash
curl -fL -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo apt install -y /tmp/ros2-apt-source.deb
sudo apt update
```

**If your system reports a conflicting older ROS repository configuration**, do not force the installation or delete random files. Ask a mentor to inspect the existing ROS sources first.

### 3.2 Install ROS and developer tools

```bash
sudo apt install -y ros-humble-desktop ros-dev-tools python3-colcon-common-extensions
```

`ros-humble-desktop` includes ROS 2, RViz, and common examples. `ros-dev-tools` adds the build tools (including colcon and rosdep). The command may download many packages; wait until the Terminal prompt returns.

### 3.2b Set up rosdep

`rosdep` automatically installs the libraries a ROS package needs. You will use it when building task code.

```bash
sudo rosdep init
rosdep update
```

**Expected:** `rosdep update` finishes with a summary of updated sources. If `sudo rosdep init` says the *default sources list file already exists*, that is fine; just run `rosdep update`. Do **not** run `rosdep update` with `sudo`.

### 3.3 Make ROS available in new terminals

```bash
source /opt/ros/humble/setup.bash
```

To load it automatically every time you open a terminal, run:

```bash
grep -qxF 'source /opt/ros/humble/setup.bash' ~/.bashrc || echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
```

Close Terminal and open it again. Check:

```bash
echo $ROS_DISTRO
ros2 --help
```

**Expected:** `humble` and a ROS command help message.

### Checkpoint B — ROS 2 talker/listener test

Open **Terminal 1**:

```bash
ros2 run demo_nodes_cpp talker
```

Leave it running. Open **Terminal 2** (**Ctrl + Alt + T**):

```bash
ros2 run demo_nodes_py listener
```

**Expected:** Terminal 1 prints `Publishing: ...` and Terminal 2 prints `I heard: ...`. This proves two ROS nodes can communicate. Stop each process with **Ctrl + C**.

If `ros2: command not found`, run `source /opt/ros/humble/setup.bash` and retry. If talker/listener do not communicate, check that both terminals use the same ROS environment.

## 4. Install Gazebo Harmonic

**Do not install Gazebo Classic (`gazebo11`) or the default Humble `ros-humble-ros-gz` package.** Gazebo Harmonic is installed from the official Gazebo package repository.

### 4.1 Add Gazebo repository

```bash
sudo apt install -y curl lsb-release gnupg
sudo curl -fL https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
```

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] https://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
sudo apt update
```

### 4.2 Install Gazebo

```bash
sudo apt install -y gz-harmonic
```

### Checkpoint C — launch the simulator

```bash
gz sim -v 4 shapes.sdf
```

**Expected:** A Gazebo window with simple shapes (and a simulation scene). The first launch may take a little longer. Close the simulator window when finished.

If the window is blank, crashes, or is very slow in a VM, see **Troubleshooting**. **Do not add graphics environment variables to `~/.bashrc` unless a mentor advises you to.**

## 5. Connect ROS 2 to Gazebo Harmonic

ROS and Gazebo have different messaging systems. A **bridge** forwards selected messages between them.

### 5.1 Install the Harmonic-specific bridge (Windows/Intel laptops: `x86_64`)

> **Apple Silicon Mac (`uname -m` shows `aarch64`)? Skip this step and follow Step 5.1b.**

```bash
sudo apt update
sudo apt install -y ros-humble-ros-gzharmonic
```

**Why this package?** The default Humble integration is for Gazebo Fortress. The Harmonic-specific package is provided through the Gazebo repository and may conflict with default Fortress integrations. If `apt` proposes **removing ROS desktop, Gazebo, or many unrelated packages**, answer **N** and ask a mentor. Do not blindly approve unexpected package removals.

### 5.1b Apple Silicon Macs only: build the bridge from source

Use this step **only** if `uname -m` shows `aarch64`. The ready-made bridge package does not exist for ARM64, so you download the bridge's source code and compile it for your Mac. This is the official build method from the [`ros_gz` repository](https://github.com/gazebosim/ros_gz/tree/humble).

**1. Download the source code and install its dependencies:**

```bash
source /opt/ros/humble/setup.bash
export GZ_VERSION=harmonic
mkdir -p ~/ros_gz_ws/src
cd ~/ros_gz_ws/src
git clone https://github.com/gazebosim/ros_gz.git -b humble
cd ~/ros_gz_ws
rosdep update
rosdep install -r --from-paths src -i -y --rosdistro humble
```

`export GZ_VERSION=harmonic` tells the build to use Gazebo Harmonic. It **must** be run in the same terminal **before** `rosdep install`. If `rosdep install` offers to install any `ignition-fortress` or `ros-humble-ros-gz` packages, answer **N**: it means `GZ_VERSION` was not set.

**2. Build it (30–60 minutes):**

```bash
export MAKEFLAGS="-j 1"
colcon build --packages-up-to ros_gz_bridge ros_gz_sim ros_gz_image --parallel-workers 1 --executor sequential --cmake-args -DBUILD_TESTING=OFF
```

These settings build one file at a time, so the VM does not run out of memory. **Expected:** the build ends with `Summary: ... packages finished` and no failed packages. Do not close the terminal while it is running.

**3. Load the bridge in every new terminal:**

```bash
grep -qxF 'source ~/ros_gz_ws/install/setup.bash' ~/.bashrc || echo 'source ~/ros_gz_ws/install/setup.bash' >> ~/.bashrc
source ~/ros_gz_ws/install/setup.bash
```

Now continue with Step 5.2 like everyone else.

### 5.2 Verify the bridge package exists

```bash
ros2 pkg list | grep ros_gz
ros2 run ros_gz_bridge parameter_bridge --help
```

**Expected:** Packages including `ros_gz_bridge` appear, and the second command displays usage/help information. It is **normal** for this command to end with `[ros2run]: Process exited with failure 255`. If you can see the usage text above that line, the check has **passed**. If the usage text does not appear, share the exact message with a mentor.

### Checkpoint D — test ROS–Gazebo messages

Open **Terminal 1** and start Gazebo's empty world:

```bash
gz sim -r empty.sdf
```

Open **Terminal 2** and start a bridge from Gazebo simulation clock to ROS 2:

```bash
ros2 run ros_gz_bridge parameter_bridge '/clock@rosgraph_msgs/msg/Clock[gz.msgs.Clock'
```

Open **Terminal 3** and run:

```bash
ros2 topic echo /clock --once
```

**Expected:** A ROS message with `clock` data (seconds and nanoseconds). If nothing appears, confirm Gazebo is running and unpaused. You can inspect the Gazebo topic with `gz topic -l`. Stop the bridge and simulator using **Ctrl + C** when finished.

> **Checkpoint D is important:** Gazebo launching alone does not prove ROS–Gazebo integration works.

## 6. Create your ROS 2 workspace

A **workspace** is a folder where you will create, build, and run your own ROS packages. We will call it `~/wintercamp_ws`.

```bash
mkdir -p ~/wintercamp_ws/src
cd ~/wintercamp_ws
colcon build --symlink-install
```

An empty workspace may build with no packages; that is fine. Once the build succeeds:

```bash
source ~/wintercamp_ws/install/setup.bash
```

**Important:** Source the workspace only **after** a successful build. You can re-run the `source` command whenever you open a new terminal and need packages from this workspace. We intentionally do **not** append the workspace to `~/.bashrc` yet, because beginners may rebuild or change workspaces during camp.

### Optional quick practice: create a Python ROS package

```bash
cd ~/wintercamp_ws/src
ros2 pkg create --build-type ament_python --license Apache-2.0 wintercamp_demo
cd ~/wintercamp_ws
colcon build --symlink-install
source install/setup.bash
ros2 pkg list | grep wintercamp_demo
```

**Expected:** `wintercamp_demo` appears. You have created and built your first ROS package! You will add actual nodes during Week 2.

## 7. Final readiness check

Run these in a fresh Ubuntu Terminal:

```bash
lsb_release -rs
echo $ROS_DISTRO
ros2 pkg list | grep ros_gz_bridge
gz sim --help
colcon --help
```

Expected: Ubuntu `22.04`, ROS `humble`, `ros_gz_bridge` listed, Gazebo command available, and colcon responding. The `--help` commands print usage information; they do not launch a simulation.

**You are ready for Week 2 if every item below is ticked:**

- [ ] **A:** Ubuntu 22.04 detected
- [ ] **B:** ROS talker/listener communicate
- [ ] **C:** Gazebo Harmonic opens a world
- [ ] **D:** ROS receives Gazebo's `/clock` messages
- [ ] Workspace builds successfully



## 8. Troubleshooting — read before asking for help

| Symptom | What to check |
| --- | --- |
| `sudo apt update` lines mention `resolute` or `noble` | You are on Ubuntu 26.04 or 24.04, not 22.04. Run the Checkpoint A command; reinstall Ubuntu 22.04 |
| `echo "$ROS_APT_SOURCE_VERSION"` prints nothing | GitHub could not be reached. Check your internet (try another network or a phone hotspot), then repeat Step 3.1 |
| `ros2: command not found` | Run `source /opt/ros/humble/setup.bash`; confirm ROS installation finished |
| `Unable to locate package ros-humble-desktop` | Check Ubuntu is **22.04**, internet works, and Step 3.1 completed successfully |
| `Unable to locate package ros-humble-ros-gzharmonic` | Check Ubuntu is **22.04** (Checkpoint A), the Gazebo repository was added in Step 4.1, and `sudo apt update` completed. On an **Apple Silicon Mac** (`uname -m` shows `aarch64`) this package does not exist: use **Step 5.1b** instead. Never substitute `ros-humble-ros-gz` |
| Step 5.1b: `c++: fatal error: Killed signal terminated program cc1plus` | The VM ran out of memory. Shut down the VM, increase its RAM in UTM (at least 6–8 GB), start it again, then re-run the `export MAKEFLAGS` and `colcon build` lines from Step 5.1b |
| Step 5.1b: `rosdep install` wants to install `ignition-fortress` or `ros-humble-ros-gz` | Answer **N**. Run `export GZ_VERSION=harmonic` in the same terminal, then run the `rosdep install` line again |
| Step 5.1b: `ros2 pkg list` does not show `ros_gz_bridge` | Run `source ~/ros_gz_ws/install/setup.bash`, or open a new terminal; check the build ended with no failed packages |
| `rosdep update` permission errors | You may have run it with `sudo`. Run `sudo rosdep fix-permissions`, then `rosdep update` without `sudo` |
| `gz: command not found` | Confirm `sudo apt install gz-harmonic` succeeded |
| Gazebo black/blank window or graphics crash | Update graphics drivers; if in a VM, check graphics acceleration settings. Ask a mentor before trying software rendering |
| `colcon: command not found` | Run `sudo apt install python3-colcon-common-extensions` |
| Bridge cannot be found | Check Step 5.1 completed, then open a new terminal and source ROS |
| `/clock` does not appear | Check Gazebo is running, world is unpaused, and the bridge command has no errors |
| `sudo` password appears not to type | Linux hides password characters; type it and press Enter |
| Apt wants to remove many packages | **Cancel** and ask a mentor; do not accept potentially destructive changes |

### What to send your mentor if stuck

Share **(1)** which step failed, **(2)** a screenshot or copy of the **full error**, **(3)** the output of `lsb_release -rs` and `uname -m`, and **(4)** whether you use dual boot, a VM, or an ARM Mac. Never share your password or authentication tokens.

## 9. Official references

- [ROS 2 Humble installation on Ubuntu](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- [Gazebo Harmonic Ubuntu installation](https://gazebosim.org/docs/harmonic/install_ubuntu/)
- [Gazebo–ROS compatibility and Harmonic-specific Humble package](https://gazebosim.org/docs/harmonic/ros_installation/)
- [Ubuntu 22.04 desktop images](https://releases.ubuntu.com/22.04/)
- [Ubuntu desktop installation tutorial](https://ubuntu.com/tutorials/install-ubuntu-desktop)

---

**AMC Winter Camp 2026 · Week 2 — ROS 2**  
*Complete the setup before attempting the Week 2 tasks. When in doubt, stop and ask a mentor instead of running random fixes from the internet.*
