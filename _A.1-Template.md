# Unitree Go2 Robotics Lab — Wiki Standard Template & Authoring Guide

> **Document Type:** Lab Standard Operating Procedure (SOP) & Wiki Specification  
> **Target Audience:** Robotics Lab Researchers, Postdocs, Graduate/Undergraduate Students, and Hardware Technicians  
> **Applies To:** Unitree Go2 Quadruped Platforms (Air, Pro, Edu) and Associated Infrastructure  

---

## Table of Contents
1. [Overview & Wiki Governance](#1-overview--wiki-governance)
2. [Standard Master Page Template](#2-standard-master-page-template)
3. [Specialized Page Sub-Templates](#3-specialized-page-sub-templates)
   - [A. Hardware & Maintenance Guide Template](#a-hardware--maintenance-guide-template)
   - [B. ROS 2 Package / SDK Module Template](#b-ros-2-package--sdk-module-template)
   - [C. Field Experiment & Operational Protocol Template](#c-field-experiment--operational-protocol-template)
4. [Formatting & Visual Style Guidelines](#4-formatting--visual-style-guidelines)
5. [Safety Warning & Callout Standards](#5-safety-warning--callout-standards)
6. [Asset Naming & File Hierarchy](#6-asset-naming--file-hierarchy)
7. [Contribution & Review Workflow](#7-contribution--review-workflow)

---

## 1. Overview & Wiki Governance

To maintain operational efficiency, reproducibility, and physical safety across our robotics lab, all internal documentation regarding the **Unitree Go2** platforms must follow a standardized format. 

### Key Objectives
* **Consistency:** Ensure every researcher can quickly navigate, read, and execute procedures on the quadruped platforms without ambiguity.
* **Safety First:** Highlight physical, electrical, and software risks prominent in high-torque dynamic robots.
* **Reproducibility:** Capture exact dependencies, environment configs, Git commit hashes, and step-by-step terminal execution protocols.

---

## 2. Standard Master Page Template

Copy and paste the raw Markdown block below when creating a standard wiki entry.

````markdown
# [Title: Concise & Descriptive Name]

> **Quick Summary:** Provide a 1–2 sentence high-level overview explaining what this page covers, the expected outcome, and why it is relevant.

---

## 📌 Metadata & Environment

| Field | Details |
| :--- | :--- |
| **Maintainer / Author** | [Name (@slack_handle / email)] |
| **Last Updated** | [YYYY-MM-DD] |
| **Hardware Targeted** | Unitree Go2 [Air / Pro / Edu] \| Serial #: [e.g., GO2-EDU-042] |
| **Primary Compute** | [Onboard Jetson Orin Nano / Remote Workstation / NUC] |
| **Software Stack** | ROS 2 [Humble / Jazzy], Unitree SDK2 [v1.1.x], Ubuntu [22.04 LTS] |
| **Difficulty / Risk** | 🟢 Low / 🟡 Medium / 🔴 High |

---

## 1. Overview & Prerequisites

### Objectives
* Concise objective 1 (e.g., Establish low-level motion control interface via Ethernet)
* Concise objective 2 (e.g., Stream LiDAR point cloud to RViz2)

### Required Resources & Hardware Check
Before proceeding, confirm you have the following ready:
* [ ] Unitree Go2 charged to > 50% state of charge (SoC)
* [ ] Wireless/Physical E-Stop controller ready and verified working
* [ ] Wooden/Foam test stand (for suspended leg testing)
* [ ] Pre-requisite Wiki Page: `[Link to Network Configuration Guide]`
* [ ] Official Manual Reference: [Unitree Go2 User Manual](https://example.com)

---

## 2. System Architecture & Topology

*(Include a brief diagram or block text showing data/power flow where relevant)*

```
[ Remote PC ] --(Ethernet: 192.168.123.X)--> [ Go2 Onboard Computer ] --> [ Low-Level Motor Controllers ]
```

---

## 3. Step-by-Step Implementation

### Step 1: Network Connection & Initialization
Describe how to connect to the robot, set static IPs, or configure the host environment.

```bash
# Verify connection to Go2 internal network
ping 192.168.123.161 -c 4

# SSH into the onboard computer (if applicable)
ssh unitree@192.168.123.161
```

> ⚠️ **WARNING:** Ensure the Go2 is mounted on the official wooden test stand before executing any code that commands joint torques or leg motion.

---

### Step 2: Environment Configuration & Compilation
Provide commands to build workspaces, set environment variables, and launch nodes.

1. Source the ROS 2 overlay workspace:
   ```bash
   source /opt/ros/humble/setup.bash
   source ~/ros2_ws/install/setup.bash
   ```
2. Build specific packages using `colcon`:
   ```bash
   cd ~/ros2_ws
   colcon build --packages-select go2_navigation go2_control
   ```

---

### Step 3: Execution & Verification
Detail the expected outputs, terminal logs, or physical motions.

```bash
# Launch the motion control pipeline
ros2 launch go2_control velocity_controller.launch.py use_sim:=false
```

![Go2 Stand Verification](assets/images/go2_standing_pose.png)  
*Figure 1: Go2 posture immediately after standing controller initialization.*

---

## 4. Troubleshooting & Known Edge Cases

| Error / Symptom | Root Cause | Resolution Protocol |
| :--- | :--- | :--- |
| `[ERROR] DDS domain mismatch` | ROS_DOMAIN_ID variable not set consistently across nodes | Export matching domain ID: `export ROS_DOMAIN_ID=42` |
| Motor jitter / overheating | PID gain over-saturation during stance phase | Reduce proportional gain in `config/gains.yaml` by 15% |
| Connection timeout (192.168.123.161) | Ethernet interface down or assigned wrong subnet | Execute `sudo ip addr add 192.168.123.100/24 dev eth0` |

---

## 5. References & Further Links

* 🔗 **Repository:** [Lab GitHub Repo for Go2 Control](https://github.com/lab/go2_control)
* 📄 **Related Wiki Pages:**
  * `[Go2 Hardware & Battery Safety Protocol]`
  * `[Livox LiDAR Calibration Procedure]`
* 📚 **External Documentation:**
  * [Unitree SDK2 GitHub Documentation](https://github.com/unitreerobotics/unitree_sdk2)
  * [ROS 2 Humble Official Documentation](https://docs.ros.org/en/humble/)
````

---

## 3. Specialized Page Sub-Templates

Depending on the topic, lab members should adapt the standard layout using one of the tailored variants below.

### A. Hardware & Maintenance Guide Template

Use this format for repairs, sensor mountings, battery care, and mechanical adjustments.

````markdown
# Hardware: [Component Name or Maintenance Procedure]

> **Summary:** Operational instructions for servicing, mounting, or replacing [Hardware Component] on the Unitree Go2 platform.

## 📌 Hardware Details
* **Tools Required:** M2.5 / M3 Hex keys, Torque Wrench (0.5–2.0 Nm), Multimeter, Blue Loctite 242.
* **Parts Needed:** [List spare parts, 3D printed STL mounts, fasteners]
* **Estimated Downtime:** 45 minutes

## 1. Disassembly & Safety
> 🛑 **CRITICAL:** Power down the Go2 and remove the battery completely before opening internal housing or disconnecting motor cables.

1. Disconnect battery and press power button twice to discharge residual capacitors.
2. Remove the top shell cover by undoing the 6x M3 socket head screws.

## 2. Maintenance / Installation Steps
![Exploded View Diagram](assets/images/mount_assembly.png)  
*Figure 1: Explosive view of sensor bracket attachment points.*

1. Secure sensor bracket using M3x8mm screws (Torque: 1.2 Nm).
2. Route Ethernet and power cables through the internal cable channel to prevent pinching during leg actuation.

## 3. Post-Maintenance Verification Checklist
* [ ] All cables clear of leg joint hip pitch/roll rotation radii.
* [ ] Screws secured with threadlocker where appropriate.
* [ ] Go2 joint encoder self-test passed on test stand.
````

---

### B. ROS 2 Package / SDK Module Template

Use this format when documenting software nodes, ROS 2 drivers, or control algorithms.

````markdown
# Package: `[package_name]`

> **Summary:** Documentation for the `[package_name]` ROS 2 package responsible for [brief function].

## 📌 Module Specifications
* **Package Name:** `go2_teleop_vision`
* **Maintainer:** [Author Name]
* **Nodes Provided:** `vision_bridge_node`, `teleop_key_node`
* **Key Topics Published:** `/go2/cmd_vel` (`geometry_msgs/msg/Twist`), `/go2/camera/front/image_raw` (`sensor_msgs/msg/Image`)
* **Key Topics Subscribed:** `/go2/joint_states` (`sensor_msgs/msg/JointState`)

## 1. Parameters & Configuration
The main configuration file is located at `config/params.yaml`.

| Parameter Name | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `max_linear_vel` | float | `0.8` | Maximum forward velocity limit (m/s) |
| `enable_obstacle_stop` | bool | `true` | Emergency stop on proximity threshold |

## 2. Launch Commands
```bash
ros2 launch go2_teleop_vision teleop.launch.py config_file:=$(ros2 pkg prefix go2_teleop_vision)/share/go2_teleop_vision/config/params.yaml
```
````

---

### C. Field Experiment & Operational Protocol Template

Use this format when conducting outdoor tests, field deployments, or dataset collections.

````markdown
# Experiment: [Experiment Name / Field Protocol]

> **Summary:** Operational checklist and protocol for conducting outdoor terrain navigation tests with the Go2.

## 📌 Experiment Logistics
* **Location:** [e.g., Outdoor Lawn / Obstacle Course / Lab Test Bed]
* **Personnel Required:** 1 Operator (Holding Radio E-Stop), 1 Software Observer (Monitoring Rosbag/Telemetry)
* **Weather Constraints:** Dry ground, temperature between 5°C and 35°C (no rain).

## 1. Pre-Flight / Pre-Test Checklist
* [ ] Go2 battery at 100% (plus 2x fully charged spares on site).
* [ ] Handheld E-Stop controller remote paired and distance check performed.
* [ ] Rosbag logging configuration confirmed (`ros2 bag record -a -o outdoor_test_01`).
* [ ] Clear area of non-lab personnel within 5-meter radius.

## 2. Test Execution Sequence
1. Place Go2 on level ground facing North.
2. Power on Go2, wait for leg calibration beep sequence.
3. Start ROS 2 telemetry recorder:
   ```bash
   ros2 bag record /tf /tf_static /go2/state /go2/cmd_vel
   ```
4. Execute test routine...

## 3. Post-Test Data Handling
1. Transfer rosbag file from onboard compute to central storage:
   ```bash
   scp -r unitree@192.168.123.161:~/bags/outdoor_test_01 /mnt/nas/go2_datasets/
   ```
2. Log battery usage and motor temperature stats in the lab logbook.
````

---

## 4. Formatting & Visual Style Guidelines

To keep the wiki visually clean, follow these standard practices:

* **Header Hierarchy:**
  * Use `#` only for the page title.
  * Use `##` for primary sections.
  * Use `###` for sub-sections or step titles.
* **Code Blocks:** Always specify language tags (e.g., ```bash, ```python, ```cpp, ```yaml) to enable syntax highlighting.
* **Tables:** Use markdown tables for metadata, parameters, error lookup, and hardware lists. Ensure blank lines exist before and after all markdown tables for proper GFM parsing.
* **Inline Code:** Use single backticks `like this` for command flags, topic names, variable names, and file paths.

---

## 5. Safety Warning & Callout Standards

Because quadruped robots present physical pinch points and unpredictable dynamic motions, safety warnings must be visually prominent:

> 🛑 **DANGER (RED):** High risk of severe physical injury or permanent hardware destruction.  
> *Example: "Do not touch leg hip joints while power is applied."*

> ⚠️ **WARNING (YELLOW):** Risk of software crash, unintended motion, or component wear.  
> *Example: "Running controller with high gains on high-friction surfaces may trigger motor thermal shutdown."*

> 💡 **NOTE / TIP (BLUE):** Practical advice, shortcuts, or configuration hints.  
> *Example: "You can bypass manual network setup by using the lab router's static DHCP reservation."*

---

## 6. Asset Naming & File Hierarchy

Save images, diagrams, and configuration snippets using a structured folder layout:

```
wiki-repository/
├── assets/
│   ├── images/
│   │   ├── go2_wiring_diagram_v1.png
│   │   └── sensor_mount_cad.png
│   └── code_snippets/
│       └── custom_gains.yaml
├── hardware/
│   └── battery-maintenance.md
├── software/
│   └── ros2-sdk-bridge.md
└── index.md
```

* **Image Format:** PNG or WebP preferred.
* **Image Filename Standard:** `[component]_[description]_[version].png` (e.g., `go2_lidar_mount_v2.png`).
* **Captions:** Always include an italicized caption line under embedded figures (`*Figure X: Description*`).

---

## 7. Contribution & Review Workflow

1. **Branching:** Create a new documentation branch (`docs/go2-nav2-setup`).
2. **Drafting:** Copy the Standard Master Page Template into your new `.md` file.
3. **Self-Check:**
   * Run all bash commands on a clean terminal to ensure copy-paste correctness.
   * Verify all links and internal relative paths.
4. **Peer Review:** Submit a PR and assign at least one senior lab researcher for review.
5. **Merge:** Once approved, merge into `main` to publish on the lab wiki site.