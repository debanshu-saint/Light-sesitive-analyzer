Arduino-Based Automatic Light Detection and Buzzer Alert System

Project Description

The Arduino-Based Automatic Light Detection and Buzzer Alert System is an electronic project designed to detect changes in surrounding light intensity using a Light Dependent Resistor (LDR).

The LDR senses the amount of light falling on it and sends the corresponding signal to the Arduino Nano through an analog input pin. A 10kΩ resistor is used to form a voltage divider circuit. The Arduino processes the sensor readings and compares them with a predefined threshold value.

When the light intensity falls below the specified threshold, the Arduino activates a buzzer to produce an alert sound. When sufficient light is detected, the buzzer remains switched off.

This project demonstrates the practical application of sensors, microcontrollers, and basic automation. It can be used as a foundation for automatic lighting systems, light-sensitive security alerts, and other smart electronic applications.

Components Required

1. Arduino Nano
2. Light Dependent Resistor (LDR)
3. 10kΩ resistor
4. Buzzer
5. Breadboard
6. Jumper wires
7. USB cable

Working Principle

The LDR changes its resistance according to the surrounding light intensity. The Arduino Nano reads the voltage from the LDR-resistor voltage divider through analog pin A0. Based on the programmed threshold, the Arduino controls the buzzer connected to digital pin D8.

Applications

- Light-sensitive alarm systems
- Automatic lighting control
- Dark-room detection
- Basic security alert systems
- Sensor-based automation projects

Objective

To develop a simple and cost-effective light detection system using Arduino Nano that automatically activates a buzzer when the surrounding light level falls below a predefined threshold.
