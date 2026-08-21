# Using RViz2

RViz2 is the ROS 2 visualisation tool. It draws whatever the robot is publishing: the robot model, camera images, point clouds, coordinate frames, and IMU orientation. This page covers launching it, adding topics, and installing the IMU plugin.

> **Status:** In progress <br>
> **Owner:** _Unassigned_ <br>
> **Last verified:** _Not verified_

---

## Before You Start

- A ROS 2 environment with topics being published. Nothing appears in RViz2 if nothing is publishing.
- RViz2 installed. The lab's Foxy container images already include it, so there is nothing to install if you are working inside one. To install it elsewhere, follow the [RViz user guide](https://docs.ros.org/en/humble/Tutorials/Intermediate/RViz/RViz-User-Guide/RViz-User-Guide.html).
- If you are running inside a container, X11 forwarding must be set up or no window appears. See step 1 of [Configuring the Intel RealSense D435i Depth Camera](Configuring-the-Intel-RealSense-D435i-Depth-Camera).

---

## Background

### What RViz2 shows

RViz2 does not know anything about the robot on its own. Every element on screen is a **display**, and each display subscribes to a topic. If a topic is not being published, its display shows an error and nothing is drawn.

### The interface

| Area | What it does |
| :--- | :--- |
| **Displays** panel, left | The list of active displays. Add, remove, and configure them here. |
| **Global Options** | Holds **Fixed Frame**, the coordinate frame everything is drawn relative to. |
| 3D view, centre | The scene. Left-drag to rotate, scroll to zoom, middle-drag to pan. |
| **Add** button | Adds a display, either by type or by topic. |
| **Views** panel, right | Camera behaviour, such as orbit or top-down. |

<!-- Add screenshot here -->

**Figure 1.** _Image needed: the RViz2 window with the Displays panel, 3D view, and Views panel labelled._

### Fixed Frame

Fixed Frame is the most common source of confusion. Everything is drawn relative to it, so if it names a frame that nothing is publishing, RViz2 shows errors and an empty scene.

It defaults to `map`, which usually does not exist yet. Set it to a frame that is actually being published, such as the robot's root link or a camera frame. See [Setting Up the TF Tree](Setting-Up-the-TF-Tree) for where those frames come from.

### Common displays

| Display | Typical topic | Shows |
| :--- | :--- | :--- |
| RobotModel | `/robot_description` | The robot's links and geometry |
| TF | `/tf`, `/tf_static` | Coordinate frame axes |
| PointCloud2 | Camera or LiDAR topic | 3D points |
| Image | Camera topic | A camera feed in a panel |
| LaserScan | LiDAR topic | 2D scan points |
| Odometry | Odometry topic | Position and heading arrows |
| Imu | IMU topic | Orientation, requires the plugin below |

---

## Steps

### 1. Launch RViz2

```bash
rviz2
```

### 2. Set the Fixed Frame

In the **Displays** panel, open **Global Options** and set **Fixed Frame** to a frame that exists. The dropdown lists the frames currently being published.

### 3. Find out what is being published

In a second terminal:

```bash
ros2 topic list
```

To check a topic is actually carrying data before you add it:

```bash
ros2 topic echo <topic_name> --once
```

### 4. Add a display

1. Click **Add** at the bottom of the Displays panel.
2. Open the **By topic** tab. This lists only topics that are currently published, which is easier than guessing the type.
3. Select the topic and click **OK**.
4. Expand the new display in the Displays panel to adjust size, colour, and history length.

<!-- Add screenshot here -->

**Figure 2.** _Image needed: the Add display dialog on the By topic tab._

> **Note:** A display with a red error message usually means the topic stopped publishing, or the Fixed Frame cannot be connected to that topic's frame.

### 5. Save your layout

Rebuilding a set of displays every session is slow. Use **File** > **Save Config As** to write a `.rviz` file, then load it directly:

```bash
rviz2 -d my_config.rviz
```

---

## Viewing IMU Data

RViz2 has no IMU display built in. The `imu_tools` package adds one.

### 1. Install the plugin

```bash
sudo apt update
sudo apt install ros-foxy-imu-tools
```

> **Note:** The lab's container images are Foxy, so the package name is `ros-foxy-imu-tools`. On another distro, substitute its name, for example `ros-$ROS_DISTRO-imu-tools`.

### 2. Source the environment and relaunch

RViz2 loads plugins at startup, so it has to be restarted after installing one.

```bash
source /opt/ros/foxy/setup.bash
rviz2
```

### 3. Add the IMU display

Click **Add**, then **By topic**, and select the IMU topic. The display draws the sensor's orientation as a set of axes.

<!-- Add screenshot here -->

**Figure 3.** _Image needed: the IMU display showing orientation axes._
<img width="1231" height="720" alt="image" src="https://github.com/user-attachments/assets/30c76ac0-c315-4fd2-8f39-62d22bedc303" />
<img width="461" height="466" alt="image" src="https://github.com/user-attachments/assets/db9a89d9-b636-4ef9-be2e-2a8d442fe8d6" />

---

## Verification

RViz2 opens, the Fixed Frame dropdown lists real frames, and a display added from **By topic** draws data that updates as the robot moves. No display shows a red error.

---

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| No window opens | Running in a container without X11 access | Run `xhost +local:` on the host and confirm `DISPLAY` and `/tmp/.X11-unix` are passed to the container. |
| Scene is empty, displays show errors | Fixed Frame names a frame nobody publishes, usually the default `map` | Set Fixed Frame to a frame from the dropdown. See [Setting Up the TF Tree](Setting-Up-the-TF-Tree). |
| **By topic** tab lists nothing | Nothing is publishing, or the ROS 2 environment is not sourced | Run `ros2 topic list` in the same shell. If it is also empty, source your workspace and check the DDS network interface. |
| Topic is in `ros2 topic list` but the display stays blank | The publisher is advertising but not sending | Run `ros2 topic echo <topic_name>` to confirm messages arrive. |
| IMU display is not in the Add dialog | Plugin installed while RViz2 was running | Close RViz2, source the environment, and start it again. |
| `Unable to locate package ros-foxy-imu-tools` | Package index out of date | Run `sudo apt update` first. |
| Point cloud appears but in the wrong place | Camera frame not connected to the Fixed Frame | Confirm the TF tree links the camera frame to the robot. See [Setting Up the TF Tree](Setting-Up-the-TF-Tree). |

---

## Reference

- [RViz user guide](https://docs.ros.org/en/humble/Tutorials/Intermediate/RViz/RViz-User-Guide/RViz-User-Guide.html)
- [imu_tools package index](https://index.ros.org/p/imu_tools/)
- [imu_tools repository index](https://index.ros.org/r/imu_tools/)
- Related pages: [Setting Up the TF Tree](Setting-Up-the-TF-Tree), [Configuring the Intel RealSense D435i Depth Camera](Configuring-the-Intel-RealSense-D435i-Depth-Camera), [Utilizing rviz2 to Visualize Point Clouds](Utilizing-rviz2-to-Visualize-Point-Clouds)
