# Automated Guided Vehicle (AGV): navigation and perception

A small vehicle that finds its way by reading ArUco markers on the floor, stops at loading points and returns home.

![The vehicle driving along the markers, with the camera view in the corner](images/agv_run.gif)

My bachelor thesis in Mechatronics Engineering at the German University in Cairo, 2024. The clip runs at four times the real speed. Full videos are on [my portfolio](https://abdelhamid17thabet.github.io/#automated-guided-vehicle-thesis).

## My part

The vehicle was built in a team project called RoboFactory. I was responsible for the **navigation and perception module**: what the camera sees, how far off course the vehicle is, and how that reaches the motor controller.

## How it works

```mermaid
flowchart LR
    A[Webcam<br>facing the floor] --> B[Raspberry Pi 3B<br>OpenCV finds the marker]
    B -->|position error and marker ID<br>USB serial| C[Arduino Uno]
    D[MPU6050 IMU<br>wheel encoder] --> C
    E[Infrared sensor] --> C
    C --> F[Motor drivers<br>and 2 DC motors]
```

1. The camera looks down at the floor in front of the vehicle.
2. The Raspberry Pi finds the ArUco marker and measures how far it is from the center of the picture.
3. It sends that error and the marker's ID to the Arduino.
4. The Arduino corrects the motor speeds. The ID tells it what to do: go on, turn, stop at a checkpoint, or end the route.
5. An infrared sensor stops the vehicle when something is in the way.

## A problem I solved: the lost sign

At first the vehicle sometimes steered the wrong way. The Raspberry Pi sent the correct error, but the Arduino lost its plus or minus sign when it read the message.

I changed the message so that everything fits in one number, and the last digit holds the sign: 1 for a positive error, 0 for a negative one.

| Error | Marker ID | Number | How to read it |
|---|---|---|---|
| 37 | 5 | 37051 | 37, then 05, then 1 for positive |
| -37 | 5 | 37050 | 37, then 05, then 0 for negative |

## Choosing the obstacle sensor

| | Ultrasonic | Infrared |
|---|---|---|
| Range | Longer | Shorter |
| Gives a distance | Yes | No, only "something is there" |
| Use in the program | Measures distance | Interrupts the program at once |

The vehicle only needs to know when to stop, so I chose the infrared sensor. It stops the vehicle at about 20 cm.

## Results

| Measurement | Result in the thesis |
|---|---|
| Camera calibration, reprojection error | 0.43 |
| Marker center position | Within about 1 cm |
| Distance to the marker | Within about 5 cm, up to 1.9 m |
| Detection speed | About 30 frames per second |

| Route test | Result |
|---|---|
| Straight path | Followed the markers and corrected its position |
| Path with two turns | Completed |
| Long path with two loading points and a home point | Completed, but the thesis notes that it still needed tuning |

**Straight path:** the camera follows a line of markers (twice the real speed).

![The vehicle driving over a straight line of markers](images/straight_path.gif)

| Route test | Obstacle test |
|---|---|
| ![Route test in the lab](images/route.jpg) | ![A person stepping in front of the vehicle](images/obstacle_test.jpg) |

## Hardware

<img src="images/agv_from_above.jpg" alt="The open vehicle from above, with a marker in front of the camera" width="420">

| Part | Job |
|---|---|
| Logitech C270 webcam | Reads the markers |
| Raspberry Pi 3B | Runs the vision program (Python, OpenCV) |
| Arduino Uno | Controls the motors |
| MPU6050 IMU and rotary encoder | Measure the angle and the distance driven |
| Infrared proximity sensor | Detects obstacles |
| 2 DC motors with L298N drivers | Drive the vehicle |
| 2 battery packs, 12 V | Power |

The vehicle measures 40 x 40 cm and weighs 3.2 kg.

## Limits

- Vibration of the camera mount made detection less accurate.
- The castor wheel made it harder to drive straight after a turn.
- Detection depends on the light in the room.

## About this repository

It describes the project and its results. The code is not included. The numbers come from my thesis.

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This project is under the [MIT License](LICENSE).
