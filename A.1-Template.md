# [Title: Brief Feature or Procedure Name]

> **Overview:** A 1–2 sentence summary of what this page covers and the target outcome.

---

## Prerequisites
* [ ] Go2 powered on with E-Stop ready
* [ ] Connected to robot network (`192.168.123.X`)
* [ ] Required dependency: `[Link to Setup Page]`

---

## Instructions

### Step 1: Environment Setup
Explain the initial configuration or connection step.

```bash
# Verify connection to Go2 onboard computer
ping 192.168.123.161
```

### Step 2: Code Execution
Provide necessary commands to run the task or node.

```bash
ros2 launch go2_control start.launch.py
```

> ⚠️ **Safety:** Suspend the robot on a test stand before testing motor torques.

### Step 3: Verification
Describe expected output or insert a visual proof.

![Expected Output](assets/example.png)  
*Figure 1: Expected posture or successful terminal log.*

---

## Troubleshooting

| Error / Symptom | Solution |
| :--- | :--- |
| Network timeout | Check static IP assignment on host PC |
| Command ignored | Verify E-Stop is disengaged |

---

## References & Links
* 🔗 **Repository:** [GitHub Code Link]
* 📄 **Related Pages:** `[Link to Hardware Maintenance]`
* 📚 **Official Manual:** [Unitree SDK Documentation](https://example.com)