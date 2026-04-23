### *Piyush Nagpal – Contribution Overview*

---

## Overview

This project implements a **modular autonomous rover system** using a distributed architecture:

* **Raspberry Pi 5** running Linux (Yocto-based system)
* **ESP32** for real-time motor and sensor control
* Communication over **CAN bus (MCP2515 + TJA1050)**

The system supports:

* Manual control via CAN commands
* Autonomous driving using camera + AI
* Real-time web interface for monitoring and control
* Sensor integration (ultrasonic obstacle detection)

---

## Video Outline

[**Video Link**](https://drive.google.com/file/d/1tp76XZ6F0ZNl7MmNR5cjqCO6rP6Er2T1/view?usp=sharing)

The video demonstrates:

1. **System Setup**

   * Powering the rover (battery + buck converter)
   * CAN bus wiring and initialization
   * Booting Raspberry Pi with services

2. **Manual Mode**

   * Sending CAN commands from Pi (`cansend`)
   * ESP32 controlling motors via L298N
   * WASD-style movement validation

3. **Autonomous Mode**

   * Camera feed streaming to web UI
   * AI-based decision making (Gemini integration)
   * Rover movement based on perception

4. **Web Interface**

   * Live camera feed
   * Mode switching (Manual ↔ Auto)
   * Manual trigger controls

5. **Sensor Integration**

   * Ultrasonic obstacle detection
   * CAN-based telemetry from ESP32 → Pi

---

## My Contributions

### Embedded Systems & Firmware (ESP32)

* Designed and implemented:

  * CAN communication using MCP2515
  * Motor control using dual L298N drivers (4WD)
  * PWM-based speed control
* Developed:

  * Manual control interface (WASD commands)
  * Heartbeat + fail-safe handling
  * Ultrasonic sensor integration for obstacle detection
* Built:

  * Self-test mode for debugging hardware independently

---

### Linux & System Integration (Raspberry Pi)

* Configured:

  * SocketCAN interface (`can0`) at 500 kbps
  * MCP2515 driver and SPI interface
* Developed:

  * CAN transmit/receive pipeline
  * Rover control application
* Debugged:

  * CAN bus issues (ERROR-PASSIVE, bus-off, tx failures)
  * Power + termination issues (critical fix: MCP2515 at 5V)

---

### System Architecture & Design

* Designed full system architecture:

  * Pi = high-level intelligence
  * ESP32 = real-time control node
* Defined:

  * CAN communication schema (drive, heartbeat, telemetry)
* Created:

  * Block diagrams and schematic-level documentation
  * Clean separation between control layers

---

### Hardware Integration

* Integrated:

  * 4WD rover chassis with dual motor drivers
  * Ultrasonic sensor (HC-SR04)
  * CAN modules (MCP2515 + transceiver)
* Designed power system:

  * Battery → L298N (motors)
  * Buck converter → ESP32 + logic
  * Common grounding across all components

---

## Challenges

### 1. CAN Communication Failures

* Issues:

  * ESP32 TX failures (`rc=6`, `rc=7`)
  * Pi in `ERROR-PASSIVE` / `bus-off`
* Root cause:

  * MCP2515 powered at 3.3V instead of 5V
* Fix:

  * Corrected power + ensured proper termination (120Ω)

---

### 2. Real-Time Coordination Between Nodes

* Challenge:

  * Synchronizing Pi (Linux) with ESP32 (real-time)
* Solution:

  * Introduced:

    * Heartbeat messages
    * Simple CAN schema
    * Fail-safe stop behavior

---

### 3. Latency in Camera + AI Pipeline

* Problem:

  * High delay in autonomous mode
* Fix:

  * Reduced camera interval
  * Tuned AI request frequency
  * Optimized Flask streaming

---

### 4. Hardware Debugging Complexity

* Issues:

  * Burned ESP32 during testing
  * Ultrasonic sensor returning invalid data
* Fix:

  * Correct voltage levels (3.3V vs 5V)
  * Step-by-step isolated testing

---

## Lessons Learned

### 1. Power Design is Critical

Small mistakes (like 3.3V vs 5V) can completely break communication systems.

---

### 2. CAN is Powerful but Sensitive

* Requires:

  * Proper termination
  * Correct voltage levels
  * Stable clock configuration
* Once working → extremely reliable

---

### 3. Modular Architecture

Splitting system into:

* High-level (Pi)
* Real-time (ESP32)

→ Made debugging and scaling significantly easier.

---

### 4. Debugging Strategy Matters

Best approach:

* Test each component independently
* Then integrate step-by-step

---

### 5. Real-Time vs Linux Trade-offs

* Linux → flexibility, UI, AI
* Microcontroller → deterministic control

Combining both gives the best system design.

---

## Final Outcome

* Fully working rover system with:

  * Manual + autonomous modes
  * Real-time web interface
  * CAN-based distributed control
  * Sensor integration

This project demonstrates a **complete embedded Linux + firmware + hardware system**.

---

[**GitHub Repo**](https://github.com/cu-ecen-aeld/final-project-its-me-piyush) [**Video Demo:**](https://drive.google.com/file/d/1tp76XZ6F0ZNl7MmNR5cjqCO6rP6Er2T1/view?usp=sharing)
