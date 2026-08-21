# Configuring the Intel RealSense D435i Depth Camera

Mount the D435i, build the lab's Docker container, install `librealsense` and `realsense-ros` inside it, and view the depth point cloud in RViz2. At the end of this page you will have a live point cloud from the camera.

> **Status:** In progress <br>
> **Owner:** _Unassigned_ <br>
> **Last verified:** _Not verified_

This page covers two setups. Do the laptop setup first. The onboard setup on Laika is harder and still has open bugs.

| Setup | Camera plugged into | Container runs on | State |
| :--- | :--- | :--- | :--- |
| Laptop loopback | Your laptop | Your laptop | Working |
| Onboard | Laika | Laika (Jetson) | In progress, see [Running on Laika](#running-on-laika) |

---

## Before You Start

- D435i physically mounted on the robot. Follow the [Indro Robotics depth camera mounting guide](https://indrorobotics.notion.site/Installing-a-depth-camera-D435i-1d61bb7999b28082b31bec68a4fa8146).
- The lab's `Go2_Docker` repository cloned, with `Dockerfile.go2` and `Dockerfile.ros2` present.
- Docker installed on the host.
- A USB 3 port for the camera. The D435i needs USB 3 bandwidth for depth at 1280x720.

---

## Steps

### 1. Grant X11 permission on the host

Graphical programs inside the container draw on your host display. Without this they fail with an authentication error.

```bash
xhost +local:
```

> **Warning:** Run this in every new host session, before you start the container. It does not persist across reboots.

### 2. Build the container images

From the repository root:

```bash
docker build -f Dockerfile.go2  -t go2  .
docker build -f Dockerfile.ros2 -t ros2 .
```

### 3. Start the container

```bash
docker run -it \
  --name go2-container \
  --network=host \
  --ipc=host \
  --pid=host \
  --privileged \
  -v "$(pwd)/config:/config" \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
  -e QT_X11_NO_MITSHM=1 \
  go2
```

### 4. Set the network interface

Set the CycloneDDS network interface in the config, as described in the repository README.

| Situation | Interface |
| :--- | :--- |
| Camera plugged into your laptop, no robot connection | `lo` |
| Connected to the robot through the router or Ethernet | Find it with `ifconfig` or `ip addr` |
<img width="1198" height="541" alt="image" src="https://github.com/user-attachments/assets/893be69a-f4cf-4b60-977e-4fb80f05ef39" />
<img width="1285" height="349" alt="image" src="https://github.com/user-attachments/assets/91a0bd1d-8869-4f96-b20e-da17c801f09f" />
<img width="1251" height="336" alt="image" src="https://github.com/user-attachments/assets/4a7a29b0-2d91-4cc7-aab2-cc692d39f019" />


### 5. Confirm RViz2 runs in the container

```bash
rviz2
```

An RViz2 window opens on your host display. If it does not, go to Troubleshooting before continuing.
<img width="1289" height="260" alt="image" src="https://github.com/user-attachments/assets/bc51b47b-9420-4819-afa0-e4f3094ed499" />
If it gives the above error, it means that we did not grant the permission the open the new window for the GUI thing.
Go out of the container and run "xhost +local:" to grant the permission. 
<img width="1223" height="84" alt="image" src="https://github.com/user-attachments/assets/e8187faa-7600-4447-8b02-9432f989f044" />


### 6. Install librealsense

Run these inside the container. This follows the [Linux Debian installation guide](https://github.com/realsenseai/librealsense/blob/master/doc/distribution_linux.md#installing-the-packages).

Add the repository key:

```bash
sudo mkdir -p /etc/apt/keyrings
curl -sSf https://librealsense.realsenseai.com/Debian/librealsenseai.asc | \
  gpg --dearmor | sudo tee /etc/apt/keyrings/librealsenseai.gpg > /dev/null
```

Add the repository:

```bash
sudo apt-get install apt-transport-https
echo "deb [signed-by=/etc/apt/keyrings/librealsenseai.gpg] https://librealsense.realsenseai.com/Debian/apt-repo `lsb_release -cs` main" | \
  sudo tee /etc/apt/sources.list.d/librealsense.list
sudo apt-get update
```

Install the packages:

```bash
sudo apt-get install librealsense2-dkms
sudo apt-get install librealsense2-utils
sudo apt-get install librealsense2-dev
sudo apt-get install librealsense2-dbg
```

Confirm the camera is detected:

```bash
realsense-viewer
```

The viewer window opens and lists the D435i.

> **Note:** Step 1 of the `realsense-ros` install guide covers installing ROS 2. Skip it. The container image already has ROS 2.

### 7. Build realsense-ros

Still inside the container:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src/
git clone https://github.com/realsenseai/realsense-ros.git -b ros2-master
cd ~/ros2_ws
```

Resolve dependencies. `librealsense2` is skipped because it was installed from the Debian repository in step 6, not through `rosdep`.

```bash
sudo apt-get install python3-rosdep -y
sudo rosdep init --include-eol-distros
sudo rosdep update --include-eol-distros
rosdep install -i --from-path src --rosdistro $ROS_DISTRO --skip-keys=librealsense2 -y
```

Build:

```bash
colcon build
```

Source the workspace:

```bash
export ROS_DISTRO=foxy
source /opt/ros/$ROS_DISTRO/setup.bash
cd ~/ros2_ws
. install/local_setup.bash
```

### 8. Launch the camera node

Use `ros2 launch`, not `ros2 run`. The `ros2 run` form does not publish a point cloud.

```bash
ros2 launch realsense2_camera rs_launch.py depth_module.depth_profile:=1280x720x30 pointcloud.enable:=true
```

For reference, the `ros2 run` form is:

```bash
ros2 run realsense2_camera realsense2_camera_node --ros-args -p enable_color:=false -p spatial_filter.enable:=true -p temporal_filter.enable:=true
```

### 9. View the point cloud in RViz2

Open a new terminal in the container and start RViz2:

```bash
rviz2
```
<img width="1053" height="487" alt="image" src="https://github.com/user-attachments/assets/15811f53-a288-47d2-a6c4-318b7717cc43" />


1. RViz2 opens showing errors. This is expected until you set the frame.
2. Change **Fixed Frame** from `map` to the frame the camera publishes. It is normally `camera_depth_optical_frame`.
3. Click **Add**, then the **By topic** tab.
4. Pick the point cloud topic you want. Several topics are listed, some grouped in folders.

<img width="1037" height="585" alt="image" src="https://github.com/user-attachments/assets/aa0c2629-ee6f-43bb-8b8c-3d0a8520801d" />
<img width="1018" height="693" alt="image" src="https://github.com/user-attachments/assets/e809e4fb-e5f0-4a06-bc22-bd8c240e0b7c" />

---

## Verification

The point cloud updates live in RViz2 as you move the camera.

<img width="930" height="524" alt="RViz2 with the RealSense point cloud" src="https://github.com/user-attachments/assets/856ed85e-b60a-4f35-9443-98304c0d7d74" />

**Figure 1.** _Caption needed. Carried over from the previous version of this page._

---

## Running on Laika

> **Status:** In progress.

Running the driver in a container on Laika and connecting from a container on a client PC needs several changes. The Jetson platform behaves differently from an x86 laptop.

### Differences from the laptop setup

| Change | Reason |
| :--- | :--- |
| Mount `.Xauthority` into the container | Needed to run `realsense-viewer` over the network display. |
| Use the Jetson install instructions for `librealsense` | See the [Jetson installation guide](https://github.com/realsenseai/librealsense/blob/master/doc/installation_jetson.md). The Debian packages in step 6 are not the right ones. |
| Use `pointcloud__neon_` instead of `pointcloud` | The Jetson build uses the NEON-accelerated point cloud filter. |
| Pass `initial_reset:=true` | Without it the camera throws a hardware error on first start. |
| Pass `enable_color:=false` | The color stream is broken. A fix is still open. |

> **Warning:** The driver crashes after prolonged use. See the issues in [Reference](#reference). There is no fix yet.

### Launch command on the Jetson

The launch file is at `/root/ros2_ws/install/realsense2_camera/share/realsense2_camera/launch/rs_launch.py` if you need to inspect or edit it.

```bash
ros2 launch realsense2_camera rs_launch.py \
  depth_module.depth_profile:=1280x720x30 \
  pointcloud__neon_.enable:=true \
  initial_reset:=true \
  enable_color:=false \
  pointcloud__neon_.stream_filter:=1
```

### Container command on the Jetson

Note the added `XAUTHORITY` variable and the `.Xauthority` mount.

```bash
sudo docker run -it \
  --name go2-container \
  --network=host \
  --ipc=host \
  --pid=host \
  --privileged \
  -v "$(pwd)/config:/config" \
  -e DISPLAY="$DISPLAY" \
  -e XAUTHORITY=/root/.Xauthority \
  -v /home/unitree/.Xauthority:/root/.Xauthority:ro \
  -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
  -e QT_X11_NO_MITSHM=1 \
  arcs-go2
```
<img width="1300" height="693" alt="image" src="https://github.com/user-attachments/assets/ecaa6454-66e5-48a8-b93a-7e6c766f4e8d" />
<img width="1285" height="752" alt="image" src="https://github.com/user-attachments/assets/4bb3afc3-13ec-4f8e-845b-ac0d8128b8e3" />
<img width="1285" height="681" alt="image" src="https://github.com/user-attachments/assets/23fa7e44-2e43-49c5-937f-820f3178c0e3" />

---

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `X11 connection rejected because of wrong authentication` | X11 permission not granted | Run `xhost +local:` on the host. On the Jetson, also mount `.Xauthority`. See [this thread](https://stackoverflow.com/questions/24492820/x11-connection-rejected-because-of-wrong-authentication). |
| No window appears when you run `rviz2` or `realsense-viewer` | `DISPLAY` not passed, or the X11 socket not mounted | Recheck the `-e DISPLAY` and `-v /tmp/.X11-unix` arguments in the `docker run` command. |
| RViz2 opens full of errors after launch | Fixed Frame is still `map` | Set Fixed Frame to `camera_depth_optical_frame`. |
| No point cloud topic in **By topic** | Started with `ros2 run` | Use the `ros2 launch` command in step 8 with `pointcloud.enable:=true`. |
| `rosdep install` fails on `librealsense2` | `librealsense2` came from the Debian repository, not `rosdep` | Include `--skip-keys=librealsense2`. |
| Hardware error on camera start (Jetson) | Camera not reset | Add `initial_reset:=true` to the launch command. |
| Color stream fails or hangs | Known bug | Add `enable_color:=false`. |
| Driver crashes after running a while | Known bug, no fix | Restart the node. See the issues in Reference. |
| Depth stream drops at 1280x720 | USB 2 port or a low-bandwidth cable | Use a USB 3 port and cable. |

---

## Reference

- [Indro Robotics depth camera mounting guide](https://indrorobotics.notion.site/Installing-a-depth-camera-D435i-1d61bb7999b28082b31bec68a4fa8146)
- [realsense-ros repository](https://github.com/realsenseai/realsense-ros)
- [librealsense Linux distribution guide](https://github.com/realsenseai/librealsense/blob/master/doc/distribution_linux.md#installing-the-packages)
- [librealsense Jetson installation guide](https://github.com/realsenseai/librealsense/blob/master/doc/installation_jetson.md)
- Related pages: [Utilizing rviz2 to Visualize Point Clouds](Utilizing-rviz2-to-Visualize-Point-Clouds), [3.3 Go2 Unitree ROS2](3.3-Go2-Unitree-ROS2)

### Open upstream issues

Tracked while working on the onboard setup.

- [realsense-ros #1327](https://github.com/realsenseai/realsense-ros/issues/1327)
- [realsense-ros #1533](https://github.com/realsenseai/realsense-ros/issues/1533)
- [realsense-ros #1545](https://github.com/realsenseai/realsense-ros/issues/1545)
- [realsense-ros #3397](https://github.com/realsenseai/realsense-ros/issues/3397)
- [realsense-ros #3403](https://github.com/realsenseai/realsense-ros/issues/3403)
- [realsense-ros #3479](https://github.com/realsenseai/realsense-ros/issues/3479)
- [librealsense #13763](https://github.com/realsenseai/librealsense/issues/13763)
