# Development of an Object Distance Measurement System Using BLE RSSI on ESP32

## Overview

This project develops an object distance measurement system using Bluetooth Low Energy (BLE) RSSI on ESP32. The system is designed as a prototype for indoor object tracking by estimating the distance between ESP32 devices based on signal strength.

The system can be applied to applications such as finding BLE-tagged objects, monitoring equipment locations, and indoor tracking systems.

---

## Objectives

- Develop a distance measurement system using BLE RSSI on ESP32.
- Study the relationship between RSSI signal strength and distance.
- Transmit and display sensor data through a communication system.
- Analyze the accuracy of distance estimation.

---

## System Architecture

The system consists of:

- ESP32 transmitter for BLE signal transmission.
- ESP32 receiver for RSSI data collection.
- MQTT server for data communication.
- Node-RED for real-time data visualization.

---

## Methodology

The project workflow consists of:

1. Developed BLE communication between ESP32 devices.
2. Collected RSSI values from received BLE signals.
3. Estimated distance from RSSI signal strength.
4. Sent measurement data through an MQTT server.
5. Displayed real-time data using Node-RED.
6. Compared estimated distance with actual distance.
7. Analyzed measurement error to evaluate system performance.

---

## Technologies

- ESP32
- Bluetooth Low Energy (BLE)
- MQTT
- Node-RED
- Embedded C++ / Arduino Framework

---

## Results

The system was able to estimate object distance using BLE RSSI values.

The performance was evaluated by comparing:

- Estimated distance from RSSI
- Actual measured distance

The measurement error was analyzed to evaluate the accuracy of the system.

---

## Applications

Possible applications include:

- Indoor object tracking
- Equipment location monitoring
- BLE-tagged object searching
- Indoor positioning prototypes

---

## Author

Nanfa Wongkad

Phuwit Jaiyuen

Bachelor of Engineering in Computer Engineering  
Rajamangala University of Technology Lanna, Chiang Rai
