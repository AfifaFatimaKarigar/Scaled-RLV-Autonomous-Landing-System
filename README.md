# Scaled RLV Autonomous Landing System
### Development of an Avionics-Based Autonomous Landing System for a Scaled Reusable Launch Vehicle

## Overview

This project focuses on the development of an avionics-based autonomous landing system for a scaled Reusable Launch Vehicle (RLV).

The system demonstrates the integration of mechanical landing-leg deployment, embedded avionics, sensor-based state monitoring, and autonomous deployment logic within a scaled rocket prototype.

The primary objective is to develop and demonstrate a four-leg deployable landing mechanism that can automatically transition from its folded configuration to its deployed configuration based on predefined landing conditions.

The project combines mechanical design, CAD modelling, additive manufacturing, embedded systems, sensor integration, and simulation-based verification to demonstrate key aspects of reusable launch vehicle recovery systems.

## Key Features

### 1. Mechanical Design and Fabrication
- 3D CAD modelling of the scaled RLV structure using SolidWorks.
- Four-leg deployable landing mechanism.
- Servo-driven landing-leg actuation.
- Custom-designed servo arms and mechanical linkages.
- Internal avionics compartments.
- PLA-based 3D printing and prototype assembly.

### 2. Embedded Avionics System

The avionics architecture uses an ESP32 microcontroller for sensor processing and actuator control.

Integrated hardware includes:
- ESP32 microcontroller.
- MPU6050 accelerometer and gyroscope.
- VL53L0X time-of-flight distance sensor.
- Four servo actuators for landing-leg deployment.

### 3. Autonomous Deployment Logic

The deployment algorithm processes sensor measurements and determines when the landing legs should be deployed.

The system follows a state-machine architecture:

| State | Function |
|---|---|
| WAIT | Initializes the deployment system. |
| MONITOR | Continuously monitors sensor measurements. |
| DEPLOY | Issues commands to deploy the landing legs. |
| VERIFY | Checks deployment feedback. |
| COMPLETE | Confirms successful deployment. |

The deployment sequence incorporates threshold-based triggering and deployment verification.

### 4. Sensor-Based Monitoring

The system uses:
- Inertial measurements for vehicle orientation and motion monitoring.
- Distance measurements for ground-proximity detection.
- Sensor-based decision logic for deployment triggering.

### 5. Digital-Twin and Telemetry Visualization

A real-time monitoring interface is developed to visualize the scaled rocket's orientation and system behaviour.

The visualization framework includes:
- 3D rocket model.
- Sensor-responsive orientation visualization.
- Telemetry monitoring.
- Deployment-state representation.

### 6. Simulation and Verification

The deployment algorithm is evaluated using MATLAB simulations.

Four principal test scenarios are considered:

1. **Threshold Not Reached:** The system remains in the monitoring state without issuing a deployment command.
2. **Threshold Reached:** The deployment command is triggered when the configured condition is satisfied.
3. **Successful Deployment:** Deployment feedback is received and the system transitions to COMPLETE.
4. **Deployment Verification Timeout:** Missing feedback triggers a timeout without falsely confirming successful deployment.

All four simulated test cases demonstrated the expected state-machine behaviour.

## System Architecture

The project follows an integrated mechanical, electrical, and software development workflow:

1. Mechanical CAD design and component modelling.
2. Fabrication of structural components using 3D printing.
3. Hardware assembly and servo-actuator integration.
4. ESP32-based sensor acquisition and processing.
5. Development of autonomous deployment logic.
6. MATLAB-based deployment algorithm simulation.
7. Telemetry visualization and system monitoring.
8. Mechanical and functional testing.

## Hardware and Software

| Category | Components / Tools |
|---|---|
| Microcontroller | ESP32 |
| IMU | MPU6050 |
| Distance Sensor | VL53L0X |
| Actuation | Four servo motors |
| CAD Design | SolidWorks |
| Simulation | MATLAB |
| Programming | C++ (Arduino IDE) |
| Visualization | 3D digital-twin interface |
| Fabrication | PLA 3D printing |

## Project Progress

| Development Stage | Status |
|---|---|
| Mechanical CAD modelling | Completed |
| 3D printing and fabrication | Completed |
| Prototype assembly | Completed |
| Four-leg mechanism integration | Completed |
| Servo-actuator functional testing | Completed |
| Sensor-based 3D visualization | Demonstrated |
| Deployment state-machine development | Implemented |
| MATLAB deployment simulation | Completed |
| Digital-twin and telemetry development | In progress |
| Integrated autonomous deployment testing | Further development |

## Future Development

- Improve autonomous landing-state estimation.
- Integrate physics-based descent and landing simulations.
- Enhance real-time telemetry and digital-twin capabilities.
- Implement additional deployment fault-detection mechanisms.
- Evaluate deployment reliability under different initial conditions.
- Integrate more advanced landing stability and contact-detection logic.
- Expand hardware-in-the-loop testing.

## Applications

The project demonstrates engineering concepts relevant to:

- Reusable launch vehicle recovery systems.
- Aerospace embedded avionics.
- Autonomous landing mechanisms.
- Sensor-based decision-making.
- Deployable spacecraft and launch vehicle structures.
- Real-time aerospace telemetry systems.

## Disclaimer

This project is a scaled academic demonstrator intended to investigate the mechanical and embedded-system aspects of reusable launch vehicle landing-leg deployment. It does not represent a flight-qualified autonomous rocket landing system.

## Acknowledgements

Developed as part of the B.Tech Aerospace Engineering programme at M. S. Ramaiah University of Applied Sciences.

---

**Building the foundations of autonomous recovery systems for reusable launch vehicles.**
