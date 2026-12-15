# Smart Automotive Control System

An STM32-based embedded vehicle simulation project developed using Embedded C. This project demonstrates Bluetooth-based vehicle control, PWM motor driving, sensor monitoring, automatic headlights, turn indicators, and LCD status display.

## Project Overview

The Smart Automotive Control System simulates basic vehicle functions using an STM32F446RE Nucleo-64 development board. Commands are sent wirelessly from a mobile device through an HC-06 Bluetooth module. The STM32 processes the commands and controls the motors and indicators while monitoring sensor inputs.

## Hardware Components

- STM32F446RE Nucleo-64
- ADXL345 3-axis accelerometer
- HC-06 Bluetooth module
- L298N motor driver
- DC motors
- LDR sensor
- 20x4 LCD with PCF8574 I2C backpack
- LEDs for headlights and turn indicators

## Software and Technologies

- Embedded C
- STM32 register-level programming
- GPIO
- UART
- SPI
- I2C
- ADC
- Timer-based PWM
- SysTick

## Main Features

- Bluetooth-based vehicle ON/OFF control
- Forward, backward, left, right and stop commands
- DC motor speed control using PWM
- Automatic headlights based on ambient light
- Accelerometer-based motion monitoring
- Left and right turn indicators
- 20x4 LCD status display
- Motion-warning response with reduced motor speed

## Communication Interfaces

| Interface | Peripheral | Purpose |
|---|---|---|
| UART2 | HC-06 | Bluetooth commands |
| SPI1 | ADXL345 | Acceleration data |
| I2C1 | PCF8574 LCD | Display information |
| ADC1 | LDR | Ambient light measurement |
| TIM2 PWM | L298N | Motor speed control |
| GPIO | LEDs and motor driver | Direction and indicator control |

## Working Principle

1. The mobile device sends commands through Bluetooth.
2. The STM32 receives commands through UART.
3. The controller operates the motors through the L298N motor driver.
4. The LDR measures ambient light to control the headlights.
5. The ADXL345 provides acceleration readings through SPI.
6. The indicators and LCD are updated periodically.
7. The LCD displays vehicle status and sensor information.

## Repository Structure

```text
Smart-Automotive-Control-System/
├── README.md
├── Core/
│   ├── Inc/
│   │   └── header.h
│   └── Src/
│       ├── main.c
│       └── header.c
├── Images/
└── Documentation/
```

## Future Improvements

- CAN communication
- Improved sensor calibration
- Fault detection and diagnostics
- Dedicated mobile application

## Author

**Rithika C**  
Embedded Systems | Firmware Development  
BE – Electrical and Electronics Engineering
