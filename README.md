## Overview
![Alcoholic Bottles](docs/images/AlcoholicBottles.jpeg)
Six-Axis Robotic Arm Bartender

## Creating a Branch
- git branch name-of-branch (creates branch)
- git push -u origin name-of-branch (publishes the branch to GitHub)

## Working with Different Branches
- git fetch (view changes made so far by teammates for a branch, WITHOUT it changing your own work)
- git branch (lists local branches, current branch indicated by *)
- git branch -a (lists local AND remote branches)
- git switch name-of-branch (switches to existing branch)
- git restore --source name-of-other-branch -- name-of-file (adds file from another branch onto yours)
- git restore --source name-of-other-branch -- grandparent-folder/parent-folder/folder (adds folder from another branch onto yours)

## Editing in a Specific Branch
- git pull
- git add .
- git commit -m "describe changes here"
- git push

## Hardware Architecture
- Macbook
- Teensy 4.1 Microcontroller
- AS5600 Encoders
- DM542 Stepper Drivers (for Nema 23, Nema 17)
- A4988 Stepper Drivers (for Nema 14)
- Externally mounted RGB-D Camera

## Software Architecture
- Machine Learning: Object Recognition, Image Segmentation
- Classical Robotics: Inverse Kinematics, Collision Avoidance, Trajectory Generation, Motor Control
- Python for perception and task planning, C++ for ROS2 and Teensy hardware interfaces

## Program Flowchart
![Program Flowchart](docs/images/ProgramFlowchart.png)

## Gallery
![Image Segmentation](docs/images/ImageSegmentation.jpg)

&nbsp;

![RGB-D Pointcloud](docs/images/RGB-DPointcloud.jpg)

&nbsp;

![MoveIt](docs/images/MoveIt.png)

## Software Stack
- ROS2: connects hardware and software using nodes and topics, in addition to offering pre-built packages for common robotics tasks such as mapping, navigation, motion planning, 3D visualization, and virtual simulation
- YOLO Segmentation: add bounding boxes, class labels, confidence scores, pixel-level masks for computer vision within milliseconds (real-time object detection)
- SAM: annotating custom dataset for the hundreds~thousands scale (technically unnecessary)
- RViz: 2D image and 3D pointcloud visualizations
- MoveIt: motion planning, manipulation, collision checking, and forward kinematics / inverse kinematics solving framework for ROS
- OpenCV: image processing and camera calibration (ex: optical distortion, camera to base transformation, cropping and filtering images)
- PyTorch: deep learning computational framework used during model training (may be basically completely abstracted away)
- PlatformIO: programming Teensy microcontroller
- MATLAB / Simulink for forward kinematics and inverse kinematics validation, workspace and singularity analysis, PID controller analysis, smooth trajectory and acceleration profile validation, dynamic simulations

## Repository Structure
- firmware: low-level hardware control (compiled for ARM Cortex-M7 processor on Teensy microcontroller)
- ros_workspaces: high-level robot operation (compiled for M1 processor on Macbook)
- training: machine learning training



robotic_bartender/
│
├── firmware/
│   ├── main.cpp
│   ├── encoder.cpp
│   ├── stepper.cpp
│   ├── joint_controller.cpp
│   ├── trajectory.cpp
│   ├── serial_protocol.cpp
│   └── safety.cpp
│
├── ros2_ws/src/
│   │
│   ├── bartender_description/
│   │   ├── urdf/
│   │   └── meshes/
│   │
│   ├── bartender_hardware/
│   │   ├── hardware_interface.cpp
│   │   └── serial_interface.cpp
│   │
│   ├── bartender_moveit_config/
│   │   ├── config/
│   │   └── launch/
│   │
│   ├── bartender_perception/
│   │   ├── detect_objects.py
│   │   ├── process_pointcloud.py
│   │   ├── estimate_pose.py
│   │   ├── camera_calibration.py
│   │   ├── visualize_detections.py
│   │   └── models/
│   │       └── best.pt
│   │
│   ├── bartender_grasping/
│   │   ├── generate_grasps.py
│   │   └── evaluate_grasps.py
│   │
│   ├── bartender_manipulation/
│   │   ├── motion_planner.py
│   │   ├── gripper_controller.py
│   │   ├── pick_and_place.py
│   │   ├── pouring_planner.py
│   │   ├── pouring_controller.py
│   │   └── planning_scene.py
│   │
│   ├── bartender_task/
│   │   ├── state_machine.py
│   │   └── drink_server.py
│   │
│   └── bartender_bringup/
│       └── launch/
│
├── training/
│   ├── capture_images.py
│   ├── sam_segmenter.py
│   ├── train_yolo.py
│   ├── train_flow_model.py
│   └── dataset/
│
└── README.md