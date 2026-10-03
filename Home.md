# Wheelly

![License: MIT](https://shields.io)

**Current version: 0.12.0**

![Wheelly](Wheelly32-1.jpg)

Wheelly is a wheeled mobile robot.

## Overview

It consists of:
* Chassis with two lateral wheels driven by 2 DC motors and a jockey wheel
* 2 IR speed sensors for wheel odometry
* L298N motor driver board
* 12V rechargeable Li-ion battery pack
* 5V rechargeable Li-ion battery pack
* 3.3V power supply module
* MPU6050 gyroscope module
* SG90 micro servo
* 2 VL53L0X LiDAR sensors
* LCD display
* 6 microswitch contact sensors
* ESP32-CAM module
* ESP32 main controller board

## System Architecture

The ESP32 controller minimises power consumption whilst managing all sensors and actuators to:
* Collect sensor data
* Estimate robot position towards the initial state
* Control LiDAR scanning direction
* Drive motors with feedback from gyroscope and speed sensors
* Communicate via WiFi using [MQTT](https://wikipedia.org) ([Mosquitto broker](https://mosquitto.org))
* Send status updates and receive commands

The ESP32 camera module also connects via WiFi to the MQTT server.

## Related Projects

* **Hardware controller project wiki:** [Wheellino wiki](https://github.com) (The dedicated hardware controller board configuration for Wheelly)
* **Camera proxy code:** [Wheellycam](https://github.com)
* **Wheelly java app:** [Wheellyj](https://github.com)
