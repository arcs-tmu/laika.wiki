# Configuring ROS2 Package

This guide details how to install and configure the official Unitree ROS2 environment on the Go2 platform. Because we are working with the **Go2 EDU** edition, you have the flexibility to deploy and run your autonomy stack either directly on the robot’s onboard hardware or offloaded onto an external workstation.

### Reference Material

* **Official Website:** [[ROS2 Documentation](https://www.ros.org/)](https://www.ros.org/)
* **Source Repository:** [[Unitree ROS2 GitHub Repository](https://github.com/unitreerobotics/unitree_ros2)](https://github.com/unitreerobotics/unitree_ros2)

---

## Part 1: Deployment Strategies (Onboard vs. Laptop)

Before configuration, weigh the trade-offs based on your current mission parameters:

### Option 1: Run ROS2 Onboard (Directly on the Robot)

* **Pros:** * **Fully Autonomous:** The robot is self-contained and operates entirely detached from a laptop or base station after deployment.
* **Ultra-Low Latency:** Minimum network latency between sensor data ingestion (perception) and actuator response (control loops).
* **Best For:** Outdoor field testing, long-range SLAM navigation, vision-based object tracking, and edge AI inference.


* **Cons:** * Limited computing constraints compared to a desktop workstation.
* More cumbersome debugging workflow (relying on SSH terminals, remote logs, and headless configurations).
* Intensive package compilations can be slow.
* Custom workloads face resource contention (CPU/RAM sharing) with core proprietary systems.



### Option 2: Run ROS2 Offboard (On Your Laptop Workstation)

* **Pros:**
* **Superior Developer Experience:** Immediate access to rapid-feedback graphical debugging suites like RViz, Foxglove Studio, and localized IDE debuggers.
* Faster workspace builds (`colcon build`) and painless third-party package installations.
* Zero risk of destabilizing the robot’s core underlying factory OS files.


* **Cons:**
* **Network Dependent:** Requires an uninterrupted wireless connection to the robot's local AP or router network.
* Susceptible to high packet latency or signal dropouts, which can abruptly halt autonomous safety routines.
* The robot is not self-contained; edge processing is throttled by your local wireless network bandwidth.



---

## Part 2: Step-by-Step Onboard Setup

Follow these steps to establish a terminal pipeline and clone the ROS2 package repository onto the robot's onboard system.

### Step 1: Secure an SSH Shell and Share Internet Access

Because downloading repositories requires an external network connection, the most efficient method is to tether your cellular network directly to the robot over a USB connection.

1. Turn on the Go2, connect your Host PC via Ethernet, and open a terminal:
```bash
ssh unitree@192.168.123.18

```


2. Enter the system password: `123`
3. Physically connect a smartphone to the robot's internal USB port using a data-capable cable.
4. On the smartphone, navigate to system network settings and enable **USB Network Tethering**.
5. Test the shared internet pipeline from within the robot's terminal:
```bash
ping -c 4 google.com

```


*Verify that network bytes are actively being transmitted and received.*

### Step 2: Clean Up Terminal Tools & Dependencies

The stock operating system comes pre-installed with the limited `vi` text editor. For faster workspace modifications, install a modern visual terminal editor before managing repository directories:

```bash
sudo apt update
sudo apt install -y vim

```

### Step 3: Clone and Configure the Package

1. Clone the official repository into your workspace directory:
```bash
git clone https://github.com/unitreerobotics/unitree_ros2.git

```


2. Identify the active system network interface associated with the default subnet address `192.168.123.18`:
```bash
ifconfig

```


*Take note of the exact hardware interface string designation (on this platform, it is typically labeled `eth0`).*
3. Edit the custom configuration initialization script using your newly installed editor:
```bash
vim unitree_ros2/setup.sh

```


4. Find the network interface variable mapping line and update it with your confirmed interface name (e.g., `eth0`). Save and exit the file.

> 💡 **Implementation Note:** Depending on your current system setup, check your global environment paths. You may need to open your persistent system initialization configuration (`vim ~/.bashrc`) and comment out or adjust any pre-existing hardcoded environment conflicts at the bottom of the file to ensure the new ROS2 scripts source cleanly.

---

## Part 4: Verifying the Node Communication pipeline

Once configured, verify that your ROS2 environment is actively capturing and echoing core hardware messaging channels.

Initialize your environment variables and poll the real-time movement state topic:

```bash
source ~/unitree_ros2/setup.sh
ros2 topic echo /sportmodestate

```

* **Success Indicator:** The terminal should continuously scroll structural system JSON or YAML objects tracking variables like foot force metrics, positional trajectory updates, and core IMU data without throwing dropped connection or timeout alerts.*

---