
# Motor Selection and Specifications

## 1. Motor Overview

A motor is an electromechanical device that converts electrical energy into mechanical energy. It is one of the most important components of a robotic system.

In a 4WD mobile robot, motors are responsible for driving the wheels and enabling the robot to move in different directions. The motor generates rotational motion, which is transmitted to the wheels through a gearbox.

For a robot using Omni or Mecanum wheels, motors play an important role in achieving forward, backward, sideways, diagonal, and rotational movement, depending on the wheel configuration and control system.

The performance of a motor depends on various parameters, such as operating voltage, RPM, torque, current consumption, gear ratio, and encoder feedback.

Selecting a suitable motor is essential to ensure smooth movement, sufficient load capacity, accurate control, and efficient operation of the robot.

## 2. Types of Motors Commonly Used in 4WD Mobile Robots

The following types of motors are commonly used in 4WD mobile robots:

- DC Geared Motor
- Encoder DC Geared Motor
- Planetary Geared DC Motor
- Brushless DC (BLDC) Motor

## 3. DC Geared Motor

A DC geared motor is one of the most commonly used motors in robotics. It consists of a DC motor connected to a gearbox.

The DC motor converts electrical energy into mechanical energy to produce rotational motion. The gearbox reduces the motor speed and increases the output torque.

DC geared motors are widely used in mobile robots because they provide controlled speed and sufficient torque for wheel movement. The motor speed can be controlled using Pulse Width Modulation (PWM), and its direction can be controlled using a motor driver.

A battery is used to provide electrical power to the motor.

### Applications

- 4WD Mobile Robots
- Robotic Vehicles
- Automated Machines
- Conveyor Systems
- Material Handling Robots

## 4. Why Are DC Geared Motors Commonly Used in 4WD Mobile Robots?

DC geared motors are commonly used in 4WD mobile robots because they provide high torque and controlled speed. The gearbox reduces the motor speed and increases the output torque, making the motor suitable for driving robot wheels.

These motors are easy to control using a motor driver and can be powered by a battery. They are also compact, cost-effective, and suitable for different robotic applications.

For robots using Omni or Mecanum wheels, DC geared motors can provide the required wheel rotation for multi-directional movement when controlled independently.

Therefore, DC geared motors are a suitable choice for 4WD mobile robots based on their speed, torque, payload, and control requirements.



## Motor Specifications (Basic)

The following table shows the basic specifications of the Johnson DC Geared Motors used for 4WD mobile robot research.

| Parameter | 60 RPM Motor | 100 RPM Motor |
|-----------|--------------|---------------|
| Motor Type | High Torque DC Geared Motor | High Torque DC Geared Motor |
| Operating Voltage | 12V DC | 12V DC |
| Output Speed | 60 RPM | 100 RPM |
| Rated Torque | 15.2 kg-cm | 10 kg-cm |
| Stall Torque | 38 kg-cm | 27.18 kg-cm |
| Gear Ratio | 1:270 | 1:180 |
| Weight | 200 g | 200 g |


## Motor Technical Specifications

The following table provides the detailed technical specifications of the Johnson Quad Encoder Geared DC Motors.

| Technical Parameter | 60 RPM Motor | 100 RPM Motor |
|--------------------|--------------|---------------|
| Model Number | RMCS-3012 | RMCS-3013 |
| Motor Type | Johnson DC Geared Motor with Quad Encoder | Johnson DC Geared Motor with Quad Encoder |
| Operating Voltage | 12V DC | 12V DC |
| Output Shaft Speed | 60 RPM | 100 RPM |
| Stall Torque | 38 kg-cm | 27.18 kg-cm |
| Rated Torque | 19 kg-cm | 12.5 kg-cm |
| Gear Ratio | 1:270 | 1:180 |
| Output Shaft CPR | 14040 CPR | 9360 CPR |
| Encoder Type | Quad Encoder | Quad Encoder |
| Hall Sensor | 13 Hall Sensor | 13 Hall Sensor |
| Base Motor CPR | 13 × 3 × 4 = 52 | 13 × 3 × 4 = 52 |
| Motor Weight | 180 g | 180 g |
| Nominal Voltage | 12V | 12V |
| No-Load Speed (Base Motor) | 18000 RPM | 18000 RPM |
| No-Load Current | 0.8 A | 0.8 A |
| Maximum Load Current | Up to 7.5 A | Up to 7.5 A |


## Encoder Pin Configuration

| Wire Color | Pin Function |
|------------|--------------|
| Orange | Encoder A (EncA) |
| Red | Encoder B (EncB) |
| Yellow | Motor Positive (Motor+) |
| Green | Motor Negative (Motor-) |
| Brown | +5V DC |
| Black | Ground (GND) |


## Motor Comparison and Best Motor Selection

The following table compares 60 RPM and 100 RPM Johnson DC Geared Motors with and without encoders.

| Motor Type | RPM | Rated Torque | Stall Torque | Encoder Feedback |
|------------|-----|--------------|--------------|-----------------|
| Non-Encoder DC Geared Motor | 60 RPM | 15.2 kg-cm | 38 kg-cm | No |
| Non-Encoder DC Geared Motor | 100 RPM | 10 kg-cm | 27.18 kg-cm | No |
| Encoder DC Geared Motor | 60 RPM | 19 kg-cm | 38 kg-cm | Yes |
| Encoder DC Geared Motor | 100 RPM | 12.5 kg-cm | 27.18 kg-cm | Yes |


## Motor Components – Official Datasheets

The following table provides the official datasheet links for the DC geared motors selected for hardware research.

| Sr. No. | Component Name | Model Number | RPM | Official Datasheet |
|:---:|---|---|:---:|---|
| 1 | Johnson Quad Encoder Geared DC Motor | RMCS-3070 | 100 RPM | [Open PDF](https://download.robokits.co.in/downloads/RMCS-3070.pdf) |
| 2 | Johnson Quad Encoder Geared DC Motor | RMCS-3064 | 60 RPM | [Open PDF](https://download.robokits.co.in/downloads/RMCS-3064.pdf) |
| 3 | Johnson Geared DC Motor | RKI-1147 | 60 RPM | [Open PDF](https://download.robokits.co.in/downloads/RKI-1147.pdf) |
| 4 | Johnson Geared DC Motor | RKI-1146 | 100 RPM | [Open PDF](https://download.robokits.co.in/downloads/RKI-1146.pdf) |

**Source:** [Robokits India](https://robokits.co.in/)


### Best Motor Selection

For a 4WD mobile robot, the Johnson 12V 60 RPM Quad Encoder Geared DC Motor (RMCS-3012) is a suitable choice when higher torque and feedback-based motor control are required.

### Reasons for Selection

- Higher rated torque compared to the 100 RPM encoder motor.
- Encoder feedback supports accurate speed measurement.
- Lower RPM provides better torque-oriented movement.
- Suitable for feedback-based speed control and odometry.
- Can be considered for payload-oriented mobile robot applications.

### Conclusion

The 60 RPM Quad Encoder Geared DC Motor is preferred for a 4WD mobile robot when torque and feedback control are the main requirements. The final selection should be validated according to the robot's total weight, payload, wheel diameter, driving mechanism, and motor driver current capacity.

