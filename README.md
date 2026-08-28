> Teammate
> -MUHAMMAD ZUL IMRAN BIN MAZLAN (18DIT24F1099)
> -MUHAMMAD FATHI BIN SAHARUDIN (18DIT24F1039)

# 🔐 Fingerprint Authentication & Database Logging System

A smart biometric access control system that reads user fingerprints via an **Adafruit Fingerprint Sensor**, processes the data using an **Arduino/Microcontroller**, and logs real-time attendance/access records to a centralized database.

---

## 📌 Project Overview
* **Purpose:** Automate identity verification and maintain secure digital logs using biometric scanning.
* **Core Operation:** Captures fingerprint scans, matches them against registered slot IDs, and transmits verification logs to a backend database.
* **Target Application:** Attendance tracking, smart door locks, and secure access systems.

---

## 🛠️ Hardware & Software Specs

### Hardware Components
* **Microcontroller:** Arduino / ESP32
* **Biometric Sensor:** Adafruit Optical Fingerprint Sensor (R307 / FPM10A / AS608)
* **Status Indicators:** LEDs / Buzzer (Optional)
* **Wiring Setup:** UART Serial Communication (TX/RX)

### Software & Libraries
* **Development Environment:** Arduino IDE
* **Sensor Library:** `Adafruit_Fingerprint.h`
* **Serial Communication:** `SoftwareSerial.h`
* **Backend Stack:** Node.js / Python (Serial-to-Database Gateway)
* **Database:** MySQL / PostgreSQL

---

## ⚙️ System Architecture

┌─────────────────────────┐
│  Fingerprint Sensor     │
└───────────┬─────────────┘
│ UART Serial (TX/RX)
▼
┌─────────────────────────┐
│ Arduino / Microcontroller│  (Executes C++ Sketch)
└───────────┬─────────────┘
│ Serial / HTTP POST
▼
┌─────────────────────────┐
│  Backend API / Gateway  │  (Node.js / Python Script)
└───────────┬─────────────┘
│ SQL Queries
▼
┌─────────────────────────┐
│      Database           │  (MySQL / PostgreSQL)
└─────────────────────────┘

# Adafruit-Fingerprint-Sensor-Library [![Build Status](https://github.com/adafruit/Adafruit-Fingerprint-Sensor-Library/workflows/Arduino%20Library%20CI/badge.svg)](https://github.com/adafruit/Adafruit-Fingerprint-Sensor-Library/actions)[![Documentation](https://github.com/adafruit/ci-arduino/blob/master/assets/doxygen_badge.svg)](http://adafruit.github.io/Adafruit-Fingerprint-Sensor-Library/html/index.html)

<img src="https://cdn-shop.adafruit.com/970x728/751-03.jpg" height="300"/>
<img src="https://cdn-shop.adafruit.com/1200x900/4651-00.jpg" height="300"/>

Secure your project with biometrics - this all-in-one optical fingerprint sensor will make adding fingerprint detection and verification super simple. These modules are typically used in safes - there's a high powered DSP chip that does the image rendering, calculation, feature-finding and searching. Connect to any microcontroller or system with TTL serial, and send packets of data to take photos, detect prints, hash and search. You can also enroll new fingers directly - up to 162 finger prints can be stored in the onboard FLASH memory. There's a red LED in the lens that lights up during a photo so you know its working.

The Rugged Panel Mount Fingerprint Sensor with Bi-Color LED Ring even has an LED ring built around the detection pad, which can be set to red, blue or purple (as well as some fading/blinking effects) for a great user experience.


Designed specifically to work with the Adafruit Fingerprint sensors
  * http://www.adafruit.com/products/751
  * https://www.adafruit.com/product/4651

Pick one up today in the adafruit shop!

These sensors use TTL Serial to communicate, 2 pins are required to interface

Adafruit invests time and resources providing this open source code, please support Adafruit and open-source hardware by purchasing products from Adafruit!

Written by Limor Fried/Ladyada  for Adafruit Industries.  
BSD license, check license.txt for more information
All text above must be included in any redistribution
