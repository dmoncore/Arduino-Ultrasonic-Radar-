# Arduino Ultrasonic Radar System

An Arduino-based Ultrasonic Radar System that detects objects within a 40cm range and visualizes their distance and angle in real-time using Processing IDE.

## Project Demo
![Radar Setup](demo.jpg)

## Components Used
* Arduino Uno
* Ultrasonic Sensor (HC-SR04)
* Micro Servo Motor (SG90)
* Breadboard & Jumper Wires

## Circuit Connections
* **HC-SR04 Trig Pin** -> Arduino Pin `10`
* **HC-SR04 Echo Pin** -> Arduino Pin `11`
* **Servo Signal Pin** -> Arduino Pin `12`
* **VCC & GND** -> Arduino `5V` & `GND`

## How to Run
1. Upload `radar_arduino.ino` to your Arduino Uno board using Arduino IDE.
2. Open `radar_display.pde` in Processing IDE.
3. Update the `COM` port in the Processing code to match your Arduino's port, then click **Run**.
