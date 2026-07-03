# Unitree GO App Functionality

The Unitree GO App serves as the primary dashboard for operating, configuring, and programming the Go2 robot. The app's interface is broken down into three main categories: **Default Mode**, **Device Settings**, and **Functions**.

---

## 1. Default Mode
When connected to the robot, the main interface provides real-time telemetry and a digital control deck.

* **Visual Feeds:** Real-time **Camera view** and **LiDAR mapping view**.
* **Media Capture:** Toggle to record video clips or take snapshots directly from the robot’s perspective.
* **Software Remote:** On-screen joysticks to control locomotion.

### Locomotion & Emotes
The software remote features pre-programmed macros categorized below:

| Category | Available Commands / Actions |
| :--- | :--- |
| **Locomotion** | Walk, Crouch, Stand, Jump, Run, Walk Stairs |
| **Emotes** | Shake Hand, Show Heart, Stretch |
| **Pose** | In-place manual articulation and joint manipulation of individual limbs. |
| **Rage Mode** | Maximizes current to the joint motors to significantly increase movement and steering speed across rough terrain. |

> ‼️ **CAUTION** ‼️
> **Rage Mode** fully unleashes the potential of the joint motors. If used improperly or in tight/obstructed spaces, **severe hardware damage can occur**. Use this mode with extreme caution and only in wide-open, outdoor environments.

---

## 2. Device Settings
Accessed via the settings gear icon, this menu handles hardware configuration and diagnostics.

* **Robot Dog Settings:** Displays Serial Number (SN), Model type, Connection status, Network settings, and the **Unbind** button.
* **Data:** Status readouts for the Robot Dog, Remote Control, and general Hardware (including IMU and joint calibration options).
* **Remote Control Diagnosis:** Calibrates and tests the physical controller's health.
* **Service Status:** Displays the software daemons currently active on the robot's onboard computer.
* **Firmware Update:** Handles over-the-air (OTA) software system updates.
* **Uploading Device Logs:** Exports diagnostic logs to support troubleshooting.

> ⚠️ **Critical Network Limitation:** > Some functionalities—specifically **Unbinding** the robot dog—require an active internet connection. Because the local `Laika` AP network has no internet access, you must temporarily switch your phone's network off `Laika` and connect to an internet-connected network (e.g., TMU) to complete the unbinding process. Doing so will temporarily sever your direct app control link to the dog.
> 
> *Note: Media captured using the app can be viewed in the **ME** section gallery.*

---

## 3. Unitree GO Functions Menu

### 🧩 Programming
Features a block-based, **Scratch-like visual interface** for scripting complex sequences of actions.
* **With Simulation Menu open:** The app will demonstrate your block sequence safely inside a 3D digital Simulator first.
* **With Simulation Menu closed:** The code execution pipeline hooks directly into the physics engine of the actual hardware. **Be extremely careful with your surrounding environment and spatial clearances before closing the simulation menu!**
* **Execution Controls:** Script steps can either be executed completely automatically in sequence, or manually stepped through line-by-line.

### 🎮 Remote Control
Acts as a comprehensive digital wrapper mimicking the physical hardware controller buttons. This sub-menu features adjustments to manage the **headlight brightness** and the **audio/speaker volume** of the Go2.

### 🗺️ Simulator & 3D LiDAR Mapping
* Offers a 3D Virtual environment wrapper for remote operation practice.
* Interfaces with the Go2's built-in **ROS2** communication stack and its 4D LiDAR module.
* Utilizes **SLAM** (Simultaneous Localization and Mapping) to dynamically construct a 3D map of the physical workspace as you move the robot around.

### 🦾 Robotic Arm
* Houses precise articulation controls for an attachable payload manipulator arm. *(Note: Our specific unit is not currently equipped with this hardware modification).*

### 🐕 BenBen Dog / Lively Pet
* An AI assistant/companion mode powered by a cloud-hosted GPT model that enables advanced voice interactions and features. 
* *Note: This feature **requires Wi-Fi Mode** with external internet access to hook into the Unitree cloud WebRTC servers, making it best utilized for short, controlled demonstrations.*