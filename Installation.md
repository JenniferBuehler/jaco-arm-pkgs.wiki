The installation as follows was tested on Ubuntu 14.04 with ROS Indigo and Jade.

### Step 1. Install required system packages

Following system libraries are required if you would like to use the specified packages.

- gazebo (ubuntu package *libgazebo\*-dev*, using the version number for your ROS release)

For example, if you are on Ubuntu/Debian and ROS Jade, install them with:

``sudo apt-get install libgazebo5-dev``

### Step 2. Install required catkin packages

The following catkin packages are required:

- Standard ROS packages
- [eigen\_conversions](http://wiki.ros.org/eigen_conversions)
- [manipulation\_msgs](http://wiki.ros.org/manipulation_msgs), see also [this git repo](https://github.com/ros-interactive-manipulation/manipulation_msgs.git)
- [household_objects_database](http://wiki.ros.org/household_objects_database), see also [this git repo](https://github.com/ros-interactive-manipulation/household_objects_database)
- [household_objects_database_msgs](http://wiki.ros.org/household_objects_database_msgs), see also [this git repo](https://github.com/ros-interactive-manipulation/household_objects_database_msgs)
- [object_recognition_msgs](http://wiki.ros.org/object_recognition_msgs)
- [shape_tools](http://wiki.ros.org/shape_tools)
- [MoveIt!](http://moveit.ros.org/)
- [roslint](http://wiki.ros.org/roslint) (only while the packages are still in beta)
- My fork of [graspit](https://github.com/JenniferBuehler/graspit). This is my fork of the original graspit source. 
- This repository itself: [jaco-arm-pkgs](https://github.com/JenniferBuehler/jaco-arm-pkgs)


- [laser_filters](http://wiki.ros.org/laser_filters) [only for sensors_description needed by jaco_arm]
- [openni_launch](http://wiki.ros.org/openni_launch) [only for sensors_description needed by jaco_arm]
- [jaco_msgs][kinova_ros], the official Kinova jaco messages
- [control_msgs](http://wiki.ros.org/control_msgs) [for jaco_arm/jaco_gazebo]

**Install mandatory dependencies**

On Ubuntu/debian, you may install the ROS packages using the package manager

```
sudo apt-get install \
    ros-<distro>-eigen-conversions \
    ros-<distro>-household-objects-database \
    ros-<distro>-household-objects-database-msgs \
    ros-<distro>-manipulation-msgs \
    ros-<distro>-object-recognition-msgs \
    ros-<distro>-shape-tools \
    ros-<distro>-moveit-core \
    ros-<distro>-moveit-planners-ompl \
    ros-<distro>-moveit-fake-controller-manager \
    ros-<distro>-moveit-simple-controller-manager \
    ros-<distro>-roslint
```

**Install Jaco arm dependencies**

``sudo apt-get install ros-<distro>-control-msgs ros-<distro>-laser-filters ros-<distro>-openni-launch``


**Install jaco-arm-pkgs**

Add the git repository to your catkin workspace:

```
cd <your-catkin-ws>/src
git clone https://github.com/JenniferBuehler/jaco-arm-pkgs.git
```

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
