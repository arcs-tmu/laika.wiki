# Connecting Via Phone App

There are multiple ways to download and install the official app required to control the robot dog.

### ‼️ **CAUTION** ‼️
**You must unbind your device before finishing your session.** Only one user can be bound to the robot at a time. Failing to unbind will prevent future users from connecting to the robot.

### Reference Material

* **Option 1:** [Unitree GO App Notion Guide](https://indrorobotics.notion.site/Unitree-GO-App-d460d718b37e4393a616cab80cf11a40)
* **Option 2:** [Quadruped.de App Binding Documentation](https://www.docs.quadruped.de/projects/go2/html/controller.html#app-binding)
* **Option 3:** Search for **“Unitree Go”** directly on the Google Play Store or Apple App Store.

> 💡 **Note:** The Unitree GO App includes a built-in section for *Courses and Guides* detailing how to operate both the Go2 and the app features.

---

## Setup Steps

1. Open the **Unitree Go** App and tap on **`+ Add Robot Dog`**.
2. When prompted to search for nearby devices, select **Allow** for the necessary permissions.
3. Select your robot from the list. For Laika, choose **`Go2_56627`**.
4. Set the *Robot Dog Name* to **Laika** and leave the *Remarks* field empty.
5. Choose your preferred binding method below (AP Mode or Wi-Fi Mode).

<div style="display: flex; justify-content: center; gap: 20px; align-items: center;">
<img width="40%" src="https://github.com/user-attachments/assets/5834f87a-f5bc-408b-8653-3c64b53620ca" />
<img width="40%" src="https://github.com/user-attachments/assets/6f49674a-6882-49c4-b1c9-82931574b78e" />
</div>

### Method A: AP Mode (Access Point / Hotspot)
1. Set up the local network settings for the robot dog:
   * **Name:** `Laika`
   * **Password:** *[Create any password you prefer]*
2. The app will attempt to connect to the dog using your phone's Wi-Fi/Hotspot settings (accept any prompts asking for Location or Wi-Fi permissions).
3. The app should automatically connect you to the Laika network. 

**Troubleshooting Auto-Connect Issues:**
If it fails to auto-connect, perform the following steps:
* **Disable your cellular data** entirely.
* Manually open your phone's network settings, select the **Laika** Wi-Fi network, and enter the password you just configured.

> Functionality of the App is documented [here](https://github.com/arcs-tmu/Go2_Docker/wiki/Go2-App-Functionality).