---
title: "Autonomous Mobile Robot with a Soft Manipulator Arm"
url: "amr-soft-arm"
summary: "A ROS2 differential-drive robot with a cable-driven soft arm that navigates using ArUco markers and picks up light objects. Simulation work in progress."
date: "2026-06-01T12:00:00+03:00"
featured: true
order: 2
role: "Graduation project (team of three): programming, wiring and arm design"
tags: ["Robotics", "ROS2", "Embedded systems", "Soft robotics"]
stack: ["ROS2 Jazzy", "micro-ROS", "ESP32", "C++", "Python", "OpenCV", "ArUco"]
github: "https://github.com/BassamXYZ/grad-project"
image:
  url: "/images/amr-soft-arm.webp"
  alt: "The physical prototype: a wooden mobile base with a segmented soft arm mounted at the front"
---

> **Status:** I am currently improving this project, starting with moving the mobile base to a Gazebo simulation. This page will be updated as that work is completed.

## Overview

The goal was a small mobile robot that can drive to a target area, find an object, grasp it and return. Instead of a rigid gripper, it uses a compliant arm that can wrap around light objects and tolerate small positioning errors.

## Hardware

- **Mobile base:** a differential-drive platform with two DC motors and an L298N motor driver.
- **Controller and sensors:** an ESP32, an MPU6050 inertial sensor and an ESP32-CAM.
- **Arm actuation:** two stepper motors pull the cables, and an MG996R servo rotates the base of the arm.

## How it works

- **Embedded control:** an ESP32 running micro-ROS drives the motors and arm actuators and reads the IMU. Heavier processing runs on a PC with ROS2.
- **Navigation:** an ESP32-CAM streams images, ArUco markers provide position references, and IMU data helps between detections.
- **Object tracking:** HSV color segmentation in OpenCV locates the target for the final approach.
- **Soft arm:** a 3D-printed, segmented arm pulled by cables, on a rotating base. Its design is based on [SpiRobs](https://arxiv.org/abs/2303.09861) (Wang et al., 2024).

![CAD model of the segmented soft arm](/images/amr-soft-arm-cad.webp)

## Software structure

On the PC, ROS2 runs separate nodes for tasks such as image processing, navigation and motion commands. The ESP32 connects through micro-ROS, receiving commands and publishing sensor readings. This separation made it possible to test each part on its own before integrating the system.

## Arm design

The arm follows the logarithmic spiral geometry used in SpiRobs: its segments become gradually smaller from the base to the tip. Pulling the cables curls the structure around an object, without a separate motor at every joint. This keeps the motors at the base and the arm itself light. I modeled the parts in SolidWorks before 3D printing them.

## A typical task

1. The robot drives towards the target area using ArUco markers as references.
2. The camera searches for an object of a chosen color.
3. The robot turns and approaches based on the object's position in the image.
4. The arm curls around the object, and the robot drives back.

Before integration, the camera was calibrated to correct lens distortion, the inertial sensor offsets were measured, and color ranges were tuned under lab lighting.

## Results and limitations

The physical prototype integrated navigation, tracking, grasping and return. In a small lab test, it completed the full sequence in **2 of 4 trials**.

The main limits were hardware: weak drive motors, low camera quality, and an arm that lost grip as objects became heavier or larger.

## What I learned

This project connected mechanical design, electronics, embedded firmware and computer vision in one system. Splitting the work between the ESP32 and a PC kept low-level control separate from image processing. It also showed that software cannot fully compensate for weak actuators or poor images, and that hardware should be tested early against the task it has to perform. Color segmentation was simple and fast to set up, but it depends on lighting and cannot tell apart different objects of the same color.

## Next steps

- Simulate the mobile base in Gazebo, then add SLAM and Nav2.
- Replace color tracking with a YOLO detector and measure its accuracy and latency.

The soft arm will remain a physical prototype; it is not part of the planned simulation.

## Code

- [Main project repository](https://github.com/BassamXYZ/grad-project)
- [ESP32 firmware](https://github.com/BassamXYZ/esp32)
- [Differential-drive interface](https://github.com/BassamXYZ/esp-diff-interface)
- [ESP32-CAM to ROS streamer](https://github.com/BassamXYZ/espcam-ros-streamer)
