# autonomous-robotics-system
# Autonomous Obstacle-Avoidance Robotic Vehicle

An embedded mobile robotic system engineered with ultrasonic sensor arrays and real-time path-correction logic to dynamically detect, calculate, and evade physical barriers.

## 🚀 Project Overview
This project focuses on hardware-software integration for autonomous navigation. By coupling microcontrollers with ultrasonic sensors, the robot continuously scans its environment, processes distance data in real-time, and governs motor response loops to avoid obstacles autonomously.

## 🛠️ Tech Stack & Hardware
* **Programming Language:** Embedded C / C++
* **Microcontrollers:** Arduino / AVR Architecture
* **Sensors & Actuators:** Ultrasonic Sensor Arrays (HC-SR04), DC Motors, Motor Drivers (L298N)
* **Wireless Protocols:** Bluetooth Module (HC-05) for manual override / multi-directional control

## 📂 Architecture & Firmware Structure
```text
├── firmware/
│   ├── sensors.cpp     # Ultrasonic distance calculation and filtering
│   ├── motor_control.cpp # PWM motor speed and directional logic
│   └── navigation.cpp  # Real-time obstacle avoidance decision loops
├── schematics/         # Circuit diagrams and pinout configurations
├── requirements.txt    # Library dependencies (if using PlatformIO/Arduino IDE)
├── main.ino            # Main firmware execution loop
└── README.md
