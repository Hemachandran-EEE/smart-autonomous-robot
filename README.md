# Smart Autonomous Collision-Avoidance Mobile Robot

## Project Overview

The **Smart Autonomous Collision-Avoidance Mobile Robot** is an
Arduino-based four-wheel-drive (4WD) robotic vehicle designed to detect
obstacles and respond autonomously.

An HC-SR04 ultrasonic sensor is mounted on an SG90 servo motor. The
servo points the sensor toward the right, centre, and left so the robot
can check the path ahead. An Arduino Uno processes the distance
measurements and controls the motors through a compatible L293D motor
shield.

> **Implementation note:** The firmware described in this repository is
> the obstacle-avoidance version. Bluetooth control and line tracking
> are not included in this firmware unless you add and document those
> features separately.

## Project Objectives

-   Build a four-wheel-drive mobile robot using an Arduino Uno.
-   Detect nearby obstacles using ultrasonic distance measurement.
-   Scan multiple directions using a servo-mounted sensor.
-   Control four DC geared motors through a motor driver shield.
-   Stop and perform a reverse recovery when an obstacle is confirmed.
-   Use filtered sensor readings to reduce false detections.

## Hardware Components

  ------------------------------------------------------------------------
  Component                                 Quantity Purpose
  --------------------- ---------------------------- ---------------------
  Arduino Uno                                      1 Main controller

  L293D motor shield                               1 DC motor control

  74HC595 shift                  As fitted on shield Motor direction
  register                                           control

  TT DC geared motors                              4 Robot movement

  HC-SR04 ultrasonic                               1 Distance measurement
  sensor                                             

  SG90 servo motor                                 1 Sensor scanning

  4WD robot chassis                                1 Mechanical platform

  Battery pack and                             1 set Power supply
  holder                                             

  Jumper wires                           As required Connections
  ------------------------------------------------------------------------

Check the exact motor-shield model and its pin mapping before using the
firmware. A standalone L293D module is not necessarily wired or
controlled in the same way as an L293D shield containing a 74HC595 shift
register.

## Working Principle

1.  On startup, the Arduino initializes the motor-control outputs and
    centres the servo.
2.  The ultrasonic sensor measures the distance to objects in front of
    the robot.
3.  The servo scans three directions: right, centre, and left.
4.  The controller compares the measured distances with the configured
    obstacle threshold.
5.  If all three scanned zones are clear, the robot moves forward.
6.  During forward movement, the sensor continues a slow sweep and
    periodically checks the distance.
7.  If an obstacle is detected within the configured threshold, the
    robot stops and takes additional readings to confirm the detection.
8.  If the obstacle is confirmed, the robot reverses for a configured
    duration, stops, and scans again.
9.  The robot resumes forward movement only when the scan indicates that
    the path is clear.

## Firmware Features

-   Arduino C/C++ firmware.
-   Two-state finite state machine:
    -   `STATE_SCAN_AND_CHECK`
    -   `STATE_MOVING_FORWARD`
-   Servo-based three-zone scanning.
-   HC-SR04 ultrasonic distance measurement.
-   Three-sample median filtering for obstacle confirmation.
-   Timed reverse recovery.
-   Motor startup kick to help overcome initial friction.
-   Serial diagnostic output at 9600 baud.

## Software Requirements

-   Arduino IDE
-   Arduino AVR board support
-   Servo library (included with the standard Arduino environment)
-   Compatible L293D motor shield with the documented 74HC595
    arrangement

## Repository Structure

``` text
smart-autonomous-robot/
├── README.md
├── Arduino_Code/
│   └── ObstacleAvoidingRobot.ino
├── Documentation/
│   └── Project_Report.pdf
├── Images/
│   ├── robot_prototype.jpg
│   ├── circuit_diagram.png
│   └── block_diagram.png
├── COMPONENTS.md
└── WIRING.md
```

Add the files and images to these folders as they become available.
Replace the example image filenames with your actual filenames.

## How to Use

1.  Assemble the robot according to the wiring documentation for the
    exact motor shield used.
2.  Connect the Arduino Uno to the computer using a USB cable.
3.  Open `Arduino_Code/ObstacleAvoidingRobot.ino` in Arduino IDE.
4.  Select the correct Arduino Uno board and serial port.
5.  Verify the sketch and resolve any library or pin-mapping differences
    for your hardware.
6.  Upload the sketch to the Arduino.
7.  Test the robot with its wheels safely raised before allowing it to
    move on the floor.
8.  Observe the Serial Monitor at 9600 baud to review distance readings
    and state messages.
9.  Adjust the obstacle threshold and motor settings only after
    controlled testing.

## Calibration and Testing

-   **Motor direction:** Check that all wheels rotate in the intended
    direction. Correct motor polarity or the corresponding inversion
    settings in the firmware.
-   **Servo direction:** Confirm that the configured right and left
    angles match the physical orientation of the robot.
-   **Ultrasonic readings:** Compare sensor readings against known
    distances and check for unstable readings.
-   **Obstacle response:** Test with a soft, lightweight obstacle in a
    clear, supervised area.
-   **Power stability:** Confirm that the motor supply can provide the
    required current and that the Arduino does not reset when motors
    start.

Keep hands, cables, and loose objects clear of the wheels during
testing. Do not test near stairs, roads, pets, or people.

## Known Limitations

-   The baseline firmware performs reverse recovery; it does not
    guarantee that the robot will steer around every obstacle.
-   Movement and reverse duration are time-based rather than measured
    with wheel encoders.
-   Ultrasonic sensors can have difficulty detecting soft, narrow, or
    angled surfaces.
-   A single horizontal sensing plane cannot reliably detect drop-offs
    or every low obstacle.
-   Performance depends on the motor shield, battery condition, floor
    surface, and mechanical assembly.

## Future Improvements

-   Add differential left and right turning after validating the chassis
    and motor directions.
-   Integrate wheel encoders for more accurate movement.
-   Add additional sensors for low obstacles and drop-off detection.
-   Add a documented Bluetooth-control mode.
-   Add line-tracking sensors and a separate line-following mode.
-   Improve power management and sensor diagnostics.

## Team

**Team Name:** Short Circuit Squard\
**Institution:** KPR Institute of Engineering and Technology

Add the names and contributions of all team members here, with their
permission.

## Conclusion

This project demonstrates the integration of embedded programming,
ultrasonic sensing, servo positioning, and DC motor control in a 4WD
mobile robot. It provides a practical foundation for learning autonomous
navigation and embedded-system development.

------------------------------------------------------------------------

*Please verify the wiring, component model numbers, and firmware against
your actual prototype before presenting or publishing this repository.*
