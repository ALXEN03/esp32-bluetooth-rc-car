# ESP32 Bluetooth RC Car (Dabble App)

A 2WD Bluetooth-controlled robot car built with an **ESP32** and an **L298N dual H-bridge motor driver**, controlled wirelessly via the **Dabble** smartphone app.

## Hardware Components
- **Microcontroller:** ESP32 DevKit V1
- **Motor Driver:** L298N Dual H-Bridge
- **Chassis & Motors:** 2WD Robot Car Chassis with 2x TT Gear Motors
- **Power Supply:** Battery pack / powerbank (with common ground between ESP32 and L298N)

## Wiring / Pinout

| L298N Pin | ESP32 GPIO | Function |
| :--- | :--- | :--- |
| `IN1` | GPIO 26 | Left Motor Forward |
| `IN2` | GPIO 25 | Left Motor Backward |
| `IN3` | GPIO 32 | Right Motor Forward |
| `IN4` | GPIO 33 | Right Motor Backward |
| `GND` | `GND` | Common Ground |

> **Note:** Keep the `ENA` and `ENB` jumpers on the L298N for full-speed operation, or remove them and connect to PWM-capable GPIOs if adding variable speed control later.

## Mobile App Control (Dabble)
1. Download the **Dabble - Bluetooth Controller** app (Android / iOS).
2. Power on the ESP32 and open the **Gamepad** (or **Terminal**) module in Dabble.
3. Tap the **Connect** icon in the top-right corner and select **`ESP32_Robot`**.
4. Use the D-Pad / controls to drive the car:

| Dabble Gamepad Input | Action |
| :---: | :--- |
| **Up** | Move Forward |
| **Down** | Move Backward |
| **Left** | Turn Left |
| **Right** | Turn Right |
| **Released / Idle** | Stop Motors |

## Setup & Upload
1. Install the **ESP32 Board Package** in the Arduino IDE (`Tools > Board > Boards Manager`).
2. Install the **DabbleESP32** library via `Sketch > Include Library > Manage Libraries...`.
3. Open `src/esp32_bluetooth_rc_car.ino`.
4. Select **DOIT ESP32 DEVKIT V1** and your COM port, then click **Upload**.

## Future Improvements
- [ ] Add PWM speed control via `ledcAttach`
- [ ] Integrate HC-SR04 ultrasonic sensor + SG90 servo for autonomous obstacle avoidance
