<div align="center">

# 🐕 DOGBOT

### Next Generation Quadruped Walking Robot Platform

<p align="center">
<img src="https://readme-typing-svg.herokuapp.com/?font=Orbitron&size=24&duration=2500&color=00FFFF&center=true&vCenter=true&width=1000&lines=Quadruped+Walking+Robot;Servo-Based+Locomotion+System;Arduino+Powered+Robot+Dog;Wireless+Bluetooth+Control;Robotics+%7C+Embedded+Systems+%7C+Automation">
</p>

<img src="https://img.shields.io/badge/Arduino-Automation-blue?style=for-the-badge&logo=arduino">
<img src="https://img.shields.io/badge/Robotics-Quadruped-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/Bluetooth-Wireless-success?style=for-the-badge">
<img src="https://img.shields.io/badge/3DPrinted-Chassis-red?style=for-the-badge">
<img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge">

</div>

---

# 🚀 PROJECT OVERVIEW

DOGBOT is a quadruped robotic platform designed to replicate four-legged locomotion using coordinated servo motion and embedded control algorithms.

The project combines mechanical engineering, electronics, robotics, wireless communication, and software development to create a fully functional walking robot capable of responding to external Bluetooth commands in real time.

Inspired by modern robotic dog platforms such as Boston Dynamics Spot, this project serves as an educational and experimental platform for robotic locomotion research.

---

# 🌟 KEY FEATURES

✅ Quadruped Walking System

✅ 8 Servo Leg Mechanism

✅ Bluetooth Remote Control

✅ Head Movement Control

✅ Real-Time Motion Coordination

✅ Mobile App Integration

✅ 3D Printed Structure

✅ Embedded Motion Control Algorithms

✅ Expandable Robotics Platform

---

# 🏗 SYSTEM ARCHITECTURE

```mermaid
flowchart TD

A[Mobile Application]

A --> B[Bluetooth Module]

B --> C[Arduino Controller]

C --> D[Front Left Leg]
C --> E[Front Right Leg]
C --> F[Rear Left Leg]
C --> G[Rear Right Leg]

C --> H[Head Servo]

D --> I[Locomotion]

E --> I

F --> I

G --> I
```

---

# 🧠 ENGINEERING CONCEPT

The robot uses eight servo motors to generate stable walking patterns.

Each leg consists of:

- Upper Joint Servo
- Lower Joint Servo

The coordinated motion of these joints creates:

- Forward Walking
- Backward Walking
- Turning
- Standing Position
- Dynamic Balancing

---

# ⚙️ HARDWARE SPECIFICATIONS

| Component | Description |
|------------|------------|
| Controller | Arduino Nano |
| Locomotion | 8 Servo Motors |
| Head Movement | Servo Controlled |
| Communication | Bluetooth |
| Mobile Interface | MIT App Inventor |
| Structure | 3D Printed Body |
| Power Supply | External Battery |

---

# 🤖 LEG CONFIGURATION

```text
Front Left Leg
 ├─ Servo 1
 └─ Servo 2

Front Right Leg
 ├─ Servo 3
 └─ Servo 4

Rear Left Leg
 ├─ Servo 5
 └─ Servo 6

Rear Right Leg
 ├─ Servo 7
 └─ Servo 8

Head
 └─ Servo 9
```

---

# 📱 WIRELESS CONTROL SYSTEM

Commands are transmitted from a custom-developed Bluetooth mobile application.

Available Controls:

🟢 Walk Forward

🟢 Walk Backward

🟢 Turn Left

🟢 Turn Right

🟢 Stop

🟢 Head Rotation

🟢 Motion Calibration

---

# 📂 PROJECT STRUCTURE

```text
Quadraped_Walking_Dog

├── 3D Files
│   ├── Body Models
│   ├── Leg Models
│   └── Mechanical Parts
│
├── assets
│   ├── Project Images
│   └── Documentation
│
├── DogBot App.aia
│
├── multipleServoBLE.ino
│
├── DogBot-Nano-BLE-Servo-Check.ino
│
├── DogBot-Servo-Positions.ino
│
└── servoControlBLE.aia
```

---

# 📊 CONTROL FLOW

```text
User Command
      ↓

Mobile Application
      ↓

Bluetooth Module
      ↓

Arduino Controller
      ↓

Motion Algorithm
      ↓

Servo Synchronization
      ↓

Quadruped Movement
```

---

# 📈 ROBOT CAPABILITIES

```text
Walking Control        ████████████████████ 100%

Bluetooth Control      ████████████████████ 100%

Servo Synchronization  ████████████████████ 100%

Head Movement          ████████████████████ 100%

Mobile Integration     ████████████████████ 100%
```

---

# 🔬 APPLICATIONS

- Educational Robotics
- Embedded Systems Research
- Robotic Locomotion Studies
- Automation Prototyping
- STEM Learning
- AI Robotics Development
- Smart Mobility Platforms

---

# 🔮 FUTURE ROADMAP

### Version 2.0

- ESP32 Controller
- WiFi Connectivity
- Camera Module
- AI Vision
- Object Tracking
- Obstacle Avoidance
- Voice Commands
- Autonomous Navigation
- Machine Learning Gait Optimization

---

# 📸 PROJECT SHOWCASE

## Mechanical Model

Insert Robot Image Here

---

## Electronics System

Insert Circuit Diagram Here

---

## Bluetooth Application

Insert Mobile App Screenshot Here

---

## Walking Demonstration

Insert GIF Here

---

# 👨‍💻 DEVELOPER

## Nilani Sivachandran

Electronics & Communication Engineering

Robotics • Embedded Systems • IoT • Space Technology • Automation

---

<div align="center">

# 🐾 DOGBOT

### Engineered For Intelligent Motion

⭐ Star The Repository If You Like The Project ⭐

</div>
