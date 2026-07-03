# Aerospace Self-Balancing Robot

## Project Description
This is a two-wheeled self-balancing robot built using an Arduino. The goal of the project was to create a robot that can stay upright on its own by constantly adjusting its wheels, mimicking the balancing systems used in aerospace engineering.

## Key Features
* Uses an IMU sensor to detect tilt angles in real-time.
* Uses a PID control algorithm to keep the robot balanced.
* Custom-built chassis designed for stability.

## Components Used
* **Microcontroller:** Arduino (e.g., Uno / Nano)
* **Sensor:** MPU6050 (Gyroscope and Accelerometer)
* **Motors:** 2x DC Gear Motors
* **Motor Driver:** L298N (or similar driver)
* **Power:** Li-ion battery pack

## How to Run the Code
1. Open the `.ino` file in the Arduino IDE.
2. Install the necessary libraries for the MPU6050 sensor.
3. Upload the code to your Arduino.
4. Turn on the robot and hold it upright for a moment to let the sensor calibrate.
