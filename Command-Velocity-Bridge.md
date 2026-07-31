# ROS 2 `cmd_vel` Bridge Integration Test

## Overview

This page documents the integration and testing of standard ROS 2 velocity commands with the Unitree robot platform. Specifically, we are referencing and utilizing **[Pull Request #21 in unitreerobotics/unitree_ros2](https://github.com/unitreerobotics/unitree_ros2/pull/21)** (*"Subscribe to the standard ROS2 cmd_vel topic (`geometry_msgs/Twist`) and convert velocity commands into motion control commands for the Unitree robot"*). 

> **Note:** This PR implementation is currently being used as a **test environment** to evaluate ROS 2 message bridging and velocity control behavior on the Unitree platform.

---

## Control Flow & System Architecture

The node establishes a bridge between standard ROS 2 control interfaces and the Unitree motion API:

1. **Topic Subscription:** The node **subscribes to the topic we publish to** (typically `/cmd_vel` emitting standard `geometry_msgs/msg/Twist` messages).
```xml
geometry_msgs/Vector3 linear
  float64 x  # Forward / backward speed
  float64 y  # Left / right speed (strafe)
  float64 z  # Up / down speed

geometry_msgs/Vector3 angular
  float64 x  # Roll rate
  float64 y  # Pitch rate
  float64 z  # Yaw rate (turning rate)
```
2. **Message Translation:** Upon receiving a velocity command, the subscriber callback extracts linear ($x, y, z$) and angular ($\omega_z$) velocities.
3. **API Execution:** The node converts these parameters into Unitree API sport mode requests and **makes API calls directly to the robot** to execute the requested movement.

---

## Build & Dependency Changes

To support `geometry_msgs/msg/Twist` message types within the package, modifications to both the package manifest (`package.xml`) and the build configuration (`CMakeLists.txt`) are required.

### 1. Dependency Modifications (`package.xml`)

Adding `geometry_msgs` to `package.xml` declares the package's build and runtime dependencies:

```xml
<depend>geometry_msgs</depend>
```

* **Why it's needed:** ROS 2 dependency resolution tools (like `rosdep`) and the `colcon` build system rely on `package.xml` to ensure all required message interfaces are installed in the workspace before compilation. Without this declaration, automated builds and dependency checks will fail.

### 2. CMake Build Configuration (`CMakeLists.txt`)

The `CMakeLists.txt` file requires explicitly searching for and linking the `geometry_msgs` library:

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

* **Why it's needed:** 
  * `find_package(geometry_msgs REQUIRED)` ensures CMake locates the required header files (e.g., `#include <geometry_msgs/msg/twist.hpp>`) and binary dependencies on the host system.
  * `ament_target_dependencies(...)` links the ROS 2 standard message type libraries to C++ targets so the compiler can properly build subscriber callbacks that accept `geometry_msgs::msg::Twist`.

---

## Usage & Testing

To compile and test the node locally:

```bash
# Build the workspace
cd ~/ros2_ws
colcon build --packages-select unitree_ros2_example

# Source the workspace
source install/setup.bash

# Run the test node
ros2 run unitree_ros2_example cmd_vel_sub_example

# In a separate terminal, publish a test velocity command:
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.2, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" -1
```

---

## Further Research

The Go2 does not need ROS 2 or the Unitree SDK installed on the robot to move; its firmware already contains the DDS services that receive commands and control the robot. `unitree_ros2` and `unitree_sdk2` are mainly for your PC/container to create and send the correct DDS messages to the Go2. The robot does not translate CycloneDDS messages through the SDK—the firmware receives DDS messages directly and handles the command execution. 

If you want a **ROS 2 topic that a subscriber on the Go2 reads and then runs local commands**, you would need to install and run a ROS 2 node on the robot (or another onboard computer connected to the same DDS network). The Go2 firmware itself is not a ROS 2 node and will not subscribe to arbitrary ROS topics.

You would need:

1. A ROS 2 installation on the robot (or run the node in a container on the robot).
2. Your custom subscriber node.
3. Any libraries needed for what you want to control (SDK2 if you need Unitree APIs).

## Next Steps

* [ ] **Onboard Deployment Script:** The next step is to write a script that runs directly **on the robot's onboard computer**.
* [ ] **Local API Execution:** The onboard script will listen to the published `/cmd_vel` ROS 2 topic across the network and execute the Unitree API call locally on the robot. This setup will reduce control latency and remove reliance on remote API client calls.