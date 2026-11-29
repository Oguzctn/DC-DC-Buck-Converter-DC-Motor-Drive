# DC-DC Buck Converter Based DC Motor Drive

## 1. Overview

This project focuses on the modeling and simulation of a DC motor drive system powered by a DC-DC Buck Converter using MATLAB/Simulink.

The main objective is to investigate the dynamic behavior of a DC motor under different mechanical load conditions.

## 2. System Components

- DC Voltage Source
- MOSFET Switching Device
- Freewheeling Diode
- Inductor and Capacitor
- PWM Pulse Generator
- Permanent Magnet DC Motor
- Torque Load
- Voltage, Current and Speed Measurement Blocks

## 3. Project Objectives

- Modeling a DC-DC Buck Converter based DC motor drive.
- Investigating motor armature current and angular speed.
- Analyzing motor performance under different load torque conditions.
- Examining the dynamic response to sudden load changes.

## 4. Simulation Results

### 4.1 Initial Simulation

![Initial Simulation](results/simulation_results.png)

### 4.2 Constant Load Torque Analysis

The motor response was investigated under different constant load torque conditions.

| Load Torque | Simulation |
|---|---|
| 0 Nm | [View Result](results/torque0.png) |
| 0.5 Nm | [View Result](results/torque0.5.png) |
| 1 Nm | [View Result](results/torque1.png) |
| 1.5 Nm | [View Result](results/torque1.5.png) |

### 4.3 Dynamic Load Response

A step change in mechanical load torque was applied to investigate the motor's transient response.

![Dynamic Load Response](results/dynamic_load_response.png)

## 5. Software

- MATLAB
- Simulink

## 6. Project Status

Ongoing – Further simulation studies and performance analysis are planned.

## 7. Repository Contents

- `DC_Motor_Buck_Converter.slx` – MATLAB/Simulink model.
- `results/` – Simulation output figures and experimental results.
