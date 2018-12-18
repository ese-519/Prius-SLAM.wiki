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

**Steps for installing each of the above prerequisites**
* 	**C++11 or C++0x Compiler**
	* Just compile with --std=c++11 or --std=c++0x flag by using the following instructions:
	**Make g++ a C++11 compiler**
	* Open terminal by pressing Ctrl+Alt+T
		 `sudo gedit ~/.bashrc`
	* Enter the following line at the last line of .bashrc
		`alias g++="g++ --std=c++0x"`
	* Save and close the file and close the terminal.
		`source ~/.bashrc`
* 	**Pangolin**
	* Downloading library
		```
		git clone https://github.com/stevenlovegrove/Pangolin.git
		sudo apt-get install libglew-dev
		sudo apt-get install cmake
		sudo apt-get install libpython2.7-dev 
		```
	* Building pangolin
		```
		git clone https://github.com/stevenlovegrove/Pangolin.git
		cd Pangolin
		mkdir build
		cd build
		cmake ..
		cmake --build .
		```
	*  For installing on any other platform other than Ubuntu, please follow instructions on the following website:  https://github.com/stevenlovegrove/Pangolin
* 	**OpenCV**
	* Atleast v2.4.3 is required. Building and installing OpenCV is quite complex and takes a lot of memory space and time to build. Please follow the steps in the link give one after the other patiently.
	* Install instructions for OpenCV 4.0 + Ubuntu 16.04 : [https://www.learnopencv.com/install-opencv-4-on-ubuntu-16-04/](https://www.learnopencv.com/install-opencv-4-on-ubuntu-16-04/)
* 	**Eigen 3**
	* Atleast 3.1 is required
		`sudo apt install libeigen3-dev`
•	**ROS (Robot Operating System)**
	* Although the name suggests that itís an OS, it can be termed as more of a middleware that helps in communication between different nodes. More details about ROS can be found on their website: www.ros.org
	* Note: For the purpose of ORB-SLAM 2, we need ROS Hydro or above. For Ubuntu 16.04, we used Kinetic
	* **Configuration**
		* Setup the computer to accept software packages from ros.
		```sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'```
		* Set up keys
		```sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116```
	* **Installation**
		```
		sudo apt-get update
		sudo apt-get install ros-kinetic-desktop
		```
		* Note that this will install only ROS, [rqt](http://wiki.ros.org/rqt), [rviz](http://wiki.ros.org/rviz), and robot-generic libraries which are required for the project. For installing other advance libraries, you can refer to installation instructions on: [http://wiki.ros.org/kinetic/Installation/Ubuntu](http://wiki.ros.org/kinetic/Installation/Ubuntu)

	* **Initialize rosdep**
		* Before you can use ROS, you will need to initialize rosdep. rosdep enables you to easily install system dependencies for source you want to compile and is required to run some core components in ROS.
		```
		sudo rosdep init
		rosdep update
		```

	* **Environment Setup**
		```
		echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
		source ~/.bashrc
		```
	* **Verify ROS**
		* To verify you have setup ROS correctly, just run ìroscoreî and see if it launches correctly.

The above steps will install all dependencies to build ORB-SLAM 2. Now the steps to build and run ORB-SLAM are straightforward:
### **Clone**
`git clone https://github.com/ese-519/Prius-SLAM.git ORB_SLAM2`

### **Building**
```
cd ORB_SLAM2
chmod +x build.sh
./build.sh
```
### **Adding ORBSLAM to PATH**

`export ROS_PACKAGE_PATH=${ROS_PACKAGE_PATH}:/home/nvidia/ORB_SLAM2`

Note:  In case there are any build errors, please refer to last section on troubleshooting
### **Camera**
**Installation**
`sudo apt-get install ros-kinetic-pointgrey-camera-driver`
 For other ROS versions, you can check this page: http://wiki.ros.org/pointgrey_camera_driver

**Calibration**
`rosrun camera_calibration cameracalibrator.py --size 8x6 --square 0.024 image:=/camera/image_raw camera:=/camera`
**Note:** 0.024 refers to the size of a square of a checker board of size 24 mm converted into meters


[Camera Calibration ](https://ibb.co/FXtz0Mz)

**Changes made to code to save and load map**
Although the github repo already contains the changes, we would still highlight some portions of the code which were added to save map file and then load it during the launching of ORBSLAM.
These changes can be found in 
>~/src/System.cc

*Save Map*
```C
void System::SaveMap(const string &filename)
{
    std::ofstream out(filename, std::ios_base::binary);
    if (!out)
    {
        cerr << "Cannot Write to Mapfile: " << mapfile << std::endl;
        exit(-1);
    }
    cout << "Saving Mapfile: " << mapfile << std::flush;
    boost::archive::binary_oarchive oa(out, boost::archive::no_header);
    oa << mpMap;
    oa << mpKeyFrameDatabase;
    cout << " ...done" << std::endl;
    out.close();
}
```
*Load Map*
```C
bool System::LoadMap(const string &filename)
{
    std::ifstream in(filename, std::ios_base::binary);
    if (!in)
    {
        cerr << "Cannot Open Mapfile: " << mapfile << " , You need create it first!" << std::endl;
        return false;
    }
    cout << "Loading Mapfile: " << mapfile << std::flush;
    boost::archive::binary_iarchive ia(in, boost::archive::no_header);
    ia >> mpMap;
    ia >> mpKeyFrameDatabase;
    mpKeyFrameDatabase->SetORBvocabulary(mpVocabulary);
    cout << " ...done" << std::endl;
    cout << "Map Reconstructing" << flush;
    vector<ORB_SLAM2::KeyFrame*> vpKFS = mpMap->GetAllKeyFrames();
    unsigned long mnFrameId = 0;
    for (auto it:vpKFS) {
        it->SetORBvocabulary(mpVocabulary);
        it->ComputeBoW();
        if (it->mnFrameId > mnFrameId)
            mnFrameId = it->mnFrameId;
    }
    Frame::nNextId = mnFrameId;
    cout << " ...done" << endl;
    in.close();
    return true;
}
```
 
We enable this feature in ~/inlcude/System.h

```C
// Initialize the SLAM system. It launches the Local Mapping, Loop Closing and Viewer threads.
System(const string &strVocFile, const string &strSettingsFile, const eSensor sensor, 
const bool bUseViewer = true, bool is_save_map_=true);

```



## **Running ORBSLAM**
Before starting the main program to launch tracking there are few prerequisite steps:
1. 	Roscore: Main master communicating with the nodes of camera and ORBSLAM. Start “roscore” on one terminal
2. Set up Camera node: A ROS node for the camera will be the interface for the main program to access image 
        frames from the camera. For the purposes of this project, a point grey camera was used and it was setup using the command 
     `   rosrun camera1394 camera1394_node _guid:=00b09d0100e62a67  _video_mode:=640x480_mono8 _isopeed:=400 _frame_rate:=30`


   where,
   _guid is the serial id of camera connected. This camera serial number can be obtained from the datasheet. 
  
   The detailed procedure to connect the camera and start a camera node can be seen in the link below\
   [Connecting to Camera 1394](http://wiki.ros.org/camera1394/Tutorials/ConnectingToIEEE1394Camera) 

   The above command sets up a node with the topic `/camera/image_raw` which is where ORBSLAM software looks for 
   getting the input images
3. After the master (roscore) and camera node have been setup, the path to the ORBSLAM directory on the local host 
   has to be added to the ROS_PACKAGE_PATH environment variable. For eg

   `export ROS_PACKAGE_PATH=${ROS_PACKAGE_PATH}:/home/nvidia/ORB_SLAM2`
4. Once the environment variable is set, navigate to the directory holding the contents of ORBSLAM and start 
   ORBSLAM using the command\ 
   `rosrun ORB_SLAM2 Mono Vocabulary/ORBvoc.txt Examples/Monocular/TUM1.yaml`
    
    The arguments in the command line are as follows:
    * Mono – specifies that a monocular camera is connected
    * Vocabulary/ORBvoc.txt – points to the vocabulary file to be used. The above mentioned above is the default 
      path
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

## Building and localizing in Indoor Environment
  For demonstration, part of an indoor room was mapped, and the localization mode was tested. The software was successfully able to build a map in SLAM mode and localize in the indoor room. The published frames were captured on /orb/pose_unscaled as a /tf message which had a x,y,z coordinates as well as the orientation of the camera in the form of a quaternion. 
A demo video of the same can be seen here

   [SLAM in an Indoor room](https://youtu.be/CVrEuBaEnfE )


## **Building and localizing in a Toyota Prius Car**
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


## **Troubleshooting**
1. Build issues with ORBSLAM:
	* C++ compiler error:
		* close as many chrome tabs you can
		* In ~/build.sh, use `make -j1` instead of `make -j`. 
		This is because using `make -j` flag makes it use all the cores it can. But since we have limited resources, the parallel build fails due to unavailability of resources. Using `make -j1` will make the build slower but it will go through eventually.

	* ``` /usr/lib/aarch64-linux-gnu/libboost_system.so: error adding symbols: DSO missing from command line```
		* In ORB_SLAM2/Examples/ROS/ORB_SLAM2/CMakeList.txt
			It should have -lboost_system flag set:
			```C
			set(LIBS
			${OpenCV_LIBS}
			${EIGEN3_LIBS}
			${Pangolin_LIBRARIES}
			${PROJECT_SOURCE_DIR}/../../../Thirdparty/DBoW2/lib/libDBoW2.so
			${PROJECT_SOURCE_DIR}/../../../Thirdparty/g2o/lib/libg2o.so
			${PROJECT_SOURCE_DIR}/../../../lib/libORB_SLAM2.so
			-lboost_system
			)
			```
2. Import errors for pure_pursuit
		Use the following command to import the required packages. Using **python2.7 -m pip** we make sure the packages do not install in the latest python installed but only go the desired python library.

     ``` python 
     python2.7 -m pip install SomePackage # specifically Python 2.7
     ```
     Where SomePackage is
     * Recordclass
     * Skimage


