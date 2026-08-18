---

## 1. Package Breakdown & Core Tools

We clarified the distinction between the main Unitree repositories:

* **`unitree_sdk2` / `unitree_sdk2py` (Raw SDK):** Pure hardware drivers (C++ or Python) provided by Unitree. Has **zero ROS dependencies**. Contains `SportClient` for high-level movement commands.
* **`unitree_ros2` (ROS 2 Package):** A ROS 2 workspace wrapper that includes `rclcpp` nodes compiled against `unitree_sdk2` (e.g., `cmd_vel_sub_example` from PR #21).

---

## 2. How `SportClient` Actually Works

A common point of confusion was whether `SportClient` directly controls the motor hardware:

* **It does NOT talk directly to motors (`LowCmd`):** `SportClient` does not calculate joint angles or balance.
* **It is an Inter-Process Communication (IPC) client:** When you call `sport_client->Move()`, it packages a **Unitree DDS request** (`rt/api/sport/request`).
* **The `sport_mode` Daemon:** A background service running inside the robot chassis receives this DDS request. It handles the 500 Hz balance algorithms, gait planning, and inverse kinematics, then generates raw motor commands (`LowCmd`) for the 12 joint actuators.

---

## 3. Location Independence of `SportClient`

`SportClient` uses **CycloneDDS** under the hood, meaning it treats all endpoints as network destinations:

* **Running on PC:** `SportClient` sends Unitree DDS packets across the physical Ethernet wire to the robot’s locomotion controller IP.
* **Running Onboard:** `SportClient` sends Unitree DDS packets over the robot's internal local network interface (`eth0`).

---

## 4. The Onboard Message Chain (The "Double Bridge")

When executing a ROS node onboard the robot, a two-stage message translation occurs:

```
[ External PC ]                  [ Onboard Robot Computer ]                   [ Robot Chassis Controller ]
+------------------+  ROS 2 DDS  +---------------------------+  Unitree DDS   +--------------------------+
| Publish /cmd_vel | ----------> | ROS 2 Subscriber Node     | -------------> | `sport_mode` Daemon      | ---> Motors Move
| (geometry_msgs)  |  (Wi-Fi)    | - Calls SportClient::Move | (Internal eth0)| (Balance/Gait Engine)    |
+------------------+             +---------------------------+                +--------------------------+

```

1. **Message #1 (ROS 2 Network):** Your PC sends standard ROS 2 `/cmd_vel` messages over Wi-Fi/Ethernet to the onboard ROS node.
2. **Message #2 (Unitree SDK DDS):** The onboard node extracts linear and angular velocities and calls `SportClient`, which sends a proprietary Unitree DDS request locally to the `sport_mode` background daemon.

---

## 5. Architectural Choices: Direct PC vs. Onboard ROS Bridge

We evaluated two valid ways to control the robot:

### Option A: Direct PC Control (Single Bridge)

* **How it works:** Run `SportClient` directly on your laptop without any ROS nodes onboard.
* **Pros:** Fewer network messages; simpler for quick testing or standalone laptop scripts.
* **Cons:** Locks your PC code to Unitree's SDK; lacks standard ROS tooling/ecosystem compatibility.

### Option B: Onboard ROS Bridge (Double Bridge)

* **How it works:** Run `unitree_ros2` (C++) or a custom Python ROS subscriber onboard the robot to translate `/cmd_vel` into `SportClient` calls.
* **Pros:** Complete system abstraction—any ROS machine, joystick, or navigation stack (Nav2/SLAM) can control the robot using standard ROS topics. Insulates against Wi-Fi disconnects.
* **Cons:** Requires running the ROS subscriber middleman onboard.