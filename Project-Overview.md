## **Overview**

This project implements a **modular 4WD smart robotic rover** built on a **Raspberry Pi 4 Model B running a custom Yocto Project image, combined with a real-time control node based on an ESP32**.

The system follows a **distributed embedded architecture**:

* **High-level node (Raspberry Pi)**
  Handles user interaction, web interface, camera processing, and autonomous decision-making.

* **Low-level node (ESP32)**
  Handles real-time motor control, ultrasonic sensing, and safety-critical operations.

The nodes communicate over a **SocketCAN-based CAN bus**, enabling modular, scalable, and fault-tolerant system design.

> The ESP32 controller ensures deterministic real-time behavior independent of Linux scheduling, while the Raspberry Pi performs high-level decision-making.

---

## 🔧 **System Design Objectives**

The system is designed with the following engineering goals:

* Modular hardware design using a **custom controller HAT**
* Reliable inter-node communication using **CAN bus**
* Separation of **real-time and non-real-time responsibilities**
* Robust operation with **fault handling and safety mechanisms**
* Scalable architecture supporting future sensor and actuator expansion

---

### **Architecture Description**

* Raspberry Pi acts as the **application processor**
* ESP32 acts as the **real-time controller**
* CAN bus connects both nodes
* Motors and sensors are controlled by the ESP32
* The system enforces **clear separation between Linux-based processing and real-time control execution**

---

### **Bloclk Diagram**
![Smart Rover Block Diagram](https://github.com/cu-ecen-aeld/final-project-its-me-piyush/blob/main/diagrams/smart%20rover%20block%20diagram.png)

## **Target Build System**

**Yocto Project**

---

## **Hardware Platform**

### **High-Level Node**

* Raspberry Pi 4 Model B
* Raspberry Pi Camera Module v3

---

### **Low-Level Node**

* ESP32

  * Hardware PWM for motor control
  * Interrupt-based sensor handling
  * CAN communication via external controller

---

### **CAN Interface**

* MCP2515 CAN Module (Pi + ESP32)
* SN65HVD230 CAN Transceiver

---

### **Actuation**

* TB6612FNG Motor Driver × 2
* 4WD robot chassis (4 DC motors)

---

### **Sensors**

* HC-SR04 Ultrasonic Sensor

Optional future expansion:

* Wheel encoders
* IMU

---

### **Custom Controller HAT**

Designed in this project to:

* Interface Raspberry Pi with CAN bus
* Integrate ESP32 control node
* Provide structured motor and sensor connections
* Include level shifting and protection circuitry
* Support **PCB-based implementation for reliable hardware integration**

---

## **Open Source Projects Used**

* libcamera
* Flask
* SocketCAN
* Google Gemini

---

## **Previously Discussed Content**

The project builds on:

* Embedded Linux system development using Yocto
* GPIO and hardware interfacing
* Linux services and process management
* Networking and socket communication
* Event-driven system design

Additionally:

* Socket-based communication (Assignment 5)
* System integration (Assignment 6)
* Communication/state machines (Assignments 7/8)

---

## **New Content**

### **Covered in class but not implemented previously**

* Full system integration across hardware and software
* Multi-process embedded application design

### **Not covered in class**

* CAN-based distributed embedded architecture
* Real-time control using microcontroller (ESP32)
* Custom controller HAT design and PCB implementation
* Autonomous robotic navigation
* Vision-based interaction using LLM
* Fault-tolerant system design (watchdog, safe states, communication validation)

---

## **Shared Material**

The project reuses:

* Embedded Linux concepts from assignments
* Hardware interaction techniques

All reused content is extended into a larger integrated system.

---

## **Source Code Organization**

### **Main Repository**

* Yocto build system
* Custom layer: `meta-smartrover`
* Image recipes

---

### **Application Modules**

* **rover-control**
  Manual and autonomous control logic

* **rover-can**
  CAN communication layer

* **rover-sensors**
  Ultrasonic sensor processing

* **rover-webapp**
  Flask-based control interface

* **rover-vision**
  Camera + LLM integration

* **esp32-firmware**
  Motor control, CAN handling, safety logic, and watchdog implementation

---

## **Group Overview**

### **Team Members**

**Omkar Sangrulkar**

* Yocto image setup
* Camera integration
* LLM (Gemini) integration
* High-level perception

**Piyush Nagpal**

* Custom controller HAT design
* ESP32 firmware (motor + sensor control)
* CAN architecture implementation
* Hardware integration
* Safety and robustness mechanisms

---

## **Schedule Page**

Link: [SmartRover Distributed Control System](https://github.com/users/its-me-piyush/projects/4)

