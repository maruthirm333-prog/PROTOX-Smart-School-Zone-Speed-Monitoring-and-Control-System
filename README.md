# PROTOX-Smart-School-Zone-Speed-Monitoring-and-Control-System
PROTOX
# PROTOX – Smart School Zone Speed Monitoring and Control System 🚗

An ESP32-based IoT mini vehicle project that demonstrates wireless vehicle control, school-zone speed-limit monitoring, overspeed alerts and automatic motor-command limiting.

## 📌 Project Overview

The PROTOX Smart School Zone Speed Monitoring and Control System is designed to demonstrate how embedded systems and IoT technology can support safer vehicle-speed control in school zones.

The vehicle is controlled through a web dashboard using the ESP32's built-in Wi-Fi.

Users can select different programmed speed levels and control the vehicle's movement. When the selected speed level exceeds the predefined school-zone limit, the system activates visual and audio warnings and restricts the motor command to the configured safe level.

An LCD displays the current speed level and system status.

## 🎯 Project Objectives

- Demonstrate wireless vehicle control using ESP32.
- Implement a web-based vehicle control dashboard.
- Demonstrate school-zone speed-limit comparison.
- Provide visual and audible overspeed alerts.
- Demonstrate automatic motor-command limiting.
- Display vehicle information using an LCD.

## ⚙️ Features

- Wireless control through a web dashboard.
- ESP32-based Wi-Fi communication.
- Forward, reverse, left and right movement.
- Multiple selectable speed levels.
- Configurable school-zone speed threshold in the firmware.
- Green LED for safe condition.
- Red LED for overspeed warning.
- Active buzzer for audible alerts.
- 16×2 LCD status display.
- Overspeed event counter.
- Emergency stop control.
- Automatic restriction of motor PWM during overspeed.

## 🧰 Hardware Components

1. ESP32 Development Board
2. L298N Motor Driver Module
3. Two DC Geared Motors
4. Mini Vehicle Chassis and Wheels
5. 16×2 LCD with I2C Module
6. Red LED
7. Green LED
8. Active Buzzer
9. LM2596 Buck Converter
10. Rechargeable Battery / DC Power Supply
11. LED Resistors
12. NPN Transistor and Base Resistor for Buzzer Driver
13. Connecting Wires and Jumper Wires

## 💻 Software and Technologies

- Arduino IDE
- Embedded C++
- HTML
- CSS
- JavaScript
- ESP32 Wi-Fi
- WebServer Library
- LiquidCrystal_I2C Library

## 🔌 Pin Connections

| Component | ESP32 Pin |
|---|---|
| L298N ENA | GPIO 25 |
| L298N IN1 | GPIO 26 |
| L298N IN2 | GPIO 27 |
| L298N IN3 | GPIO 14 |
| L298N IN4 | GPIO 13 |
| L298N ENB | GPIO 33 |
| LCD SDA | GPIO 21 |
| LCD SCL | GPIO 22 |
| Green LED | GPIO 18 |
| Red LED | GPIO 19 |
| Buzzer Driver | GPIO 23 |

## 🚦 Working Principle

1. The ESP32 creates its own Wi-Fi network.
2. A laptop or mobile phone connects to the ESP32 network.
3. The user opens the web dashboard.
4. The user selects a speed level and movement direction.
5. The ESP32 processes the commands and controls the motors through the L298N driver.
6. The system compares the selected speed level with the configured school-zone threshold.
7. When the selected level exceeds the threshold, the red LED and buzzer activate.
8. The motor PWM command is restricted to the configured safe level.
9. The LCD and web dashboard display the current operating condition.

## 📊 Demonstration Speed Levels

The prototype uses a 2:1 demonstration scale.

| Programmed Level | Reference Speed | Condition |
|---|---:|---|
| 40 | 20 km/h | Safe |
| 50 | 25 km/h | Safe |
| 60 | 30 km/h | Safe |
| 70 | 35 km/h | Overspeed |
| 80 | 40 km/h | Overspeed |

**Important:** These values are programmed demonstration levels, not actual measured vehicle speeds. The prototype does not currently use a physical speed sensor. The reference speed is illustrative and not a calibrated measurement.

## 🌐 How to Operate

1. Upload the ESP32 program using Arduino IDE.
2. Power the ESP32 using the regulated power supply.
3. Connect your laptop or mobile phone to the Wi-Fi network:

   - Network: `PROTOX-CAR`
   - Password: `protox123`

4. Open a web browser.
5. Enter:

   `http://192.168.4.1`

6. Use the dashboard to select speed and control vehicle movement.

## 📁 Project Structure

```text
PROTOX-Smart-School-Zone/
│
├── README.md
├── src/
│   └── protox_school_zone.ino
│
├── docs/
│   ├── circuit-diagram.png
│   └── project-details.md
│
├── images/
│   ├── prototype.jpg
│   ├── dashboard.png
│   └── hardware-setup.jpg
│
└── LICENSE
```

## 🔮 Future Improvements

- Integration of a physical wheel-speed sensor.
- Actual vehicle-speed measurement and calibration.
- Improved speed-control accuracy.
- Real-time speed monitoring.
- Data logging and event history.
- Improved dashboard analytics.
- Development of a practical school-zone vehicle safety solution.

## 👨‍💻 Developed By

**PROTOX**

An embedded systems and IoT engineering project.

## 📄 Disclaimer

This project is an educational prototype demonstrating programmed speed-limit monitoring and motor control. It is not a certified road-safety device and must not be used as a real-world vehicle speed enforcement system.
