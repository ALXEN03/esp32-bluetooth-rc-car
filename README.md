# ESP32 Based Bluetooth Remote Controlled Car

A three-wheel differential-drive robotic car built with an **ESP32** microcontroller, an **L298 motor driver**, two **5V DC motors**, a **360° castor wheel**, and a **step-down buck converter** for regulated power, controlled wirelessly over **Bluetooth Serial** from an Android smartphone.

Developed as a mini project for **8CSAI3112: Internet of Things and Lab** at **CMR University** (School of Science and Computer Studies) by **Nikhil R** (`24DBCAC047`), guided by **Dr. Sheela V**.

## Hardware Components
- **ESP32 Microcontroller** (1) — Processes Bluetooth Serial commands and drives GPIO control signals
- **5V DC Motors** (2) — Drive the two rear/main traction wheels
- **Wheels** (2) — Mounted on the 5V DC motor shafts for propulsion
- **Castor Wheel** (1) — Free-spinning 360° support wheel for balance and zero-radius pivots
- **L298 Motor Driver** (1) — H-bridge module controlling motor direction and drive current
- **Buck Converter** (1) — Steps down supply voltage to a regulated 5V rail
- **Jumper Wires** (1 set) — Circuit interconnects across microcontroller, driver, buck converter, and motors

## Circuit Connections

| Connection | Connected To | Function / Signal Type |
| :--- | :--- | :--- |
| `ESP32 GPIO 26` | `L298 IN1` | Left Motor Forward Control |
| `ESP32 GPIO 27` | `L298 IN2` | Left Motor Reverse Control |
| `ESP32 GPIO 14` | `L298 IN3` | Right Motor Forward Control |
| `ESP32 GPIO 12` | `L298 IN4` | Right Motor Reverse Control |
| `Buck Converter Out (+)` | `ESP32 5V / VIN & L298 5V` | Regulated 5V Power (verify board power limits) |
| `Buck Converter Out (-)` | `ESP32 GND & L298 GND` | Common Ground |
| `L298 OUT1 & OUT2` | Left 5V DC Motor | Left Motor Drive Lines |
| `L298 OUT3 & OUT4` | Right 5V DC Motor | Right Motor Drive Lines |

## Bluetooth Serial Commands
Connect to **`ESP32_CAR_RAMCHARAN`** via a Bluetooth Serial controller app and send single-character commands:

| Command | Action |
| :---: | :--- |
| `F` | Move Forward |
| `B` | Move Backward |
| `L` | Turn Left |
| `R` | Turn Right |
| `S` (or default) | Stop Car |

## Test Observations (From Report)
- **Control Range:** ~10–15 meters in open indoor space
- **Response Time:** < 50 ms on directional commands
- **Steering:** Zero-radius pivot via differential wheel drive and 360° castor wheel
- **Power:** Regulated 5.0V output through the buck converter with common ground

## Setup & Upload
1. Open the Arduino IDE and install the **ESP32** board support package.
2. Open `src/esp32_bluetooth_rc_car.ino`.
3. Select your **ESP32** board and **COM port**, then click **Upload**.
