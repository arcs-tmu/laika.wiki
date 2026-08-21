# Page Template and Style Guide

This page defines the structure every wiki page follows. Copy the skeleton in [The Template](#the-template), fill it in, and delete any optional section you do not need.

The goal is that an undergraduate who has never touched the robot can open a page, follow it top to bottom, and know whether it worked.

---

## Page Types

Every page is one of two types. Pick one before you start writing.

| Type | Purpose | Example |
| :--- | :--- | :--- |
| **Procedure** | The reader performs steps and ends with a working result. | `2.2 Connecting Via Ethernet` |
| **Reference** | The reader looks something up or learns how a system works. No steps to follow. | `3.3 Unitree Package Breakdown and Convention` |

---

## Page Numbering

Every page file name starts with its section number. The number is not repeated in the `# H1` title.

| Section | Covers |
| :--- | :--- |
| `1.` | Introduction and hardware handling |
| `2.` | Connecting to the robot |
| `3.` | Unitree tooling: the app, the SDK, ROS 2 |
| `4.` | Control |
| `5.` | Perception and visualisation |
| `A.` | Appendix: this template and anything else about the wiki itself |

Rules:

1. A new page takes the next free number in its section, for example `5.5-...`. Do not renumber existing pages to make room.
2. Stay at two levels. If you need a third, the parent section is doing too much and should be split.
3. A new section needs a landing page, for example `6.-Navigation.md`, listing its child pages.
4. Add the page to the index on [Home](Home) in the same commit. The index is maintained by hand.

---

## Required Sections

| Section | Procedure | Reference | Notes |
| :--- | :--- | :--- | :--- |
| Title (`# H1`) | Required | Required | One per page. Matches the file name without the section number, for example `5.1-Using-RViz2.md` has the title `# Using RViz2`. |
| Summary paragraph | Required | Required | 1-3 sentences, no heading above it. |
| Status block | Required | Required | Status, owner, last verified date. End each line with `<br>` so it renders as three lines. |
| `## Before You Start` | Required | Not used | Hardware, network, prior pages. |
| `## Steps` | Required | Not used | Numbered `### H3` sub-headings. |
| `## Verification` | Required | Not used | How the reader confirms success. |
| `## Troubleshooting` | Required | Optional | Table of symptom and fix. |
| `## Reference` | Required | Required | Links out. Always last. |
| `## Background` | Optional | Required | Explanation, diagrams, tables. |

---

## Style Rules

1. Write in plain, direct sentences. Say what to do and what will happen.
2. No filler. Delete words like "simply", "seamless", "powerful", "robust", "streamline", "comprehensive".
3. No em dashes. Use a period, a comma, or a colon.
4. No opinions unless they are a lab decision. "Use the 5 GHz network" is fine. "The 5 GHz network is amazing" is not.
5. Second person, present tense. "Open the terminal", not "the user should open the terminal".
6. No decorative emoji in headings or body text.
7. Every command goes in a fenced code block with a language tag. One task per block.
8. Every IP address, password field, SSID, file path, and topic name goes in backticks.
9. Never write a real password, key, or token. Link to the credentials page instead.
10. Numbers and units: `192.168.123.18`, `500 Hz`, `5 GHz`, `Cat6`.
11. Link to other wiki pages with `[Page Title](Page-File-Name)`, for example `[2.2 Connecting Via Ethernet](2.2-Connecting-Via-Ethernet)`. Never paste a full `github.com/.../wiki/...` URL.
12. If something is unfinished, mark the section `> **Status:** Not written yet.` Do not leave a page containing only `WIP`.

---

## Callouts

Use these three, written exactly as shown. Do not invent new ones.

> **Note:** Extra context the reader can act on. Not required to finish the task.

> **Warning:** Skipping this causes the procedure to fail or produces wrong results.

> **Danger:** Skipping this can damage the robot or injure someone.

---

## The Template

Copy everything inside the block below into a new page.

````markdown
# Page Title

One to three sentences stating what this page covers and what the reader will have at the end.

> **Status:** Complete / In progress / Not written yet <br>
> **Owner:** Name <br>
> **Last verified:** YYYY-MM-DD, Go2 firmware x.y.z, Ubuntu 20.04

---

## Before You Start

- Laika powered on and standing. See [1.1 Robot Setup](1.1-Robot-Setup).
- Host PC connected to the `192.168.123.x` subnet. See [2.2 Connecting Via Ethernet](2.2-Connecting-Via-Ethernet).
- Packages installed: `ros-humble-desktop`, `git`, `cmake`.

> **Danger:** Put the robot on a test stand before running any command that drives the joint motors.

---

## Steps

### 1. Configure the host interface

State what this step accomplishes in one sentence, then give the command.

```bash
ping 192.168.123.18
```

Describe the expected output.

### 2. Launch the node

```bash
source ~/unitree_ros2/setup.sh
ros2 launch go2_control start.launch.py
```

> **Warning:** Source `setup.sh` in every new terminal. ROS 2 will not find the Unitree message types otherwise.

---

## Verification

State the one check that proves the procedure worked.

```bash
ros2 topic echo /sportmodestate
```

The terminal prints joint positions, foot force values, and IMU data continuously. If it prints nothing for 10 seconds, go to Troubleshooting.

![Expected output](https://github.com/user-attachments/assets/REPLACE-ME)

**Figure 1.** Terminal output of a healthy `/sportmodestate` stream.

---

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `ping` times out | Host PC is on the wrong subnet | Set a static IP of `192.168.123.51`. See [2.2 Connecting Via Ethernet](2.2-Connecting-Via-Ethernet). |
| Robot ignores commands | Another user is bound in the app | Unbind the app session. See [2.1 Connecting Via Phone App](2.1-Connecting-Via-Phone-APP). |
| `ros2 topic list` is empty | `setup.sh` not sourced | Run `source ~/unitree_ros2/setup.sh`. |

---

## Reference

- [Unitree SDK2 repository](https://github.com/unitreerobotics/unitree_sdk2)
- [Unitree developer portal](https://support.unitree.com/home/en/developer/about_Go2)
- Related pages: [3.2 Go2 Unitree SDK](3.2-Go2-Unitree-SDK), [3.4 Go2 Unitree ROS2](3.4-Go2-Unitree-ROS2)
````

---

## Sample Formatting

Use these forms and nothing fancier.

### Commands

One block per task. Comment lines explain, they do not replace prose.

```bash
cd ~/unitree_sdk2
mkdir build && cd build
cmake ..
make
```

### Inline values

The robot answers at `192.168.123.18`. The default SSH user is `unitree`. Edit `~/unitree_ros2/setup.sh` and set `<NetworkInterface name="eth0"/>`.

### Tables

Left-align every column with `:---`.

| Interface | Address | Subnet |
| :--- | :--- | :--- |
| Go2 onboard computer | `192.168.123.18` | `192.168.123.x` |
| Host PC (static) | `192.168.123.51` | `192.168.123.x` |

### Images

Host images on GitHub. Always add a bold figure caption below.

```markdown
<img width="700" src="https://github.com/user-attachments/assets/REPLACE-ME" />

**Figure 1.** Router dashboard after the LAN IP change.
```

### Diagrams

Use a fenced plain-text block for network and message-flow diagrams. It stays readable in any renderer.

```text
+------------------+   ROS 2 DDS    +---------------------+
| Host PC          | -------------> | Onboard ROS 2 node  |
| publishes        |   (Wi-Fi)      | calls SportClient   |
| /cmd_vel         |                |                     |
+------------------+                +---------------------+
```

### Section breaks

Put `---` between top-level sections. Do not put one after the last section.

---

## Rules for AI Assistants

If you use an AI assistant (Claude Code, Copilot, ChatGPT, Cursor) to draft or edit a page, paste the block below into the conversation first. Then check its output against [Style Rules](#style-rules) yourself before committing.

An AI does not know what the hardware actually did. Do not commit a command, an IP address, or an expected output that you have not run.

````text
You are editing a GitHub wiki for a university robotics lab. The audience is
undergraduate students who have not used the hardware before.

Structure:
- Follow the page template in "A.1 Template". Keep the section order:
  Title, summary, status block, Before You Start, Steps, Verification,
  Troubleshooting, Reference. Reference pages use Background instead of
  Before You Start / Steps / Verification.
- Use "> **Note:**", "> **Warning:**", "> **Danger:**" for callouts. Nothing else.
- Separate top-level sections with ---.

Writing:
- Plain, direct sentences. Second person, present tense.
- No em dashes. No filler adjectives. No opinions. No decorative emoji.
- No marketing language. Do not describe anything as seamless, powerful,
  robust, or comprehensive.
- Keep every technical fact from the source text. Do not invent commands,
  IP addresses, version numbers, file paths, or expected output.
- If a fact is missing, write "> **Status:** Not written yet." instead of guessing.
- Never write a real password, key, or token.
````

**Before you commit AI-written text, confirm:**

- [ ] Every command was run on the actual hardware.
- [ ] Every IP address, port, and file path matches the real system.
- [ ] No invented version numbers or feature claims.
- [ ] No credentials in the text.
- [ ] Section order matches this template.
- [ ] Status block updated with your name and today's date.

---

## Reference

- [GitHub Flavored Markdown spec](https://github.github.com/gfm/)
- Related pages: [1. Introduction](1.-Introduction)
