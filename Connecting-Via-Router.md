# Connecting Via Router

---

This guide explains how to connect your workstation/PC to **Laika (Unitree Go2)** using the onboard **GL.iNet GL-BE3600** Wi-Fi 7 router. It also details how to bridge the Go2 router to the **ARCS Lab Wi-Fi network** (`arcs TMU` / `arcs TMU 5G`) so that both your PC and the Go2 maintain high-speed internal communication while tethered to the internet.

```
+------------------+         Ethernet          +------------------------+
|   Unitree Go2    |<=========================>|   GL-BE3600 Router     |
|   (Robot Body)   |                           | (Mounted on Go2)       |
+------------------+                           +------------------------+
                                                 /                  \
                                    Wi-Fi (5G / 2.4G)         Repeater (Wi-Fi)
                                               /                      \
                                              v                        v
                                     +-----------------+      +-----------------+
                                     |   User PC       |      | ARCS Lab Router |
                                     |  (Workstation)  |      |   (Internet)    |
                                     +-----------------+      +-----------------+
```

### Reference Material
- [Lab Passwords & Credentials](https://arcs-lab-workspace.slack.com/archives/C0BMATU7ARF)
- [IndroRobotics TMU Router Guide](https://indrorobotics.notion.site/TMUU-GO2-3791bb7999b280a8b35ee20da3731af3)
- [GL-INET Interface Guide](https://docs.gl-inet.com/router/en/4/interface_guide/internet_repeater/)

---

## Prerequisites & Credentials

- **Hardware Required:**
  - Unitree Go2 Quadruped Robot
  - Onboard GL.iNet GL-BE3600 Wi-Fi 7 Router (powered & connected via Ethernet)
  - User Workstation / Laptop with Wi-Fi & Ethernet capability
  - Ethernet Cable (Cat6 recommended)

- **Passwords & Keys:**
  > 🔑 **Important:** All Wi-Fi passwords, router admin passwords, and SSH credentials can be found on the private [ARCS Lab Credentials Page](https://github.com/arcs-tmu/laika/wiki/Passwords).

---

## Step 1: Physical Ethernet Connection

1. Ensure the **GL-BE3600 router** mounted on the Go2 is powered on.
2. Verify that an Ethernet cable is securely plugged into:
   - One of the **LAN ports** on the **GL-BE3600 router**.
   - The **Unitree Go2 onboard network port**.
3. Confirm that the status LEDs on both the router and the Go2 network port show active link status.

---

## Step 2: Connect PC to the Go2 Wi-Fi Network

The GL-BE3600 router mounted on the Go2 broadcasts two dedicated Wi-Fi network SSIDs:

- **`TMU-LAIKA-5G`** *(Recommended for high bandwidth & low latency)*
- **`TMU-LAIKIA-2.4G`**

**Instructions:**
1. Open the Wi-Fi settings on your workstation.
2. Select and connect to **`TMU-LAIKA-5G`** (or `TMU-LAIKIA-2.4G`).
3. Enter the network password (found in the [Lab Credentials Page](https://github.com/arcs-tmu/laika/wiki/Passwords)).

---

## Step 3: Access the Router Admin Dashboard

Once connected to the robot's Wi-Fi network, access the GL-BE3600 web interface:

1. Open your web browser (Chrome, Firefox, or Edge).
2. Navigate to:
   ```text
   http://192.168.123.1/#/login
   ```
3. Enter the router **Admin Password** from the [Credentials Page](https://github.com/arcs-tmu/laika/wiki/Passwords) and log in.

---

## Step 4: Tether Internet from the Lab Router (Repeater Mode)

To provide internet access to both your PC and the Go2 robot while remaining on the `192.168.123.x` subnet, configure the GL-BE3600 as a Wi-Fi repeater:

1. In the GL.iNet Dashboard, navigate to **Internet** -> **Repeater** (or **Network** -> **Multi-WAN / Repeater**).
2. Click **Scan** to search for available Wi-Fi networks.
3. Select the ARCS Lab internet network from the list:
   - **`arcs TMU`** or **`arcs TMU 5G`**
4. Enter the lab Wi-Fi password when prompted.
5. Click **Apply** / **Connect**.

> 💡 **Result:** The GL-BE3600 router is now tethered to the lab internet. Your PC and the Go2 robot retain seamless `192.168.123.x` communication while enjoying internet access routed through the lab network.

---

## ⚠️ CRITICAL: Router Reset & IP Re-configuration Instructions

If the router mounted on the Go2 is **rebooted, power-cycled unexpectedly, or reset to factory defaults**, you must re-configure its settings immediately.

### 1. Wi-Fi & Credentials Re-setup
If factory settings were restored:
- Connect to the default GL.iNet SSID printed on the bottom of the router.
- Complete the initial setup wizard.
- Set the Wi-Fi network names (SSIDs) back to:
  - **5GHz:** `TMU-LAIKA-5G`
  - **2.4GHz:** `TMU-LAIKIA-2.4G`
- Re-apply the standard lab passwords.

### 2. Mandatory LAN IP Change (`192.168.123.1`)
> 🚨 **WARNING - DO NOT SKIP THIS STEP:**  
> The factory default LAN IP address for GL.iNet routers is **`192.168.8.1`**. This IP address **conflicts with the lab router**, which also uses `192.168.8.1`.  
> 
> Furthermore, the **Unitree Go2 internal system requires the `192.168.123.x` subnet** to communicate over Ethernet.

**To change the IP address:**
1. Navigate to **Network** -> **LAN IP** in the GL-BE3600 dashboard.
2. Change the **IP Address** from `192.168.8.1` to **`192.168.123.1`**.
3. Subnet Mask should remain `255.255.255.0`.
4. Click **Apply**.
5. The router will reboot its network service. Reconnect your PC to `TMU-LAIKA-5G` and verify you can now access the dashboard at:
   ```text
   http://192.168.123.1
   ```

<div style="display: flex; justify-content: center; gap: 20px; align-items: center;">
<img width="40%" src="https://github.com/user-attachments/assets/9feadee1-1efa-4931-b636-52a1a04fd493" />
<img width="40%" src="https://github.com/user-attachments/assets/0fe95319-d3dc-469a-a0e6-618acf8444ba" />
<p><strong>Figure 1.</strong> The window on the left side is our lab router dashboard, the window on the right is our Go2 mounted router dashboard.</p>
</div>

---

## Network Quick Reference Table

| Device / Interface | SSID / Connection | IP Address / URL | Subnet | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **GL-BE3600 Router (Go2)** | `TMU-LAIKA-5G` / `TMU-LAIKIA-2.4G` | `192.168.123.1` | `192.168.123.x` | Admin Dashboard (`http://192.168.123.1/#/login`) |
| **Unitree Go2 Robot** | Onboard Ethernet | `192.168.123.x` | `192.168.123.x` | Internal communication interface |
| **Lab Network (Upstream)**| `arcs TMU` / `arcs TMU 5G` | `192.168.8.1` (Gateway) | `192.168.8.x` | Lab Internet Source |
| **User PC** | Connected to `TMU-LAIKA-5G` | Assigned via DHCP (`192.168.123.x`) | `192.168.123.x` | Can access both Go2 and Internet |

---

## Troubleshooting & Verification

When testing sometimes even while connected to the router the connection wasn't properly working. One general fix you should always try is restarting your PC, connecting to the TMU-LAIKA-5/2.4G network, and opening the dashboard in an Incognito window.

### Test 1: Check Connection to the Router
Run the following command on your workstation terminal:
```bash
ping 192.168.123.1
```
*If unreachable:* Ensure your Wi-Fi is connected to `TMU-LAIKA-5G` and check if the router IP was accidentally reset to `192.168.8.1`.

### Test 2: Check Connection to Go2 Robot
```bash
ping 192.168.123.161  # Or designated Go2 IP
```

### Test 3: Verify Internet Tethering
```bash
ping 8.8.8.8
```
*If unreachable:* Re-check Step 4 to ensure the GL-BE3600 is connected to `arcs TMU` in Repeater mode.

---