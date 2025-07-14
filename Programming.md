## ESP32 Programming

Install Arduino IDE 2.3.6

Install Drivers from [Expressif](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/establish-serial-connection.html)

Download `esp32` Boards by Expressif System

Select the `ESP32 Dev Module` board.

Select the sketch `WheellyESP32/WheellyESP32.ino`

### Dependencies

Install the following libraries

- `ESP32Servo by Kevin Harrington`

## Web cam programming

Wire the UART Adapter to the WESP32 Web Cam

Select the `AI Thinker ESP32 CAM` board.

Select the sketch `CameraWebServer/CameraWebServer.ino`


## ESP32 Web Cam

| PIN |  Color | Description |
|----:|--------|-------------|
|   1 |        | NA          |
|   2 |        | NA          |
|   3 | Brown  | 5V          |
|   4 | Green  | GND         |
|   5 | Yellow | UOT         |
|   6 | Orange | UOR         |
|   7 | Jumper | GND         |
|   8 | Jumper | IO00        |

## UART Adapter

| PIN |  Color | Description |
|----:|--------|-------------|
|   1 | Brown  | 5V          |
|   2 |        | 3V3         |
|   3 | Orange | TXD         |
|   4 | Yellow | RXD         |
|   5 | Green  | GND         |

---
_Release 0.8.0_
