# **Prius SLAM**
## **Introduction**
This project will be phase 1 of an effort of building an autonomous car. It is aimed at interfacing all sensors required to build and control an autonomous car. It focuses on using a monocular camera to simultaneously map and localize in its environment. This component was integrated with a small car to demonstrate the pure pursuit algorithm

##**Overall system architecture**

![System Architecture](https://ibb.co/BGdZ6Pp)\

## **Baseline Goals**
**Baseline 1:** Running ORB SLAM using a monocular camera using Nvidia Jetson TX1 \
**Baseline 2:** Run SLAM on the onboard computer \
**Baseline 3:** Getting pose from ORB SLAM and publish to ROS node.

**### Reach Goals**
**Reach 1:** Perform SLAM on a car and generating a closed loop map in a real environment. \
**Reach 2:** Stop sign detection using Yolo V3. \
**Reach 3:** Demonstrate Pure pursuit.\

