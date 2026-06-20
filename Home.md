Wheelly is a wheeled mobile robot.

## Overview

It consists of

- Chassis with two lateral wheels driven by 2 DC motors and a free wheel
- 2 IR speed sensors for wheel odometry
- L298N motor driver board
- 12V rechargeable Li-ion battery
- 5V rechargeable Li-ion battery
- 3.3V power supply module
- MPU6050 gyroscope module
- SG90 micro servo
- 2 VL53L0X LiDAR sensors
- LCD display
- 6 microswitch contact sensors
- ESP32-CAM module
- ESP32 main controller board

## System Architecture

The ESP32 controller manages all sensors and actuators to:

- Collect sensor data
- Estimate robot position relative to the initial state
- Control LiDAR scanning direction
- Drive motors with feedback from gyroscope and speed sensors
- Communicate via WiFi using [MQTT](https://it.wikipedia.org/wiki/MQTT) ([Mosquitto broker](https://mosquitto.org/))
- Send status updates and receive commands

The ESP32 camera module also connects via WiFi to the MQTT server.

## Related Projects

- ESP32 controller wiki: [Wheellino wiki](https://github.com/m-marini/wheellino/wiki)
- Camera proxy code: [Wheellycam](https://github.com/m-marini/wheellycam)
- Wheelly java app: [Wheellyj](https://github.com/m-marini/wheellyj)

## Release

Current version: 0.10.0

![Wheelly](Wheelly32-1.jpg)

---
_Release 0.6.0_