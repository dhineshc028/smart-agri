# smart-agri
Smart Submersible Pump Controller

#  Smart IoT-Based Submersible Pump Controller

An ESP32-based smart agricultural pump controller designed to automate irrigation, monitor electrical parameters, detect abnormal motor conditions, and provide remote control through GSM technology.

## Project Overview

Traditional agricultural pump systems often require manual operation and lack real-time monitoring. This project aims to improve irrigation management and pump monitoring using embedded systems and IoT technology.

The system uses an ESP32 microcontroller to collect sensor data, automatically control the water pump based on soil moisture, monitor electrical parameters, and communicate with users through GSM SMS.

## Key Features

- **Automatic Irrigation:** Automatically controls the pump based on soil moisture levels.
- **Voltage Monitoring:** Monitors the pump supply voltage using ZMPT101B.
- **Current Monitoring:** Measures motor current using ACS712.
- **Temperature & Humidity Monitoring:** Uses DHT11.
- **Vibration Detection:** Detects abnormal vibration using SW-420.
- **GSM Communication:** Sends SMS alerts using SIM800L.
- **Remote Motor Control:** Supports SMS commands to control the pump.
- **LCD Monitoring:** Displays real-time sensor readings and motor status.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32-WROOM-32 | Main Microcontroller |
| Soil Moisture Sensor | Soil moisture measurement |
| ZMPT101B | AC Voltage Monitoring |
| ACS712 20A | Current Measurement |
| DHT11 | Temperature and Humidity |
| SW-420 | Vibration Detection |
| SIM800L | GSM Communication |
| 16×2 I2C LCD | Display |
| 5V Relay Module | Pump Control |
| Submersible Pump | Water Pumping |

## Circuit Diagram

![Circuit Diagram](docs/circuit/circuit-diagram.png)

## ESP32 Pin Configuration

| Component | ESP32 GPIO |
|---|---|
| Soil Moisture Sensor | GPIO 34 |
| ZMPT101B | GPIO 35 |
| ACS712 | GPIO 32 |
| DHT11 | GPIO 4 |
| SW-420 | GPIO 26 |
| Relay Module | GPIO 27 |
| SIM800L TXD | GPIO 16 |
| SIM800L RXD | GPIO 17 |
| LCD SDA | GPIO 21 |
| LCD SCL | GPIO 22 |

## Working Principle

1. The soil moisture sensor continuously monitors soil moisture.
2. The ESP32 processes the sensor readings and controls the pump through a relay.
3. The ZMPT101B and ACS712 monitor voltage and current.
4. The DHT11 measures temperature and humidity.
5. The SW-420 detects abnormal vibration.
6. The SIM800L sends SMS notifications and receives remote control commands.
7. The LCD displays sensor readings and pump status.

## GSM SMS Commands

| SMS Command | Function |
|---|---|
| MOTOR ON | Turns ON the pump |
| MOTOR OFF | Turns OFF the pump |
| STATUS | Requests current system status |

## Technologies Used

- Embedded C / Arduino Framework
- ESP32 Microcontroller
- GSM Communication
- UART Communication
- I2C Communication
- Sensor Interfacing
- Relay-Based Motor Control

## Applications

- Agricultural Irrigation Systems
- Smart Farming
- Water Management
- Remote Pump Monitoring
- Automated Irrigation Systems

## Future Improvements

- IoT Cloud Dashboard Integration
- Mobile Application for Remote Monitoring
- Advanced Motor Fault Detection
- Data Logging and Historical Analysis
- Solar-Powered Operation

## Project Status

Hardware prototype development and testing.

---

**Project Domain:** Embedded Systems | IoT | Smart Agriculture

**Controller:** ESP32-WROOM-32
