There are currently two options to control the joints of the example [Kinova Jaco arm][KinovaJaco]:

1. Using the locally implemented controllers of package [gazebo_joint_control][gazebo_joint_control_wiki]. This is described on this wiki page.
2. Using [gazebo_ros_control][gazebo_ros_control] hardware interfaces, [described on this wiki][JacoROSControl].

There are some limitations for using [ros_control][ros_control] (option 2) at the moment.
If you would like to learn more about the limited support
of [ros_control][ros_control] and would like to try it out, please refer to [the ROS control wiki][JacoROSControl].

See also the documentation on [gazebo_joint_control][gazebo_joint_control_wiki] for more details
about the local implementation.

Please also check out the [tutorial for Jaco in Gazebo][jaco_gazebo_tutorial] which guides you 
through using the example setup [jaco_on_table][jaco_on_table] with Gazebo and joint controllers.

### Adjusting parameters

The joint controller will use PID controllers for which you can specify the
PID values in a yaml configuration file.
An example for the jaco robot is provided in [config/JacoControlLocalImpl.yaml][JacoControlLocalConfig]:

``rosed jaco_gazebo JacoControlLocalImpl.yaml``

This YAML file will be loaded onto the parameter server by the example launch file
[jaco_on_table_gazebo_controlled.launch][jaco_on_table_gazebo_controlled.launch].

When loading velocity controllers, other PID values are used than when
using position controllers. You can adjust values for *both* position *and* velocity
controllers in the YAML file.

The [jaco_on_table_gazebo_controlled.launch][jaco_on_table_gazebo_controlled.launch] file can also be used as a template to
load your own robot with the Jaco arm.
In this launch file you can also change the configuration YAML file to be loaded:

``rosed jaco_on_table jaco_on_table_gazebo_controlled.launch``

### Joint trajectory execution

The package [joint_trajectory_execution][joint_trajectory_execution_wiki]
offers a ROS action server which provides joint trajectory execution of
a [control_msgs/FollowJointTrajectoryAction][FollowJointTrajectoryAction].

The Jaco tutorial files use this implementation to execute joint trajectories.
Use this launch file to start up the Jaco on the table along with the trajectory
action server:

``roslaunch jaco_on_table jaco_on_table_gazebo_controlled.launch``

You can now reach the action server on the topic */jaco/joint_trajectory_action/*.
You may either send your own JointTrajectory, or use *RViz* to generate one, as described in
[the jaco MoveIt! tutorial][jaco_moveit_tutorial].

*Important*    
While you use trajectory execution, you **cannot** use the argument ``load_joint_state_publisher:=true``.
Because if you do, you will have two "competing" controllers: one that tries to set the positions to
the angles as set in the GUI, the other which tries to execute a trajectory.

*Note*    
Trajectory execution will not work if ``load_ros_controllers:=true``,
because the default gazebo ROS controller can load only either position *or* velocity controllers.


**Adjusting trajectory execution parameters**

The following .yaml file is loaded onto the ROS parameter server
by the launch file [jaco_on_table_gazebo_controlled.launch][jaco_on_table_gazebo_controlled.launch].

``rosed jaco_gazebo JointTrajectoryParams.yaml``    

You may use this file as template, or adjust values directly.
More about the paramterers can be found on the [joint_trajectory_execution wiki][joint_trajectory_execution_wiki]

This example launch file provides the option to enable or disable velocity controllers: 

``rosed jaco_on_table jaco_on_table_gazebo_controlled.launch``

### Referenced wiki pages

* [Tutorial for Jaco in Gazebo][jaco_gazebo_tutorial]
* [Tutorial for Jaco with MoveIt][jaco_moveit_tutorial]
* [Position controllers in addition to velocity controllers][VelocityPositionControllers]
* [Using ros_control with Jaco][JacoROSControl]
* [gazebo_joint_control][gazebo_joint_control_wiki]
* [joint_trajectory_execution][joint_trajectory_execution_wiki]

[JacoControlConfig]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/config/JacoControl.yaml
[JacoControlLocalConfig]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/config/JacoControlLocalImpl.yaml
[gzplugin_joint_control.urdf.xacro]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/urdf/gzplugin_joint_control.urdf.xacro 
[gzplugin_ros_control.urdf.xacro]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/urdf/gzplugin_ros_control.urdf.xacro 
[ros_control]: http://wiki.ros.org/ros_control
[gazebo_ros_control]: http://wiki.ros.org/gazebo_ros_control
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
[jaco_on_table_gazebo.launch]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_tutorial/jaco_on_table/launch/jaco_on_table_gazebo.launch
[jaco_on_table_gazebo_controlled.launch]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_tutorial/jaco_on_table/launch/jaco_on_table_gazebo_controlled.launch
[JacoGazeboJointControl]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/include/jaco_gazebo/JacoGazeboJointControl.h
[JacoGazeboJointControlLocalImpl]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/include/jaco_gazebo/JacoGazeboJointControlLocalImpl.h
[config/JointTrajectoryParams.yaml]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_gazebo/config/JointTrajectoryParams.yaml
[GazeboROSTutorial]: http://gazebosim.org/tutorials?tut=ros_control.
[KinovaJaco]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Kinvoa-Jaco-arm-example
[jaco_joints]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_joints
[VelocityPositionControllers]:  https://github.com/JenniferBuehler/joint-control-pkgs/wiki/Controlling-joints-with-velocity-commands 
[JacoROSControl]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Using-gazebo_ros_control-for-the-Jaco-arm
[joint_state_publisher]: http://wiki.ros.org/joint_state_publisher
[jaco_gazebo]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_gazebo
[jaco_on_table]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_tutorial/jaco_on_table
[FollowJointTrajectoryAction]: http://docs.ros.org/hydro/api/control_msgs/html/action/FollowJointTrajectory.html
[jaco_moveit_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Testing-Jaco-with-MoveIt
[jaco_gazebo_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Jaco-example-in-Gazebo
[JacoTrajectoryActionServer]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_joints/include/jaco_joints/JacoTrajectoryActionServer.h
[arm_components_name_manager_wiki]: https://github.com/JenniferBuehler/convenience-pkgs/wiki/Arm-components-name-manager
[gazebo_joint_control_wiki]: https://github.com/JenniferBuehler/joint-control-pkgs/wiki/gazebo_joint_control
[joint_trajectory_execution_wiki]: https://github.com/JenniferBuehler/joint-control-pkgs/wiki/joint_trajectory_execution
[jaco_moveit_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Testing-Jaco-with-MoveIt
