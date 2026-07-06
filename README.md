# EV ADAS Dashboard using STM32 and Python

## Overview

This project is an Automotive Embedded Systems application that simulates an Electric Vehicle (EV) Dashboard with Advanced Driver Assistance System (ADAS) features. The system is developed using the STM32F103C8T6 microcontroller, STM32 HAL libraries, and a Python-based dashboard for real-time vehicle monitoring.

The project integrates EV control algorithms, sensor interfacing, UART communication, fault detection, and ADAS safety features. Vehicle parameters are transmitted from the STM32 to a Python GUI through UART, enabling real-time visualization of speed, battery status, power consumption, regenerative braking, motor temperature, and collision warnings.

---

## Features

* Real-time EV Dashboard Monitoring
* UART Communication between STM32 and Python
* Vehicle Speed Simulation
* Battery State of Charge (SOC) Monitoring
* Motor Temperature Monitoring
* Power Consumption Calculation
* Estimated Driving Range Calculation
* Drive Mode Selection (Eco / Normal / Sport)
* Regenerative Braking Simulation
* ADAS Collision Warning System
* Ultrasonic Distance Measurement
* Fault Detection and Warning Indication
* Live Dashboard Visualization
* Real-time Serial Data Monitoring

---

## Hardware Used

* STM32F103C8T6 (Blue Pill)
* Ultrasonic Sensor (HC-SR04)
* Potentiometers (Throttle, Brake, Motor Temperature)
* LEDs (Fault Indication)
* USB to UART Interface

---

## Software / Technologies Used

* STM32CubeIDE
* STM32 HAL Library
* Embedded C
* Python
* Tkinter
* PySerial
* PICSimLab
* VSPE (Virtual Serial Port Emulator)
* Tera Term
* Git
* GitHub

---

## Development Tools

| Tool | Purpose |
|------|---------|
| STM32CubeIDE | Firmware development and debugging |
| STM32 HAL | Peripheral driver library |
| Python | Dashboard development |
| Tkinter | Graphical User Interface |
| PySerial | UART communication |
| PICSimLab | Hardware simulation |
| VSPE | Virtual COM Port creation |
| Tera Term | UART debugging and monitoring |
| Git | Version control |
| GitHub | Source code hosting |

---

## How to Compile and Run

### STM32 Firmware

1. Open the project in STM32CubeIDE.
2. Build the firmware.
3. Flash the firmware to STM32F103C8T6 or run it in PICSimLab.
4. Connect UART to the host PC.

### Python Dashboard

```bash
python ev_dash.py --port COMx
```

Replace **COMx** with the appropriate COM port.

---

## Working Principle

1. Read throttle, brake, SOC, and motor temperature values using ADC.
2. Measure obstacle distance using the ultrasonic sensor.
3. Calculate vehicle speed, torque, power consumption, battery SOC, and driving range.
4. Detect nearby obstacles and generate collision warnings.
5. Monitor battery level and motor temperature for fault conditions.
6. Send vehicle parameters to the host PC through UART.
7. Create virtual COM ports using VSPE.
8. Monitor UART communication using Tera Term.
9. Receive serial data using PySerial.
10. Display live vehicle information on the Python dashboard.

---

## Communication Flow

```
          PICSimLab
              │
              ▼
     STM32F103C8T6 Firmware
              │
        UART Communication
              │
              ▼
      VSPE Virtual COM Ports
       COM2 ◄────────► COM3
              │
     ┌────────┴────────┐
     ▼                 ▼
 Tera Term      Python Dashboard
(Debugging)     (Real-Time Display)
```

---

## Project Workflow

```
Sensor Inputs
(ADC + Ultrasonic)
        │
        ▼
STM32F103C8T6
        │
        ▼
EV Control Module
        │
        ▼
ADAS Module
        │
        ▼
Fault Detection
        │
        ▼
UART Communication
        │
        ▼
VSPE Virtual COM Ports
        │
        ▼
PySerial
        │
        ▼
Python Dashboard
        │
        ▼
Real-Time Vehicle Monitoring
```

---

## Project Modules

### EV Control Module

* Vehicle Speed Calculation
* Torque Calculation
* Battery SOC Estimation
* Power Consumption Calculation
* Driving Range Estimation
* Drive Mode Handling
* Regenerative Braking

### ADAS Module

* Collision Detection
* Obstacle Distance Monitoring
* Warning Generation

### Fault Module

* Low Battery Detection
* Motor Over Temperature Detection
* Collision Fault Detection
* Fault Recovery

### Python Dashboard

* Live Vehicle Dashboard
* UART Data Parsing
* Real-Time Parameter Visualization
* Vehicle Status Monitoring

---

## Key Concepts Used

* Embedded C Programming
* STM32 HAL Drivers
* ADC Interfacing
* UART Communication
* GPIO Programming
* Timer Configuration
* Ultrasonic Sensor Interfacing
* Embedded State Machine
* EV Control Algorithm
* ADAS Fundamentals
* Fault Detection and Recovery
* Python GUI Development
* Serial Communication using PySerial
* Virtual COM Port Configuration (VSPE)
* UART Debugging using Tera Term
* Embedded System Simulation using PICSimLab
* Git Version Control

---

## Limitations

* Simulation-based implementation
* Single ultrasonic sensor support
* UART communication only
* Basic ADAS functionality
* No CAN Bus communication
* No Battery Management System (BMS)

---

## Future Improvements

* CAN Bus Communication
* OTA Firmware Updates
* GPS Integration
* TFT LCD Dashboard
* Battery Management System
* Lane Departure Warning
* Blind Spot Detection
* Adaptive Cruise Control
* Bluetooth/Wi-Fi Connectivity
* SD Card Data Logging
* Cloud-Based Vehicle Monitoring

---

## Applications

* Electric Vehicle Dashboard
* Automotive Embedded Systems
* ADAS Research
* Embedded Systems Learning
* Vehicle Monitoring Systems
* Automotive ECU Development
* Academic Projects

---

## Repository Structure

```
EV_ADAS_Dashboard
│
├── ev_dash/
│   ├── Core/
│   ├── Drivers/
│   ├── Startup/
│   ├── .ioc
│   └── STM32CubeIDE Project Files
│
├── ev_dash.py
├── README.md
└── .gitignore
```
