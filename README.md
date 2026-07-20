# Smart Agriculture Drone Avionics & Payload Controller 🚁🌾

![Embedded Systems](https://img.shields.io/badge/Domain-Embedded%20Systems%20%26%20IoT-blue)
![Platform](https://img.shields.io/badge/Platform-ESP32-green)
![Simulator](https://img.shields.io/badge/Simulator-Wokwi-orange)

## 📌 Project Overview
This project models an embedded avionics and automated payload delivery system for a **Smart Agriculture Drone** using the ESP32 microcontroller. Simulated entirely on **Wokwi**, the system integrates pitch/roll orientation tracking, precision radar altitude monitoring, and microclimate environmental sensing to automate precision pesticide and fertilizer spraying while ensuring flight safety.

---

## 🆔 Internship Details
* **Intern ID:** `[YOUR_INTERN_ID_HERE]`  <!-- Replace this with your actual Intern ID -->
* **Domain:** Embedded Systems / IoT / Smart Agriculture
* **Project Title:** Smart Agriculture Drone Payload & Avionics Controller

---

## 💡 Key Features
* **Automated Payload Delivery:** Uses a servo-driven nozzle mechanism to control pesticide spraying.
* **Ground-Clearance Radar:** Employs ultrasonic distance measurement to maintain spraying between 50 cm and 200 cm above crops.
* **Turbulence & Tilt Safeguard:** Utilizes an MPU6050 6-DOF IMU to halt spraying if drone tilt exceeds safe pitch/roll thresholds (~25°).
* **Microclimate Spray Safety:** Monitors ambient temperature and humidity via a DHT22 sensor to prevent chemical spray evaporation and drift.
* **Real-time Telemetry:** Streams live flight status and sensor readouts to the ESP32 Serial Interface.

---

## 🛠️ Hardware & Pin Configuration (Wokwi)

| Component | ESP32 Pin | Function |
| :--- | :--- | :--- |
| **MPU6050 (IMU)** | GPIO 21 (SDA), GPIO 22 (SCL) | Orientation & Flight Stability Tracking |
| **HC-SR04 Ultrasonic** | GPIO 5 (TRIG), GPIO 18 (ECHO) | Altitude / Ground Clearance Radar |
| **DHT22 Sensor** | GPIO 4 | Crop Microclimate Monitoring |
| **Servo Motor** | GPIO 13 (PWM) | Pesticide Nozzle Control |
| **Spray Active LED** | GPIO 2 | Visual Indicator (Spraying) |
| **Warning/Hold LED** | GPIO 15 | Visual Indicator (Safety Hold) |

---

## 📂 Repository Structure
```text
├── diagram.json      # Wokwi circuit diagram & pin connection schema
├── libraries.txt     # ESP32 library dependencies for Wokwi
├── sketch.ino        # Core ESP32 firmware source code
└── README.md         # Project documentation and Intern information
