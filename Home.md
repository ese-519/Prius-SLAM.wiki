# **Prius SLAM**


## **Overall system architecture**
[System Architecture](https://ibb.co/BGdZ6Pp)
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


[Camera Calibration ](https://ibb.co/FXtz0Mz)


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
   ORBSLAM using the command\ 
   `rosrun ORB_SLAM2 Mono Vocabulary/ORBvoc.txt Examples/Monocular/TUM1.yaml`
    
    The arguments in the command line are as follows:\
    * Mono – specifies that a monocular camera is connected\
    * Vocabulary/ORBvoc.txt – points to the vocabulary file to be used. The above mentioned above is the default 
      path\
    * Examples/Monocular/TUM1.yaml: YAML file which holds the camera calibration parameters

## **SLAM Mode**
   The code searches for a map.bin in the contents of the folder. If it does not find a map.bin, it proceeds to launch ORBSLAM in SLAM mode and creates a new map. Once ORBSLAM starts, a camera window and a map window open up. Small green dots will start to appear on the camera window which indicates that the camera is attempting to track features of the environment. In order to lock on to the features, small movements about the camera are introduced. After a short while of inducing small movements in the camera, the camera locks on to the ORB features in each frame and populates the map with these points. At this point, ORBSLAM is ready to record and map the features about the environment. The software was tested to map local environments like an indoor room as well as outdoor environment like a parking lot. 

## **Localization Mode**
Localization mode of ORBSLAM is where the map for the environment is already built and the current pose of the camera is extracted. Localization mode can be activated by two methods:

1.  At the time of starting ORBSLAM, if an already built map exists in the current folder, ORBSLAM loads this 
    map and starts in localization mode. The software starts to track features in the current frame and tries 
    to localize itself in the already existing map. Once a track has been established, it generates poses of 
    the camera position in the map.
2.  If ORBSLAM was started in SLAM mode and a map was built, it can easily be switched into localization mode 
    using the map window. A check box for localization mode on the left side of the map window allows for an 
    easy switch between localization and SLAM mode.

## **Building and localizing in Indoor Environment**
  For demonstration, part of an indoor room was mapped, and the localization mode was tested. The software was successfully able to build a map in SLAM mode and localize in the indoor room. The published frames were captured on /orb/pose_unscaled as a /tf message which had a x,y,z coordinates as well as the orientation of the camera in the form of a quaternion. 
A demo video of the same can be seen here

   [SLAM in an Indoor room](https://youtu.be/CVrEuBaEnfE )


## **Building and localizing in a Toyota Prius Car **
The camera was mounted on top of a Toyota Prius with software package running on a Jetson TX2 and the parking lot at Pennovation in University of Pennsylvania was mapped and the car was localized in the build map. In the demonstration link below, it can be seen that the built map is a closed loop around the parking lot and the software is running in localization mode while simultaneously publishing camera poses

[Map of Parking Lot](https://ibb.co/y685zsp)

Link to the demo Video

[SLAM in a Toyota Prius](https://www.youtube.com/watch?v=a0jAbPUebc4 )

## **Pure Pursuit**
Pure pursuit is a tracking algorithm that works by calculating the curvature that will move a vehicle from its current position to some goal position. The whole point of the algorithm is to choose a goal position that is some distance ahead of the vehicle on the path. We can think of pure pursuit as a vehicle as chasing a point on the path some distance ahead of it - it is pursuing that moving point. 
	In order to test the efficiency of ORBSLAM as a solution for a localization module, it was integrated with an RC car used from the F1/10 (ESE 680) class at University of Pennsylvania. The module was integrated as the localization module responsible for mapping the environment and localizing in the built map. Once the map was built and the car was able to localize itself in the environment, a set of waypoints were generated. These waypoints were fed into the pure pursuit algorithm and the car was made to follow the waypoints using the ORBSLAM poses as the current location of the car



## **ORBSLAM Integration with F1/10 car** 

### **Publishing Odometry Messages**
In order to allow for easy integration of this module as a SLAM module, the software was enabled to produce message in the form of odometry messages. Odometry messages are used popularly in robotics to hold the position and velocity of robot. The tf frame published previously was put into the bigger container of Odometry message. This change was incorporated before 

### **Creating Waypoints**
Waypoints were created after building a map of a corridor of an indoor building and collecting camera poses in the localization mode.

[Waypoints Logger](https://ibb.co/1zKDVwW)

[Integration with F1/10 car](https://ibb.co/hWfS8q5)

The video below shows a partial implementation of the algorithm:
 
[Pure Pursuit on F1/10 car](https://www.youtube.com/watch?v=fGaxx3u6_0s&feature=youtu.be)


## **Object Detection using Yolo V3**
Yolo V3 is the third version of an open source project YOLO. YOLO is a real-time object detection system. It is a neural network trained to identify common place objects. It expands as You Only Look Once and it works by applying a single neural network which divides the image into regions and predicts bounding boxes and probabilities for each region. These bounding boxes are weighted by the predicted probabilities. The higher the probability the greater the confidence in predicting the object. 
	For the purpose of this project the YOLO network was run on the NVIDIA Jetson TX2 platform making use of the GPU. In order to run this on the GPU, CUDA needs to be installed in the TX2. The steps for installing CUDA can be found in the given link 

[Steps to Install CUDA on Jetson TX2](https://elinux.org/Jetson/Installing_CUDA	)

### **Steps to install and run YOLO**

1.  Clone the GitHub repository for yolo network from [Darknet_ROS](https://github.com/leggedrobotics/darknet_ros )
2.  The software package needs two dependencies which are
    * [OpenCV](https://opencv.org/) (computer vision library),
    * [boost](http://www.boost.org/) (c++ library)
3.	Once these are installed, install the files under darknet_ros by building the samples. 
4.	The configuration file for the entire software is present under darknet_ros/config/ros.yaml. make sure that the camera_reading: section is pointing to the camera node that is used for the machine

5.	Run the YOLO network using the command 
    `roslaunch darknet_ros darknet_ros.launch`

This should generate a camera window which can generate bounding boxes around objects in front of the camera and make a prediction associated with a probability of what the objects can be. For the purposes of this projects, detection of a stop sign was demonstrated (picture below)

[Stop Sign Detection](https://ibb.co/7gXxPTf)

***







***

***
> > 