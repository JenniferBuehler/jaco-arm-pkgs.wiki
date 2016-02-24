The installation as follows was tested on Ubuntu 14.04 with ROS Indigo and Jade.

### Step 1. Install required system packages

Following system libraries are required if you would like to use the specified packages.

- gazebo (ubuntu package *libgazebo{version}-dev*, using the version number for your ROS release)

For example, if you are on Ubuntu/Debian and ROS Jade, install them with:

``sudo apt-get install libgazebo5-dev``

### Step 2. Install required catkin packages

The following catkin packages are required:

- Standard ROS packages incl. xacro and urdf
- [gazebo_ros][gazebo_ros]
- [gazebo_ros_control][gazebo_ros_control]
- [MoveIt!](http://moveit.ros.org/)
- [roslint](http://wiki.ros.org/roslint) (only while the packages are still in beta)
- This repository itself: [jaco-arm-pkgs](https://github.com/JenniferBuehler/jaco-arm-pkgs)

**TODO** do we need this?

- [control_msgs](http://wiki.ros.org/control_msgs) [for jaco_arm/jaco_gazebo]

**TODO** for common_sensors_description:

You *can*, but do not have to, install the common_sensors package. This is needed
if you load up the Jaco (model on the table) with sensors in the tutorials.

- [shape_tools](http://wiki.ros.org/shape_tools)
- [laser_filters](http://wiki.ros.org/laser_filters) [only for sensors_description needed by jaco_arm]
- [openni_launch](http://wiki.ros.org/openni_launch) [only for sensors_description needed by jaco_arm]
- [common_sensors](https://github.com/JenniferBuehler/common-sensors)


**Install mandatory dependencies**

On Ubuntu/debian, you may install the ROS packages using the package manager

```
sudo apt-get install \
    ros-<distro>-moveit-core \
    ros-<distro>-moveit-planners-ompl \
    ros-<distro>-moveit-fake-controller-manager \
    ros-<distro>-moveit-simple-controller-manager \
    ros-<distro>-roslint
```
    
**TODO** do we need this?

ros-<distro>-control-msgs \
   
And if you decide to install the common_sensors package: 

```
sudo apt-get install \
    ros-<distro>-shape-tools \
    ros-<distro>-laser-filters \
    ros-<distro>-openni-launch
```

**Install jaco-arm-pkgs (and common-sensors)**

Add the git repository to your catkin workspace:

```
cd <your-catkin-ws>/src
git clone https://github.com/JenniferBuehler/jaco-arm-pkgs.git
```

And if you also want to install the common_sensors package, additionally:
``git clone https://github.com/JenniferBuehler/common-sensors.git``


*Hint*: Alternatively to cloning the repositry directly into the catkin source folder, you
may also clone the repositories elsewhere and then create a softlink to the main folders
in your catkin source directory:    
``ln -s <path to jaco-arm-pkgs>`` 


**Compile**
 
To compile, you can now use catkin\_make as usual:

```
cd ..
catkin_make
```


### Step 3 [Optional]. Generate doxygen documentation

You can generate doxygen documentation for the following packages:

```
catkin_make jaco_joints_doc
catkin_make jaco_gazebo_doc
```

the documentation will be generated in the directories:

``<your-catkin-ws>/build/jaco-arm-pkgs/<package-name>/docs/html/``

When installing the packages with *catkin_make install*,
the documentation will install into the CATKIN_PACKAGE_SHARE_DESTINATION/doc destination.


[ros_control]: http://wiki.ros.org/ros_control
[gazebo_ros_control]: http://wiki.ros.org/gazebo_ros_control
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
[KinovaJaco]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Kinvoa-Jaco-arm-example
[jaco_joints]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_joints
[jaco_gazebo]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_gazebo
[kinova_ros]: https://github.com/Kinovarobotics/kinova-ros
