# Robot Setup & Power Management

This section covers the standard operating procedures for safely powering, shutting down, and recharging the Unitree Go2 EDU hardware platform (`Laika`).

---

## ⚡ Powering On the Go2

To boot the onboard computers and initialize the joint motor controllers, follow this dual-press sequence:

1. Locate the physical power button on the side of the robot's main chassis.
2. **Press the button once briefly.**
3. Immediately **press the button a second time and hold it down** until the status indicators illuminate and the boot sequence begins.
4. Step back and allow the robot a few moments to complete its internal self-test and enter its default standing stance.

---

## 🛑 Powering Off the Go2

‼️ **CAUTION** ‼️

Failing to properly park the robot before shutting down can cause it to drop unexpectedly, leading to mechanical joint strain or structural chassis damage. 

1. **Command the robot to sit:** Use the physical remote controller or the Unitree GO App to command `Laika` into a complete, stable crouched/sitting position.
2. Locate the power button on the side of the chassis.
3. **Press the button once briefly.**
4. **Press and hold the power button down** continuously until the status indicator lights completely turn off.
5. Once the system is entirely powered down and the motors are off, it is safe to remove the battery module from the chassis.

---

## 🔌 Recharging the Battery

* **Location:** The official Unitree Go2 smart lithium battery charger is stored securely inside the **ARCS Lab**.
* **Procedure:** 
1. Remove the smart battery from the underside of the Go2 chassis.
2. Connect the charging cable firmly into the battery's power port.
3. Plug the charger into a standard wall outlet.
* **Status Indicator:** Monitor the integrated LED display on the battery. **Wait until all four indicator dots flash green**, signifying that the pack has reached its maximum charge capacity before disconnecting.

> Note: we have two batteries in the lab, it's usually best practice to have one charging and one in-use so they can be swapped.

---

## Resetting the Firmware

Don't. https://forum.mybotshop.de/t/unitree-go2-factory-reset-error/1075

---