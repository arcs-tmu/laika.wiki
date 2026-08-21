# Command Velocity Bridge

Bridging standard ROS 2 velocity commands to the Unitree motion API, so a `geometry_msgs/Twist` message on `/cmd_vel` moves the robot. This page documents the integration test built on [PR #21 in unitreerobotics/unitree_ros2](https://github.com/unitreerobotics/unitree_ros2/pull/21).

> **Status:** In progress <br>
> **Owner:** _Unassigned_ <br>
> **Last verified:** _Not verified_

> **Note:** PR #21 is being used as a test environment for evaluating ROS 2 message bridging and velocity control on the Unitree platform. It is not a lab-approved production setup.

---

## Before You Start

- A working `unitree_ros2` install. See [3.3 Go2 Unitree ROS2](3.3-Go2-Unitree-ROS2).
- A ROS 2 workspace at `~/ros2_ws`.
- Read [3.2.1 Unitree Package Breakdown and Convention](3.2.1-Unitree-Package-Breakdown-and-Convention) to understand where `SportClient` sits in the message chain.

> **Danger:** Publishing to `/cmd_vel` drives the robot. Clear the space around it, or put it on a test stand, before you publish anything.

---

## Background

### Control flow

The node bridges the standard ROS 2 control interface to the Unitree motion API in three stages.

**1. Topic subscription.** The node subscribes to `/cmd_vel`, carrying `geometry_msgs/msg/Twist`:

```text
geometry_msgs/Vector3 linear
  float64 x  # Forward / backward speed
  float64 y  # Left / right speed (strafe)
  float64 z  # Up / down speed

geometry_msgs/Vector3 angular
  float64 x  # Roll rate
  float64 y  # Pitch rate
  float64 z  # Yaw rate (turning rate)
```

**2. Message translation.** The subscriber callback extracts the linear velocities and the yaw rate.

**3. API execution.** The node converts those values into Unitree sport mode requests and sends them to the robot.

### Where the code has to run

The Go2 does not need ROS 2 or the Unitree SDK installed to move. Its firmware already contains the DDS services that receive commands and drive the robot. `unitree_ros2` and `unitree_sdk2` exist so your PC or container can build and send the correct DDS messages. The robot does not translate CycloneDDS messages through the SDK; the firmware receives DDS messages directly.

The Go2 firmware is not a ROS 2 node and will not subscribe to arbitrary ROS topics. For a ROS 2 topic that something on the robot reads and acts on, you need three things on the robot or on another onboard computer sharing its DDS network:

1. A ROS 2 installation.
2. Your subscriber node.
3. Any libraries the node needs, including `unitree_sdk2` if you call Unitree APIs.

---

## Steps

### 1. Declare the dependency in `package.xml`

```xml
<depend>geometry_msgs</depend>
```

`rosdep` and `colcon` read `package.xml` to make sure the required message interfaces are installed before compilation. Without this line, automated builds and dependency checks fail.

### 2. Link the dependency in `CMakeLists.txt`

```cmake
# 1. Find the dependency package
find_package(geometry_msgs REQUIRED)

# 2. Add dependencies to the target executable/library
ament_target_dependencies(cmd_vel_node
  rclcpp
  geometry_msgs
  unitree_api
)
```

`find_package(geometry_msgs REQUIRED)` lets CMake locate the headers, such as `#include <geometry_msgs/msg/twist.hpp>`, and the binary dependencies. `ament_target_dependencies` links the message libraries to the C++ target so the compiler can build a callback that accepts `geometry_msgs::msg::Twist`.

### 3. Build and source the workspace

```bash
cd ~/ros2_ws
colcon build --packages-select unitree_ros2_example
source install/setup.bash
```

### 4. Run the node

```bash
ros2 run unitree_ros2_example cmd_vel_sub_example
```

### 5. Publish a test command

In a second terminal:

```bash
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.2, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" -1
```

---

## Verification

The robot walks forward when the command is published. The node's terminal logs the received velocity.

---

## Troubleshooting

> **Status:** Not written yet. Add symptoms here as they come up.

---

## Robot Local Implementation

> **Status:** Not written yet.

The next step is a script that runs directly on the robot's onboard computer rather than on a host PC.

---

## Reference

- [PR #21, cmd_vel subscriber](https://github.com/unitreerobotics/unitree_ros2/pull/21)
- [unitree_ros2 repository](https://github.com/unitreerobotics/unitree_ros2)
- [geometry_msgs/Twist message definition](https://docs.ros.org/en/humble/p/geometry_msgs/msg/Twist.html)
- Related pages: [3.2.1 Unitree Package Breakdown and Convention](3.2.1-Unitree-Package-Breakdown-and-Convention), [3.3 Go2 Unitree ROS2](3.3-Go2-Unitree-ROS2)
