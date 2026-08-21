# FAST-LIO on the Go2

FAST-LIO2 is a LiDAR-inertial odometry and mapping package. This page covers building the ROS 2 branch against the Go2's built-in L1 LiDAR and IMU, the Foxy build fix it needs, and the LiDAR parser setting that makes it read the L1's point cloud.

> **Status:** In progress <br>
> **Owner:** _Unassigned_ <br>
> **Last verified:** _Not verified_

> **Warning:** FAST-LIO currently builds and publishes odometry on the Go2, but the pose estimate diverges as soon as the robot moves. See [Known Issues](#known-issues) before you rely on the output.

---

## Before You Start

- A working ROS 2 environment on the robot or in a container. The lab's container images are Foxy. See [3.3 Go2 Unitree ROS2](3.3-Go2-Unitree-ROS2).
- A ROS 2 workspace at `~/lio_ws`.
- PCL and Eigen 3.3 or newer installed. See [Reference](#reference) for install guides.
- The Go2 publishing its LiDAR and IMU topics.

> **Note:** The FAST-LIO ROS2 branch supports Foxy but recommends Humble. On Foxy you need the source change in step 3 before it will build.

---

## Background

### What FAST-LIO does

FAST-LIO fuses LiDAR scans with IMU measurements to estimate the robot's pose and build a point cloud map. The IMU provides high-rate motion between scans, the LiDAR corrects the drift. It publishes the registered cloud on `/cloud_registered` and the pose on `/Odometry`.

### What the Go2 publishes

The L1 LiDAR and its IMU are already published by the robot's own stack. You do not need `livox_ros_driver2` for this, because the L1 comes out as a standard `PointCloud2`.

| Topic | Type | Rate | Notes |
| :--- | :--- | :--- | :--- |
| `/utlidar/cloud` | `sensor_msgs/msg/PointCloud2` | about 15.4 Hz | Fields `x`, `y`, `z`, `intensity`, `ring`, `time`. `frame_id` is `utlidar_lidar`. |
| `/utlidar/imu` | `sensor_msgs/msg/Imu` | about 250 Hz | |

### Choosing lidar_type

`lidar_type` selects which parser FAST-LIO uses. Picking the wrong one is silent or produces a confusing error, so this is worth understanding.

| Value | Parser | Behaviour on the Go2 |
| :--- | :--- | :--- |
| `1` | AVIA | Subscribes to `livox_ros_driver2/msg/CustomMsg`, not `PointCloud2`. Never processes the L1 cloud. No error, just no output. |
| `2` | Velodyne-style `PointCloud2` | **Use this.** Matches the L1's `ring` and `time` fields. |
| `4` | MID360 | Expects `tag` and `line` fields. Reports `Failed to find match for field 'tag'` and `'line'`. |

Setting `lidar_type: 2` is what made FAST-LIO start publishing `/cloud_registered` and `/Odometry`, and stopped RViz2 from showing a black screen.

---

## Steps

### 1. Install dependencies

Install PCL and Eigen. See the [PCL Linux downloads page](https://pointclouds.org/downloads/#linux) and the [Eigen 3.3 install notes](https://askubuntu.com/questions/860207/how-to-install-eigen-3-3-in-ubuntu-14-04).

### 2. Clone FAST-LIO into the workspace

Clone the [ROS2 branch of FAST_LIO](https://github.com/hku-mars/FAST_LIO/tree/ROS2) into `~/lio_ws/src`.

> **Note:** `livox_ros_driver2` and `Livox-SDK2` are listed in [Reference](#reference). They are needed for Livox sensors driven directly, not for reading the Go2's `/utlidar/cloud`.

### 3. Apply the Foxy service callback fix

Foxy's `rclcpp` type-checks service callbacks more strictly than later distros. FAST-LIO declares its map save callback with a const request pointer, which Foxy rejects, and the build fails.

Find `map_save_callback` and change the request type from `ConstSharedPtr` to `SharedPtr`. Leave the response type alone.

```cpp
// Before, fails to build on Foxy
void map_save_callback(std_srvs::srv::Trigger::Request::ConstSharedPtr req,
                       std_srvs::srv::Trigger::Response::SharedPtr res)

// After
void map_save_callback(std_srvs::srv::Trigger::Request::SharedPtr req,
                       std_srvs::srv::Trigger::Response::SharedPtr res)
```

> **Note:** The PCL `uint8_t` and `uint16_t` deprecation messages in the build output are warnings. They are not what breaks the build. Ignore them.

### 4. Build

```bash
cd ~/lio_ws
colcon build --symlink-install --packages-select fast_lio
```

### 5. Configure for the L1

Edit the config YAML the launch file loads, in the package's `config` directory. This is the configuration that currently runs:

```yaml
preprocess:
  lidar_type: 2
  scan_line: 18
  blind: 0.5
  point_filter_num: 1
  feature_extract_enable: false
  timestamp_unit: 0

mapping:
  acc_cov: 0.1
  gyr_cov: 0.1
  b_acc_cov: 0.0001
  b_gyr_cov: 0.0001
  fov_degree: 360.0
  det_range: 100.0
  extrinsic_est_en: false
  extrinsic_T: [0.007698, 0.014655, -0.00667]
  extrinsic_R: [1., 0., 0., 0., 1., 0., 0., 0., 1.]
```

> **Warning:** The topic names are not in the block above. Confirm the `common` section of your config points at `/utlidar/cloud` and `/utlidar/imu`, or FAST-LIO subscribes to nothing.

### 6. Run FAST-LIO

> **Status:** Not written yet. Record the exact `ros2 launch` command used.

### 7. View the output in RViz2

Open RViz2 and add `/cloud_registered` and `/Odometry` by topic. See [Using RViz2](Using-RViz2).

---

## Verification

`/cloud_registered` and `/Odometry` are both publishing:

```bash
ros2 topic hz /cloud_registered
ros2 topic echo /Odometry --once
```

The registered cloud appears in RViz2 rather than a black screen.

> **Warning:** Publishing is not the same as being correct. Check the pose against [Known Issues](#known-issues) before trusting it.

---

## Known Issues

### Odometry diverges on movement

**Symptom.** While the Go2 is stationary the estimate holds. A small physical movement makes the position explode. In one run `/Odometry` reached roughly `x=23.7`, `y=158.8`, `z=-125.9` metres after a small movement.

**What has been ruled out.** The IMU is not obviously broken. Stationary, the gyro reads near zero and acceleration reads about `x=3.60`, `y=0.00`, `z=9.64 m/s²`, giving a gravity magnitude near `10.3 m/s²`.

**Leading hypothesis.** The L1 is a non-repetitive solid-state LiDAR being fed through a Velodyne-style parser. The likely causes, in order:

1. Per-point `time` values being interpreted with the wrong unit or origin.
2. Scan ordering or `ring` handling that does not match what the parser assumes.
3. Missing L1-specific preprocessing that this FAST-LIO fork does not have.

> **Note:** The stationary accelerometer reading is worth a second look while diagnosing this. A magnitude of `10.3 m/s²` is about 5 percent above standard gravity, and a non-zero `x` of `3.60 m/s²` implies either a significant mounting tilt or a bias. Neither has been confirmed as a contributing factor.

### RViz2 reports an error about rviz_common/Time

This is a plugin or saved-config problem in RViz2. It is unrelated to FAST-LIO and does not affect the odometry output.

---

## Diagnostics

### Inspect per-point timestamps

This is the next diagnostic step for the divergence issue. It prints the range of `time` values within a single scan. The expected result is a range on the order of one scan duration, roughly 65 ms at 15.4 Hz. A range that is zero, constant, or wildly larger points at the timestamp interpretation.

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import PointCloud2
from sensor_msgs_py import point_cloud2


class Test(Node):
    def __init__(self):
        super().__init__('cloud_time_test')
        self.sub = self.create_subscription(
            PointCloud2, '/utlidar/cloud', self.cb, 10)

    def cb(self, msg):
        pts = list(point_cloud2.read_points(
            msg,
            field_names=['x', 'y', 'z', 'ring', 'time'],
            skip_nans=True))

        times = [float(p[4]) for p in pts]
        print('points:', len(pts))
        print('frame:', msg.header.frame_id)
        print('time min:', min(times))
        print('time max:', max(times))
        print('time range:', max(times) - min(times))
        rclpy.shutdown()


rclpy.init()
rclpy.spin(Test())
```

The result decides the next move:

| Time range | Next step |
| :--- | :--- |
| Around one scan duration | Timestamps are fine. Investigate point and ring preprocessing. |
| Zero or constant | The parser has no intra-scan timing to de-skew with. Correct the timestamp interpretation. |
| Off by a large factor | Check `timestamp_unit` against the L1's actual unit. |

---

## Open Work

> **Status:** Not written yet.

- Write a new LiDAR config and check whether the point cloud still drags in RViz2.
- Record the exact launch command in step 6.
- Run the timestamp diagnostic above and record the result.
- Confirm the `extrinsic_T` and `extrinsic_R` values against the real L1 mounting.

---

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Build fails on `map_save_callback` | Foxy rejects the const request pointer | Apply the change in step 3. |
| Build output full of PCL `uint8_t` deprecation messages | Warnings only | Ignore them. They do not stop the build. |
| `Failed to find match for field 'tag'` or `'line'` | `lidar_type: 4` selects the MID360 parser | Set `lidar_type: 2`. |
| No output at all, no error | `lidar_type: 1` subscribes to a Livox `CustomMsg` topic that does not exist here | Set `lidar_type: 2`. |
| RViz2 shows a black screen | FAST-LIO is not publishing `/cloud_registered` | Check `lidar_type` first, then confirm the config points at `/utlidar/cloud`. |
| `/Odometry` values explode after moving | Open issue | See [Known Issues](#known-issues). |
| RViz2 error mentioning `rviz_common/Time` | Separate plugin or config issue | Unrelated to FAST-LIO. See [Using RViz2](Using-RViz2). |

---

## Reference

- [FAST_LIO, ROS2 branch](https://github.com/hku-mars/FAST_LIO/tree/ROS2)
- [livox_ros_driver2](https://github.com/Livox-SDK/livox_ros_driver2)
- [Livox-SDK2](https://github.com/Livox-SDK/Livox-SDK2/blob/master/README.md)
- [PCL Linux downloads](https://pointclouds.org/downloads/#linux)
- [Installing Eigen 3.3](https://askubuntu.com/questions/860207/how-to-install-eigen-3-3-in-ubuntu-14-04)
- Related pages: [3.3 Go2 Unitree ROS2](3.3-Go2-Unitree-ROS2), [Using RViz2](Using-RViz2), [Setting Up the TF Tree](Setting-Up-the-TF-Tree)
