# Connecting Via Ethernet

If you need to interface directly with the robot's onboard computer for development, ROS2 deployment, or advanced configuration, you can establish a direct network connection using a LAN cable.

### Reference Material

* **Option 1:** [[Quadruped.de ROS2 Driver Documentation](https://www.docs.quadruped.de/projects/go2/html/go2_ros2_driver.html)](https://www.docs.quadruped.de/projects/go2/html/go2_ros2_driver.html)
* **Option 2:** [[Indro Robotics Connection Guide](https://indrorobotics.notion.site/How-to-connect-with-GO2-1d51bb7999b280b6b1c1c7107cd8dae0#1d61bb7999b280c8981fcaafc5b71def)](https://indrorobotics.notion.site/How-to-connect-with-GO2-1d51bb7999b280b6b1c1c7107cd8dae0#1d61bb7999b280c8981fcaafc5b71def)
* **Option 3:** [[Indro Robotics FAQ Section](https://indrorobotics.notion.site/FAQ-fa4c7ee25aff42989c60b57ae1bf44e2#3561bb7999b280a1941ad56726338997)](https://indrorobotics.notion.site/FAQ-fa4c7ee25aff42989c60b57ae1bf44e2#3561bb7999b280a1941ad56726338997)

---

## Network Interface Configuration

When connecting to the robot for the first time via a LAN cable, you must manually assign a static IP address to your Host PC's Ethernet interface so it can communicate on the robot's default subnet (`192.168.123.X`).

### Step 1: Configure Your Host PC (Ubuntu)

1. Connect the LAN cable from your Host PC to the Ethernet port on the Go2.
2. Open your system **Settings** and navigate to **Network**.
3. Under the Wired section, click the **+** icon to create a new connection profile.
4. Switch to the **IPv4 Settings** tab.
5. Change the *IPv4 Method* drop-down menu from *Automatic (DHCP)* to **Manual**.
6. In the **Addresses** section, add a new row with the following configurations:
* **IP Address:** `192.168.123.51` *(This assigns .51 to your PC; do not use .18 as that is reserved for the robot)*
* **Netmask:** `24` *(or 255.255.255.0)*
* **Gateway:** *[Leave Blank]*


7. Click **Save** and then toggle the network switch off and back on to restart the interface.

### Step 2: Verify Host Network Interface

Open a terminal on your Host PC and check your local configuration by typing:

```bash
ifconfig

```

*Verify that your wired network interface reflects your manually assigned static IP address (`192.168.123.51`).*

### Step 3: Test Connection (Ping the Robot)

To confirm that your computer can successfully discover and communicate with the robot over the physical link, ping the Go2's default hardware address:

```bash
ping 192.168.123.18

```

*You should see active, low-latency reply packets. Press `Ctrl + C` to stop the ping test.*

---

## Accessing the Robot via SSH

Once network communication is verified, you can launch a secure shell session into the onboard computer. The `-X` flag is included to enable X11 forwarding, allowing graphical applications running on the robot to be rendered directly on your host machine's interface.

Run the following command in your terminal:

```bash
ssh -X unitree@192.168.123.18

```

When prompted for authentication, enter the default credentials:

* **Default Password:** `123`