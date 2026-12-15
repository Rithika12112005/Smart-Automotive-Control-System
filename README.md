# Smart Automotive Control System
### Embedded Vehicle Simulation Platform

## Project Overview
The Smart Automotive Control System is an STM32-based embedded project developed to simulate automotive control functionalities. The system integrates Bluetooth communication, motor control and sensor interfacing to demonstrate intelligent vehicle operations using Embedded C programming.

## Features
- Wireless vehicle control using Bluetooth.
- Forward, backward, left, right and stop operations.
- DC motor control using L298N motor driver.
- PWM-based motor speed control using STM32 TIM2.
- Motion detection using ADXL345 accelerometer.
- Automatic headlight control using LDR sensor.
- Indicator and motion-based safety alert functionalities.
- LCD display for system information.

## Hardware Components
- STM32F446RE Microcontroller
- L298N Motor Driver
- HC-06 Bluetooth Module
- ADXL345 Accelerometer
- LDR Sensor
- 20x4 LCD Display
- DC Motors

## Software and Technologies
- Embedded C
- STM32CubeIDE
- Bare-Metal Programming
- GPIO
- UART Communication
- SPI Communication
- ADC
- PWM
- STM32 Timers

## System Architecture

The STM32 microcontroller acts as the central controller and interfaces with different peripherals.

- **Bluetooth (HC-06):** Receives wireless commands from a mobile application through UART.
- **Motor Driver (L298N):** Controls the direction of DC motors.
- **PWM (TIM2):** Controls motor speed.
- **ADXL345:** Detects vehicle motion and acceleration through SPI communication.
- **LDR:** Monitors ambient light conditions for automatic headlight control.
- **LCD:** Displays system information.

## Working Principle

1. The user sends vehicle movement commands through a mobile application.
2. The HC-06 Bluetooth module receives commands and transfers them to the STM32 through UART.
3. The STM32 processes the commands and controls the motors using the L298N driver.
4. PWM signals regulate the motor speed.
5. The ADXL345 accelerometer monitors vehicle movement and detects sudden motion.
6. The LDR sensor monitors surrounding light conditions and supports automatic headlight operation.
7. The LCD displays relevant system information.

## Applications
- Automotive embedded systems.
- Vehicle control simulation.
- Sensor-based vehicle monitoring.
- Embedded firmware development.

## Future Enhancements
- CAN communication integration.
- RTOS-based task management.
- Advanced automotive safety features.

## Project Information

**Project Name:** Smart Automotive Control System  
**Domain:** Embedded Systems  
**Controller:** STM32F446RE  
**Programming Language:** Embedded C  
**Development Environment:** STM32CubeIDE

## Author
**Rithika C**

