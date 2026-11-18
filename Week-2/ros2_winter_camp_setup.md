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

### Before starting: checklist

- [ ] Laptop plugged into power, reliable Wi-Fi, and administrator (`sudo`) access
- [ ] **8 GB RAM or more recommended** (16 GB preferable for virtual machines and simulations)
- [ ] **At least 50 GB free disk space** for an Ubuntu installation; allow extra for projects
- [ ] Back up important files **before** changing partitions or installing a second OS
- [ ] About **1–2 hours** for downloads and installation, potentially longer on slow networks

## 1. Get Ubuntu 22.04 running

**Already using Ubuntu 22.04?** Skip to **Step 2**. **Ubuntu 24.04 or 26.04 is not interchangeable** with the version required by this guide. Do not try to install Humble packages on those versions.

### Windows laptop — choose one option

**Option A: Dual boot (best native performance).** Install Ubuntu alongside Windows, then choose the OS when your laptop starts. This changes disk partitions and boot configuration, so **back up your files**, ensure you have the Windows recovery/BitLocker key if applicable, and ask a mentor for help if you have never partitioned a disk. Follow Ubuntu's [official desktop installation tutorial](https://ubuntu.com/tutorials/install-ubuntu-desktop) and select the **Ubuntu 22.04 LTS** image specifically from [Ubuntu 22.04 releases](https://releases.ubuntu.com/22.04/). Do not erase Windows accidentally.

**Option B: Virtual machine (no disk partitioning).** Use [Ubuntu's VirtualBox tutorial](https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox) and select the **Ubuntu 22.04 LTS** ISO. If your computer has enough memory, allocate **at least 4 GB RAM** (preferably 8 GB), **2–4 CPU cores**, **50 GB dynamically allocated disk**, and enable supported 3D acceleration. Gazebo may be slow or fail to display correctly in a VM; use native Ubuntu if simulation performance is inadequate.

**Not recommended:** WSL as the default camp setup, because GUI and GPU behavior may vary. Participants already experienced with WSL can ask a mentor about it.

### Intel-based Mac

A Linux VM may work; use an **Ubuntu 22.04 amd64** image and a virtualization application compatible with your macOS version. Gazebo GUI acceleration can be limited. Ask a mentor if the VM has graphics problems.

### Apple Silicon Mac (M1/M2/M3/M4 and later)

Use a VM application such as [UTM](https://mac.getutm.app/) with an **Ubuntu 22.04 ARM64** image. **Do not use the amd64 ISO.** Obtain an appropriate ARM64 Ubuntu 22.04 image from the [Ubuntu Jammy ARM64 image archive](https://cdimage.ubuntu.com/releases/22.04/release/), following UTM's documentation. Apple Silicon users should **confirm with a mentor that their Ubuntu ARM64 VM and Gazebo graphics work before proceeding**: the software architecture and graphics behavior differ from standard x86_64 laptops. We do not promise identical GUI performance on all Macs.

### Checkpoint A — confirm your Ubuntu version and architecture

Open **Terminal** in Ubuntu and run:

```bash
lsb_release -a
uname -m
```

You should see **Ubuntu 22.04** / **jammy**. `uname -m` should show `x86_64` (most Windows/Intel laptops) or `aarch64` (ARM64). If you see a different Ubuntu version, **stop here** and contact a mentor.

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
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F 'tag_name' | awk -F'"' '{print $4}')
echo "$ROS_APT_SOURCE_VERSION"
```

The second command must print a release version. **If it prints nothing, stop and ask a mentor** (network or GitHub access may be blocked).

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

`ros-humble-desktop` includes ROS 2, RViz, and common examples. The command may download many packages; wait until the Terminal prompt returns.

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

### 5.1 Install the Harmonic-specific bridge

```bash
sudo apt update
sudo apt install -y ros-humble-ros-gzharmonic
```

**Why this package?** The default Humble integration is for Gazebo Fortress. The Harmonic-specific package is provided through the Gazebo repository and may conflict with default Fortress integrations. If `apt` proposes **removing ROS desktop, Gazebo, or many unrelated packages**, answer **N** and ask a mentor. Do not blindly approve unexpected package removals.

### 5.2 Verify the bridge package exists

```bash
ros2 pkg list | grep ros_gz
ros2 run ros_gz_bridge parameter_bridge --help
```

**Expected:** Packages including `ros_gz_bridge` appear, and the second command displays usage/help information. If the bridge command exits with an error, share the exact message with a mentor.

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

**You are ready for Week 2 if all four functional checkpoints pass:**

- [ ] **A:** Ubuntu 22.04 detected
- [ ] **B:** ROS talker/listener communicate
- [ ] **C:** Gazebo Harmonic opens a world
- [ ] **D:** ROS receives Gazebo's `/clock` messages
- [ ] Workspace builds successfully

**For submission:** Keep a screenshot of the successful ROS talker/listener, Gazebo window, and `/clock` message. Submit only through the Winter Camp website/Google Form when the task opens; **do not share passwords, tokens, or personal system information**.

## 8. Troubleshooting — read before asking for help

| Symptom | What to check |
| --- | --- |
| `ros2: command not found` | Run `source /opt/ros/humble/setup.bash`; confirm ROS installation finished |
| `Unable to locate package ros-humble-desktop` | Check Ubuntu is **22.04**, internet works, and Step 3.1 completed successfully |
| `Unable to locate package ros-humble-ros-gzharmonic` | Check Gazebo repository was added in Step 4.1 and `sudo apt update` completed; contact a mentor rather than substituting `ros-humble-ros-gz` |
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
