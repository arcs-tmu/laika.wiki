# Laika Wiki

Engineering documentation for `Laika`, the Unitree Go2 EDU quadruped at the ARCS Lab, Toronto Metropolitan University. This page is the index. Every other page is listed below.

> **Status:** In progress <br>
> **Owner:** _Unassigned_ <br>
> **Last verified:** _Not verified_

---

## Background

### Start here

| If you want to | Read |
| :--- | :--- |
| Understand what this wiki is | [1. Introduction](1.-Introduction) |
| Power the robot on or off safely | [1.1 Robot Setup](1.1-Robot-Setup) |
| Drive the robot by hand | [2.1 Connecting Via Phone App](2.1-Connecting-Via-Phone-APP) |
| Get a terminal on the onboard computer | [2.2 Connecting Via Ethernet](2.2-Connecting-Via-Ethernet) |
| Work untethered, with internet | [2.3 Connecting Via Router](2.3-Connecting-Via-Router) |
| Write code against the robot | [3.2 Go2 Unitree SDK](3.2-Go2-Unitree-SDK) |
| Use ROS 2 | [3.4 Go2 Unitree ROS2](3.4-Go2-Unitree-ROS2) |
| Move the robot from code | [4. Control](4.-Control) |
| See what the robot is publishing | [5.1 Using RViz2](5.1-Using-RViz2) |
| Work with the sensors | [5. Perception and Visualization](5.-Perception-and-Visualization) |
| Add or edit a page | [A.1 Template](A.1-Template) |

> **Danger:** Read [1.1 Robot Setup](1.1-Robot-Setup) before you touch the hardware. Shutting the robot down while it is standing drops it and damages the joints.

### All pages

| Page | Type | Status | Covers |
| :--- | :--- | :--- | :--- |
| [1. Introduction](1.-Introduction) | Reference | Complete | What this wiki is, who it is for. |
| [1.1 Robot Setup](1.1-Robot-Setup) | Procedure | Complete | Powering on, powering off, charging. |
| [2. Connecting to Laika](2.-Connecting-to-Laika) | Reference | Not written | Choosing a connection method. |
| [2.1 Connecting Via Phone App](2.1-Connecting-Via-Phone-APP) | Procedure | In progress | Binding the Unitree GO app. Wi-Fi mode not documented. |
| [2.2 Connecting Via Ethernet](2.2-Connecting-Via-Ethernet) | Procedure | Complete | Static IP and SSH over a LAN cable. |
| [2.3 Connecting Via Router](2.3-Connecting-Via-Router) | Procedure | Complete | Onboard GL-BE3600 router, repeater mode, reset recovery. |
| [3. Unitree Go2 Tooling](3.-Unitree-Go2-Tooling) | Reference | Not written | Overview of the software stacks. |
| [3.1 Go2 App Functionality](3.1-Go2-App-Functionality) | Reference | Complete | What each screen of the Unitree GO app does. |
| [3.2 Go2 Unitree SDK](3.2-Go2-Unitree-SDK) | Procedure | Complete | Building `unitree_sdk2` onboard. |
| [3.3 Unitree Package Breakdown and Convention](3.3-Unitree-Package-Breakdown-and-Convention) | Reference | Complete | How the SDK, the ROS 2 wrapper, and `sport_mode` fit together. |
| [3.4 Go2 Unitree ROS2](3.4-Go2-Unitree-ROS2) | Procedure | In progress | Installing and configuring `unitree_ros2`. |
| [4. Control](4.-Control) | Reference | In progress | Section index for movement commands. |
| [4.1 Command Velocity Bridge](4.1-Command-Velocity-Bridge) | Procedure | In progress | Bridging `/cmd_vel` to Unitree sport mode. |
| [5. Perception and Visualization](5.-Perception-and-Visualization) | Reference | In progress | Section index for sensors and visualisation. |
| [5.1 Using RViz2](5.1-Using-RViz2) | Procedure | In progress | Launching RViz2, adding displays, the IMU plugin. |
| [5.2 Setting Up the TF Tree](5.2-Setting-Up-the-TF-Tree) | Procedure | In progress | Publishing `/tf` from the Go2 URDF with `robot_state_publisher`. |
| [5.3 Configuring the Intel RealSense D435i Depth Camera](5.3-Configuring-the-Intel-RealSense-D435i-Depth-Camera) | Procedure | In progress | Depth camera setup in Docker. Onboard Jetson path has open bugs. |
| [5.4 FAST-LIO on the Go2](5.4-FAST-LIO-on-the-Go2) | Procedure | In progress | LiDAR-inertial odometry with the L1. Odometry diverges on movement. |
| [A.1 Template](A.1-Template) | Reference | Complete | Page structure, style rules, AI assistant rules. |

### Network legend

Values used across the connection pages. Passwords are never in this wiki.

| Device | Address | Subnet | Set where |
| :--- | :--- | :--- | :--- |
| Go2 onboard computer | `192.168.123.18` | `192.168.123.x` | Fixed by Unitree |
| Go2 robot (ping target over router) | `192.168.123.161` | `192.168.123.x` | Fixed by Unitree |
| GL-BE3600 router on the Go2 | `192.168.123.1` | `192.168.123.x` | You set this. See [2.3 Connecting Via Router](2.3-Connecting-Via-Router). |
| Host PC over Ethernet | `192.168.123.51` | `192.168.123.x` | You set this. See [2.2 Connecting Via Ethernet](2.2-Connecting-Via-Ethernet). |
| Host PC over router | DHCP on `192.168.123.x` | `192.168.123.x` | Automatic |
| Lab network gateway | `192.168.8.1` | `192.168.8.x` | Lab infrastructure |

| Name | Value |
| :--- | :--- |
| Robot Wi-Fi (5 GHz) | `TMU-LAIKA-5G` |
| Robot Wi-Fi (2.4 GHz) | `TMU-LAIKA-2.4G` |
| Lab Wi-Fi | `arcs TMU` / `arcs TMU 5G` |
| App device ID | `Go2_56627` |
| SSH user | `unitree` |
| Credentials | [ARCS Lab Slack channel](https://arcs-lab-workspace.slack.com/archives/C0BMATU7ARF) |

### Page legend

Each page opens with a status block. Read it before you follow the steps.

| Field | Meaning |
| :--- | :--- |
| **Status: Complete** | The page covers the whole task. |
| **Status: In progress** | Usable, but sections are missing. They are marked in place. |
| **Status: Not written yet** | Placeholder. Do not rely on it. |
| **Owner** | Who to ask when the page is wrong. |
| **Last verified** | When someone last ran these steps on the hardware. `_Not verified_` means treat every command as unconfirmed. |

Callouts mean the same thing on every page:

> **Note:** Useful context. You can finish the task without it.

> **Warning:** Skipping this makes the procedure fail or produces wrong results.

> **Danger:** Skipping this can damage the robot or injure someone.

### Contributing

Every page follows [A.1 Template](A.1-Template). Read it before you add or edit a page. It also holds the rules to hand an AI assistant if you use one to draft text, and the checklist to run before you commit that text.

---

## Reference

- [ARCS Lab website](https://www.torontomu.ca/arcs-lab/)
- [Unitree developer portal](https://support.unitree.com/home/en/developer/about_Go2)
- [Unitree SDK2 repository](https://github.com/unitreerobotics/unitree_sdk2)
- [unitree_ros2 repository](https://github.com/unitreerobotics/unitree_ros2)
- Related pages: [1. Introduction](1.-Introduction), [A.1 Template](A.1-Template)
