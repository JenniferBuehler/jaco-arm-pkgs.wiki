The package [jaco_arm][jaco_arm]
contains various components for the [Kinova][KinovaWebsite] Jaco arm.

The best place to get started quickly is the tutorials:

* [Using Jaco in Gazebo][jaco_gazebo_tutorial]
* [Using Jaco with MoveIt!][jaco_moveit_tutorial]

Both tutorials demonstrate the use of the example robot
[jaco_on_table][jaco_on_table].
Please refer to the [jaco_description wiki page][jaco_description_wiki]
for instructions on how to integrate this arm onto your robot,
and to the [jaco_moveit wiki page][jaco_moveit_wiki] for instructions on how to
set up your Jaco robot with MoveIt!.

*Notes about this package*

While there is an [official ROS Kinova package](https://github.com/Kinovarobotics/kinova-ros) for the Jaco arm,
I found it did not work as accurately when I was working on the real robot. However that was end of 2014,
so it may have changed, and I will investigate updates to the official package soon. Meanwhile, I created
this URDF model of the arm and added some controllers. You may of course also try to use the official Jaco package instead.

The jaco hand does look a bit wrong in the URDF, that is because I had to fix the model to fit better for the real arm, but I have not updated the meshes yet.
This is an update to come in near future. See also the [jaco_desciption wiki page][jaco_description_wiki].

*Acknowledgement*

The meshes for the arm were taken from the package by [Ian Craig][IanCraigBitbucket]

### Basic Jaco in Gazebo (without joint controllers)

You can load up the robot without joint controllers for test purposes, or as a starting point to
integrate your own controllers. Please refer to [the jaco_description wiki page][jaco_description_wiki]
for instructions on how to bring up the arm without controllers.

### Jaco in Gazebo (with joint controllers)

The base URDF file for the jaco arm (located in [jaco_description][jaco_description])
does *not* load the gazebo joint controllers.
For this, you have to include the gazebo tags which launch the plugins.

The package [jaco_gazebo][jaco_gazebo] includes an [example URDF][gzplugin_joint_control.urdf.xacro]
which loads the jaco arm *including* the model plugins.

Please refer to the [tutorial for Jaco and Gazebo][jaco_gazebo_tutorial] to learn how to
launch the Jaco in Gazebo using the controllers. More details about the controllers are also included
on [the jaco_gazebo wiki page][jaco_gazebo_wiki].


### Use with GraspIt

The repository [graspit-pkgs][graspit-pkgs] provides tools for GraspIt! and also includes an example with the Jaco arm:
Simple example graspit files which have been converted with [urdf2graspit][urdf2graspit]
can be found for the Kinova Jaco hand in the directory [jaco_graspit_sample][jaco_graspit_sample].


[GazeboForJointControl]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Gazebo-plugins-for-controlling-the-joints
[ros_control]: http://wiki.ros.org/ros_control
[gazebo_ros_control]: http://wiki.ros.org/gazebo_ros_control
[gzplugin_joint_control.urdf.xacro]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/urdf/gzplugin_joint_control.urdf.xacro
[jaco_gazebo_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Jaco-example-in-Gazebo
[jaco_gazebo_wiki]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Gazebo-plugins-for-controlling-the-joints
[jaco_gazebo]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_gazebo
[KinovaWebsite]: http://www.kinovarobotics.com
[jaco_description_wiki]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/The-Jaco-URDF-model
[jaco_description]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_description
[jaco_arm]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm
[jaco_moveit_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Testing-Jaco-with-MoveIt
[jaco_on_table]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_tutorial/jaco_on_table
[jaco_moveit_wiki]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Setup-Jaco-with-MoveIt
[IanCraigBitbucket]: https://bitbucket.org/ian-craig/jaco
[urdf2graspit]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/urdf2graspit
[jaco_graspit_sample]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/jaco_graspit_sample
[graspit-pkgs]: https://github.com/JenniferBuehler/graspit-pkgs
