# Setting Up the TF Tree

The Go2's onboard stack reports odometry, but it does not publish a full TF tree describing where each link sits relative to the others. Tools like RViz2, Nav2, and SLAM packages need that tree. This page builds one from the official URDF using `robot_state_publisher`. At the end you will see the robot model and its coordinate frames in RViz2.

> **Status:** In progress <br>
> **Owner:** _Unassigned_ <br>
> **Last verified:** _Not verified_

> **Warning:** This page gets the tree publishing from a static model. It does not yet feed real joint angles from the robot. See [Using Real Joint States](#using-real-joint-states).

---

## Before You Start

- ROS 2 installed and `ROS_DISTRO` set in your shell.
- A working `unitree_ros2` setup if you intend to connect to the robot. See [3.3 Go2 Unitree ROS2](3.3-Go2-Unitree-ROS2).
- Internet access to download the URDF.

You do not need the robot powered on for the steps below. They run against the model file alone.

---

## Background

### What a TF tree is

TF is the ROS 2 system for tracking coordinate frames over time. Each link on the robot, such as a foot, the trunk, or a camera, is a frame. TF stores the transform between every connected pair, so any node can ask where one frame is relative to another at a given time.

### Why the Go2 needs one built

The Go2 publishes its position and orientation as odometry. That tells you where the robot is, not where its parts are. Without a TF tree:

- RViz2 cannot draw the robot model.
- A point cloud from a mounted camera has no known position relative to the robot body.
- Navigation and SLAM packages cannot relate sensor data to the robot's footprint.

### How the pieces fit

| Node | Reads | Publishes |
| :--- | :--- | :--- |
| `robot_state_publisher` | The URDF, plus `/joint_states` | `/tf` for moving joints, `/tf_static` for fixed joints |
| `joint_state_publisher` | The URDF | `/joint_states`, with every joint at a default value |

`robot_state_publisher` does the real work. It needs joint angles to compute the moving transforms, and `joint_state_publisher` supplies placeholder angles so the tree is complete while you set this up.

---

## Steps

### 1. Install the packages

```bash
sudo apt install ros-$ROS_DISTRO-robot-state-publisher \
                 ros-$ROS_DISTRO-joint-state-publisher
```

### 2. Download the URDF

The Go2 description lives in the `unitree_ros` repository.

```bash
curl -L https://raw.githubusercontent.com/unitreerobotics/unitree_ros/master/robots/go2_description/urdf/go2_description.urdf \
  -o go2_description.urdf
```

> **Note:** Run the remaining commands from the directory holding `go2_description.urdf`. Step 3 reads the file by relative path.

### 3. Start robot_state_publisher

In terminal 1:

```bash
ros2 run robot_state_publisher robot_state_publisher \
  --ros-args \
  -p robot_description:="$(cat go2_description.urdf)"
```

`$(cat ...)` passes the whole URDF as the parameter value. The node does not read the file itself.

### 4. Start joint_state_publisher

In terminal 2:

```bash
ros2 run joint_state_publisher joint_state_publisher go2_description.urdf
```

### 5. Open RViz2

In terminal 3:

```bash
rviz2
```

1. Click **Add**, then select **RobotModel**.
2. In the RobotModel display, set **Description Topic** to `/robot_description`.
3. Click **Add** again and select **TF**.
4. Set **Fixed Frame** to the URDF's root link. The TF display lists every available frame, so pick the one at the top of the tree.

The robot model appears with a set of axis markers on each link.

---

## Verification

Confirm the transforms are being published:

```bash
ros2 topic echo /tf_static --once
```

You get a list of transforms between named links.

Generate a diagram of the whole tree:

```bash
ros2 run tf2_tools view_frames
```

This writes a PDF showing every frame and how they connect. Every link in the URDF should appear, with no disconnected frames.

---

## Using Real Joint States

> **Status:** Not written yet.

`joint_state_publisher` publishes default joint values, not the robot's actual angles. The model in RViz2 therefore holds one fixed pose no matter what the robot is doing.

To make the tree reflect the real robot, replace `joint_state_publisher` with a node that:

1. Subscribes to the robot's low-level state topic from `unitree_ros2`, which carries the measured joint angles.
2. Republishes those angles as `sensor_msgs/JointState` on `/joint_states`.

`robot_state_publisher` then computes the moving transforms from live data. The joint names in the message must match the joint names in `go2_description.urdf` exactly, or the transforms are silently dropped.

Connecting the odometry output to a `map` or `odom` frame is a separate problem and is not covered here.

---

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `Package 'robot_state_publisher' not found` | ROS 2 environment not sourced, or `ROS_DISTRO` unset | Run `source /opt/ros/$ROS_DISTRO/setup.bash`. Confirm `echo $ROS_DISTRO` prints your distro. |
| `cat: go2_description.urdf: No such file` | Running from the wrong directory | `cd` to the directory you downloaded the URDF into. |
| RobotModel display is empty | `robot_description` parameter empty, or the wrong description topic selected | Confirm terminal 1 is still running. Set **Description Topic** to `/robot_description`. |
| RViz2 reports no transform to the fixed frame | Fixed Frame set to a frame that does not exist, such as `map` | Set Fixed Frame to the URDF's root link, listed in the TF display. |
| `/tf` is empty but `/tf_static` has data | `joint_state_publisher` not running | Start terminal 2. Static transforms come from the URDF alone, moving ones need joint states. |
| `joint_state_publisher` rejects the positional argument | This node takes the description as a parameter, not a file path, on some versions | Pass it the same way as step 3: `--ros-args -p robot_description:="$(cat go2_description.urdf)"`. |
| Model appears but never moves | Expected at this stage | `joint_state_publisher` publishes defaults. See [Using Real Joint States](#using-real-joint-states). |

---

## Reference

- [go2_description package](https://github.com/unitreerobotics/unitree_ros/tree/master/robots/go2_description)
- [go2_description.urdf](https://github.com/unitreerobotics/unitree_ros/blob/master/robots/go2_description/urdf/go2_description.urdf)
- [go2_description README](https://github.com/unitreerobotics/unitree_ros/blob/master/robots/go2_description/README.md)
- [unitree_ros repository](https://github.com/unitreerobotics/unitree_ros)
- [unitree_ros2 repository](https://github.com/unitreerobotics/unitree_ros2)
- [Obtaining URDF and SDK resources](https://support.unitree.com/home/en/developer/Obtain%20SDK)
- Related pages: [3.3 Go2 Unitree ROS2](3.3-Go2-Unitree-ROS2), [Configuring the Intel RealSense D435i Depth Camera](Configuring-the-Intel-RealSense-D435i-Depth-Camera), [Utilizing rviz2 to Visualize Point Clouds](Utilizing-rviz2-to-Visualize-Point-Clouds)
