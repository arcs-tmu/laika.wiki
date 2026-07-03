# Go2 SDK Development Guide

This section provides a step-by-step technical guide for setting up and compiling the official Unitree SDK2 library directly on the Go2's onboard computer. This enables low-level development, sensor data collection, and custom locomotion programming.

### Reference Material & Documentation

* **Official Developer Portal:** [[Unitree Developer Home](https://support.unitree.com/home/en/developer/about_Go2)](https://support.unitree.com/home/en/developer/about_Go2)
* **SDK Source Code:** [[Unitree SDK2 GitHub Repository](https://github.com/unitreerobotics/unitree_sdk2)](https://github.com/unitreerobotics/unitree_sdk2)
* **URDF & SDK Assets:** [[Unitree Obtaining SDK Resources](https://support.unitree.com/home/en/developer/Obtain%20SDK)](https://support.unitree.com/home/en/developer/Obtain%20SDK)

---

## Part 1: Establishing the SSH Session

Before installing the SDK, you must establish a secure shell connection to the robot using a wired Ethernet connection.

1. Open your Host PC's system **Network Settings** and click **`+`** to create a new wired connection.
2. Change the **IPv4 Settings** tab to **Manual**.
3. Configure the static address mapping:
* **IP Address:** `192.168.123.5` *(This maps your Host PC interface)*
* **Netmask:** `24` *(or 255.255.255.0)*


4. Save the configuration, restart your network interface, and open a local terminal.
5. Confirm your interface status:
```bash
ifconfig

```


6. Verify physical packet communication by pinging the Go2:
```bash
ping 192.168.123.18

```


7. Log into the robot's onboard computer via SSH:
```bash
ssh -X unitree@192.168.123.18

```


8. Enter the default password when prompted: `123`

---

## Part 2: Library Installation & Environment Setup

Once authenticated inside the Go2 terminal, proceed with updating the platform dependencies and cloning the official source repository.

### Step 1: Clone the SDK Repository

Navigate to the user home directory and pull the official `unitree_sdk2` codebase from GitHub:

```bash
cd ~
git clone https://github.com/unitreerobotics/unitree_sdk2.git
cd unitree_sdk2

```

### Step 2: Install Mandatory System Dependencies

Ensure the system package manager is refreshed and that all necessary compilers, build systems, math configurations, and logging utilities are up-to-date:

```bash
sudo apt-get update
sudo apt-get install -y cmake g++ build-essential libyaml-cpp-dev libeigen3-dev libboost-all-dev libspdlog-dev libfmt-dev

```

---

## Part 3: Compiling the SDK Binaries

The SDK repository uses CMake to generate isolated, machine-specific makefiles for code compilation.

### Step 1: Build the Repository Examples

Generate an isolated `build` directory to process compilation artifacts without muddying the clean source directories:

```bash
mkdir build
cd build
cmake ..
make

```

### Step 2: Locating Executables

Running the `make` compilation sequence populates the workspace with configured configuration maps and binaries. The system automatically places all functional executable programs inside a generated `bin` (binary) subdirectory.

Navigate into the binary output folder:

```bash
cd ~/unitree_sdk2/build/bin

```

List all generated executables:

```bash
ls

```

*You should see several compiled applications ready to interface with the motor controllers, such as `go2_robot_state_client`, `go2_stand_example`, and `go2_sport_client`.*

---

## Part 4: Running Diagnostics & Hardware Validation

When launching built binaries on the Go2, you must pass the target network interface parameter (`eth0`) so the executable knows which physical port to listen to for high-speed DDS/ROS2 data packets.

### Validation Test A: Passive State Telemetry

To verify that your custom code is actively communicating with the core system without triggering physical motor actuation, run the state client:

```bash
./go2_robot_state_client eth0

```

* **Success Indicator:** The terminal should continuously print streaming telemetry logs containing real-time joint positions, battery voltages, and IMU orientations.
* **Failure Indicator:** If the terminal hangs or outputs no streaming text, terminate the process and double-check your initial steps.

### Validation Test B: Locomotion Actuation

To confirm low-level motor loop overrides, you can trigger a pre-compiled motion sequence:

```bash
./go2_stand_example eth0

```

* **Expected Result:** This command bypasses default safety routines to directly engage the joint parameters, driving the robot smoothly into its standard standing posture.

---

## Reference Appendix

### General System Acronyms

* **SDK (Software Development Kit):** A suite of software tools, libraries, and header files used by engineers to write custom application programs that override or monitor the robot's physical behavior.
* **URDF (Unified Robot Description Format):** An XML-based file format used within the ROS/ROS2 ecosystem to describe the complete physical, kinematic, and visual properties of the robot (specifying links, joints, constraints, and mass properties).
* **USD (Universal Scene Description):** A modern, extensible open-source ecosystem developed by Pixar (and heavily utilized by systems like NVIDIA Isaac Sim) to describe complex 3D scenes, physics constraints, and photorealistic asset rendering for simulation pipelines.

---