# Robotics-project

Learning robotics hands-on by building one real project end to end: a small robot car that starts as a phone-controlled car and grows into a self-driving car that can see.

## The plan

The car is built in three stages. Each stage builds on the one before it.

| Stage | Goal | What I'll learn |
|---|---|---|
| **1. Wireless car** | Drive the car from my iPhone over WiFi | ESP32, WiFi, a phone web UI, PWM motor control, battery power |
| **2. Self-driving** | The car avoids obstacles, follows a line and drives straight on its own | Sensors, state machines, PID control, logging data and training a first small model |
| **3. Computer vision** | The car uses a camera to follow objects, read signs and follow lanes | Video streaming, OpenCV, object detection (YOLO / MediaPipe), closing the loop between a laptop and the car |

### How it fits together

- **Brain on the car:** an ESP32 DevKit V1. It replaces the Arduino Nano from my first car because it has built-in WiFi and Bluetooth.
- **Phone control:** the ESP32 hosts a small web page with a joystick, so I open it in Safari on my iPhone. No app is needed.
- **AI (stage 3):** an ESP32-CAM streams video over WiFi to my laptop. The laptop runs the vision models in Python and sends driving commands back to the car. This keeps the cost low compared with putting a Raspberry Pi on the car, which can come later as an upgrade.

## Hardware

### Reused from my first car
- DC motors, wheels and chassis
- Ultrasonic distance sensors (HC-SR04)
- Arduino Nano and expansion board (kept as spares)
- L298N motor driver (kept as a spare)

### Stage 1 (ordered)
- ESP32 DevKit V1, 30-pin, USB-C (×2, one spare)
- 30-pin ESP32 expansion board
- TB6612FNG motor driver (more efficient than the L298N)
- LM2596 buck converter (battery → 5V)
- 2× 18650 Li-ion cells, holder with a switch, and a charger
- Jumper wires and a mini breadboard

### Stage 2
- 5-channel IR line tracking sensor
- MPU6050 (GY-521) gyro and accelerometer
- LM393 speed sensors with encoder disks

### Stage 3
- ESP32-CAM (OV2640) with its MB programmer board
- 2× SG90 servos and a pan-tilt bracket (optional)

**Budget:** about ₪500 for the car parts. Tools such as the soldering kit and multimeter are counted separately.

## Repository layout

This will fill in as the work progresses.

```
firmware/   ESP32 code for the car (Arduino / PlatformIO)
vision/     Python code that runs on the laptop (stage 3)
docs/       Wiring diagrams, notes and photos
```

## Status

- [x] Choose the platform and plan the stages
- [x] Order the stage 1 parts
- [ ] Stage 1: wire the car and drive it from the phone
- [ ] Stage 2: self-driving
- [ ] Stage 3: computer vision
