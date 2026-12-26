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