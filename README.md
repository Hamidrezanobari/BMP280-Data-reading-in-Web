# BMP280-Data-reading-in-Web
ESP32 Firebase Web App to Display Sensor Readings 
# ESP32 DHT11 Firebase Temperature & Humidity Monitoring

## Table of Contents
- [About The Project](#about-the-project)
- [Getting Started](#getting-started)
  - [Hardware Requirements](#hardware-requirements)
  - [Software Requirements](#software-requirements)
  - [Backend Setup](#backend-setup)
- [Understanding the Hardware](#understanding-the-hardware)
  - [The DHT11 Humidity and Temperature Sensor](#the-dht11-humidity-and-temperature-sensor)
  - [The RGB LEDs](#the-rgb-leds)
- [Software Implementation](#software-implementation)
- [Executing the Program](#executing-the-program)
- [Making an Upgrade](#making-an-upgrade)
- [3D Conception](#3d-conception)
- [Conclusion and Perspective](#conclusion-and-perspective)
- [Contact](#contact)
- [Acknowledgements](#acknowledgements)

---

## About The Project
ESP32 is a powerful hardware platform for IoT applications and is widely used for prototyping.  

This project demonstrates the fastest method to connect an ESP32 to Google’s Firebase backend. We will develop a realtime temperature and humidity monitoring solution using:

- **DHT11 sensor** for temperature and humidity measurement.
- **RGB LEDs** for visual feedback.
- **Firebase Realtime Database** for data storage.

We will interface the DHT11 sensor with ESP32 using Arduino IDE and upload sensor data to Firebase.

---

## Getting Started

### Hardware Requirements
- ESP32 development board (ESP32 DevKit v1 recommended)
- DHT11 temperature and humidity sensor/module
- 2x RGB LEDs
- 6x 390Ω resistors
- 1x 10K resistor (if sensor module does not include one)
- Breadboard
- Jumper wires

### Software Requirements
- Arduino IDE ([setup tutorial by Rui Santos](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/))
- DHT11 library: `DHTNEW` for Arduino by RobTillaart ([link](https://github.com/RobTillaart/DHTNEW))
- WiFi library (usually installed by default)
- Firebase ESP library: `Firebase Realtime Database Arduino Library for ESP32` by Mobizt ([link](https://github.com/mobizt/Firebase-ESP32))

### Backend Setup
1. Create a Firebase project using your Google account.
2. Disable **Google Analytics** for simplicity.
3. Configure **Authentication**:
   - Enable **Anonymous Sign In** (and optionally Email/Password for future upgrades)
4. Create a **Realtime Database**:
   - Choose **Test Mode** for initial development
   - Copy the **Database URL** and **API Key** for your ESP32 code

---

## Understanding the Hardware

### The DHT11 Humidity and Temperature Sensor
- Composed of a capacitive humidity sensor and a thermistor
- Digital output signal
- **Technical specs**:
  - Voltage: 3.5–5.5V
  - Operating current: 0.3 mA (measuring), 60 μA (standby)
  - Temp range: 0–50°C, Humidity: 20–90%
  - Accuracy: ±1°C, ±1%
  - Resolution: 16-bit

### The RGB LEDs
- Composed of three internal LEDs: Red, Green, Blue
- Color mixing achieved via PWM control
- Used to indicate temperature and humidity status
- Common Cathode LEDs are used in this project

---

## Software Implementation

### Libraries
```cpp
#include <dhtnew.h>

#if defined(ESP32)
#include <WiFi.h>
#include <FirebaseESP32.h>
#elif defined(ESP8266)
#include <ESP8266WiFi.h>
#include <FirebaseESP8266.h>
#endif

#include "addons/TokenHelper.h"
#include "addons/RTDBHelper.h"
