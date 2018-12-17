# **Prius SLAM**
## **Introduction**
This project will be phase 1 of an effort of building an autonomous car. It is aimed at interfacing all sensors required to build and control an autonomous car. It focuses on using a monocular camera to simultaneously map and localize in its environment. This component was integrated with a small car to demonstrate the pure pursuit algorithm

## **Overall system architecture**
![System Architecture](https://ibb.co/BGdZ6Pp)

## **Baseline Goals**
**Baseline 1:** Running ORB SLAM using a monocular camera using Nvidia Jetson TX1 \
**Baseline 2:** Run SLAM on the onboard computer \
**Baseline 3:** Getting pose from ORB SLAM and publish to ROS node.

## **Reach Goals**
**Reach 1:** Perform SLAM on a car and generating a closed loop map in a real environment. \
**Reach 2:** Stop sign detection using Yolo V3. \
**Reach 3:** Demonstrate Pure pursuit.









## **ORBSLAM**
ORB-SLAM2 is a real-time SLAM library for Monocular, Stereo and RGB-D cameras that computes the camera trajectory and a sparse 3D reconstruction (in the stereo and RGB-D case with true scale). It is able to detect loops and relocalize the camera in real time. The library can be compiled without ROS. ORB-SLAM2 provides a GUI to change between a SLAM Mode and Localization Mode.

### **Installing ORBSLAM**
**Prerequisites** 
The library has been tested in Ubuntu 12.04, 14.04 and 16.04, but it should be easy to compile in other platforms. A powerful computer (e.g. i7) will ensure real-time performance and provide more stable and accurate results.
1.	C++11 or C++0x Compiler
2.	Pangolin
3.	OpenCV
4.	Eigen3
5.	ROS





## **Running ORBSLAM**
Before starting the main program to launch tracking there are few prerequisite steps:
1. 	Roscore: Main master communicating with the nodes of camera and ORBSLAM. Start “roscore” on one terminal
2. Set up Camera node: A ROS node for the camera will be the interface for the main program to access image 
        frames from the camera. For the purposes of this project, a point grey camera was used and it was setup using the command\ 
     `   rosrun camera1394 camera1394_node _guid:=00b09d0100e62a67  _video_mode:=640x480_mono8 _isopeed:=400 _frame_rate:=30`


   where,
   _guid is the serial id of camera connected. This camera serial number can be obtained from the datasheet. 
  
   The detailed procedure to connect the camera and start a camera node can be seen in the link below\
   [Connecting to Camera 1394](http://wiki.ros.org/camera1394/Tutorials/ConnectingToIEEE1394Camera) 

   The above command sets up a node with the topic `/camera/image_raw` which is where ORBSLAM software looks for 
   getting the input images\
3. After the master (roscore) and camera node have been setup, the path to the ORBSLAM directory on the local host 
   has to be added to the ROS_PACKAGE_PATH environment variable. For eg\
   `export ROS_PACKAGE_PATH=${ROS_PACKAGE_PATH}:/home/nvidia/ORB_SLAM2`
4. Once the environment variable is set, navigate to the directory holding the contents of ORBSLAM and start 
   ORBSLAM using the command 
   `rosrun ORB_SLAM2 Mono Vocabulary/ORBvoc.txt Examples/Monocular/TUM1.yaml`




***









***

***
> > 