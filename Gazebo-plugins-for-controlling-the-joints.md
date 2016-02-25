There are currently two options to control the joints of the example [Kinova Jaco arm][KinovaJaco]:

1. Using the locally implemented controllers, described on this wiki page.
2. Using [gazebo_ros_control][gazebo_ros_control] hardware interfaces, [described here][JacoROSControl].

There are some limitations for using [ros_control][ros_control] (option 2) at the moment.
If you would like to learn more about the limited support
of [ros_control][ros_control] and would like to try it out, please refer to [this wiki page][JacoROSControl].
The section "Why this local implementation?" below also details on this subject.

The local implementation (option 1) provides a controller which

- acts as position *and* velocity controller, and
- provides the option to control the joints with *velocities* (gazebo::Joint::SetVelocity())
    instead of applying forces (gazebo::Joint::SetForce()).

The local implementation can be found in the package [jaco_gazebo][jaco_gazebo].

Please also check out the [tutorial for Jaco in Gazebo][jaco_gazebo_tutorial] which guides you 
through using the example setup [jaco_on_table][jaco_on_table] with Gazebo and joint controllers.

*Note about Gazebo plugin*

Ensure that the following gazebo plugins are loaded with the model in the URDF:

```xml
    <gazebo>
        <plugin name="gzplugin_joint_control" filename="libjaco_gazebo_joint_control.so"/>
        <plugin name="gzplugin_joint_state_client" filename="libjaco_gazebo_joint_state_client.so"/>
        <plugin name="gzplugin_joint_state_publisher" filename="libjaco_gazebo_joint_state_publisher.so"/>
    </gazebo>
```
The example setup for [jaco_on_table][jaco_on_table] used in the tutorial already includes this.

### Adjusting parameters

The joint controller will use PID controllers for which you can specify the
PID values in a yaml configuration file.
A template is provided in [config/JacoControlLocalImpl.yaml][JacoControlLocalConfig]:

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

The package [jaco_gazebo][jaco_gazebo] along with [jaco_joints][jaco_joints]
offers a ROS action server which provides joint trajectory execution of
a [control_msgs/FollowJointTrajectoryAction][FollowJointTrajectoryAction].

The trajectories are executed by a controller which adjusts joint velocities on-line
according on how accurate the execution is happening. Please also refer to the documentation
of class [jaco\_arm/jaco\_joints/JacoTrajectoryActionServer][JacoTrajectoryActionServer] for details about this controller.

*Info:* The main implementation for this is included in the package
[jaco_joints][jaco_joints] which provides a general trajectory execution interface for the Jaco arm.


**Prerequisite**

In order to be able to execute a joint trajectory, you need to additionally
add the plugin *jaco_gazebo_joint_trajectory_server*:

```xml
    <gazebo>
        <plugin name="gzplugin_joint_control" filename="libjaco_gazebo_joint_control.so"/>
        <plugin name="gzplugin_joint_state_client" filename="libjaco_gazebo_joint_state_client.so"/>
        <plugin name="gzplugin_joint_state_publisher" filename="libjaco_gazebo_joint_state_publisher.so"/>
        <plugin name="gzplugin_joint_trajectory_server" filename="libjaco_gazebo_joint_trajectory_server.so"/>
    </gazebo>
```

Please refer to the [tutorial for Jaco in Gazebo][jaco_gazebo_tutorial] for more details.
The example set-up in **this tutorial already loads the required Gazebo plugins**.

**Adjusting trajectory execution parameters**

Take a look at existing joint trajectory execution parameters in the yaml configuration file:

``rosed jaco_gazebo JointTrajectoryParams.yaml``    
    
This yaml file is loaded onto the parameter server by the example
[jaco_on_table_gazebo_controlled.launch][jaco_on_table_gazebo_controlled.launch].

The trajectory execution works most accurately if the robot is controlled by velocity controllers (i.e. sending
velocity commands to the joints). The implementation in this package includes a gazebo plugin that
controls the joints accordingly. This example launch file provides the option to enable or disable
velocity controllers: 

``rosed jaco_on_table jaco_on_table_gazebo_controlled.launch``

The trajectory can also be executed with position controllers *instead* of velocity controllers. 
 To use position controllers, set *use_angle_poses: true* and *use_online_control: false* in the YAML file:

``rosed jaco_gazebo JointTrajectoryParams.yaml``    



### Why this local implementation?

The local controller implementation tries to address a current limitation of the [gazebo_ros_control][gazebo_ros_control]
*DefaultRobotHWSim* implementation, which does not allow the simultaneous use of both
position and velocity PID controllers.
However to effectively use velocity controllers, also position controllers are required. More
details about why this is required are explained [on this wiki page][VelocityPositionControllers].

Meanwhile, the locally implemented controllers may help to work around those issues.


### More documentation in the API

There is more documentation spread throughout the API documentation. Go to
your catkin workspace and use cmake to generate it with doxygen.

```
cd <your_catkin_ws>
catkin_make jaco_gazebo_doc
catkin_make jaco_joints_doc
```

The API will be generated in ``<your_catkin_ws>/build/jaco-arm-pkgs/jaco_arm/jaco_gazebo/docs/html``.

To learn more about this local implementation, a good starting point is
the documentation of the class [JacoGazeboJointControl][JacoGazeboJointControl] and 
in particular the implementation [JacoGazeboJointControlLocalImpl][JacoGazeboJointControlLocalImpl].


### Referenced wiki pages

* [Tutorial for Jaco in Gazebo][jaco_gazebo_tutorial]
* [Position controllers in addition to velocity controllers][VelocityPositionControllers]
* [Using ros_control with Jaco][JacoROSControl]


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
[VelocityPositionControllers]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Controlling-joints-with-velocity-commands
[JacoROSControl]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Using-gazebo_ros_control-for-the-Jaco-arm
[joint_state_publisher]: http://wiki.ros.org/joint_state_publisher
[jaco_gazebo]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_gazebo
[jaco_on_table]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_tutorial/jaco_on_table
[FollowJointTrajectoryAction]: http://docs.ros.org/hydro/api/control_msgs/html/action/FollowJointTrajectory.html
[jaco_moveit_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Testing-Jaco-with-MoveIt
[jaco_gazebo_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Jaco-example-in-Gazebo
[JacoTrajectoryActionServer]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_joints/include/jaco_joints/JacoTrajectoryActionServer.h
