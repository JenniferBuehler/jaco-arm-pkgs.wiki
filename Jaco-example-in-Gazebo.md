Here is how to get started using the Jaco arm with Gazebo.

The package [jaco_on_table][jaco_on_table] provides an example set-up with the 
Kinova Jaco arm on a table which you may use for testing all the packages.

The following instructions just cover the basics in form of a tutorial.
Please refer to the [jaco_arm wiki page][jaco_arm_wiki] which references
documentation to all packages involved.

## Loading up the basic arm

You can bring up the robot *without* joint controllers first. This just
spawns the robot into Gazebo, and the arm should collapse as it is not controlled:

`` roslaunch jaco_on_table jaco_on_table_gazebo.launch`` 

[[https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/images/JacoGazeboCollapsed.png|Gazebo]]

Please also refer to the [general wiki for jaco_arm][jaco_arm_wiki] for more options to
launch gazebo and the arm without joint controllers, which can be useful for
test purposes.

## Loading the model with joint controllers

There are currently two options to control the joints of the example Kinova Jaco arm:

1. Using the [gazebo_joint_control][gazebo_joint_control_wiki] controllers (see also package [jaco_gazebo][jaco_gazebo_wiki] for more details).
2. Using [gazebo_ros_control][gazebo_ros_control] hardware interfaces.

There are some limitations for using [ros_control][ros_control] (option 2) at the moment,
therefore this wiki page will focus on option 1. If you would like to learn more about the limited support
of [ros_control][ros_control] and would like to try it out, please refer to the wiki page about [Jaco and ros_control][JacoROSControl].

You can use the following launch file to bring up the example jaco on a table (using option 1):

``roslaunch jaco_on_table jaco_on_table_gazebo_controlled.launch``

This will load up the jaco robot on the table in its home position. It should maintain
the home position and not collapse.

[[https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/images/JacoGazeboHome.png|Gazebo]]


### Control the joints

The following is going to describe how to use different
methods to control the joints.
Please refer to the [jaco_gazebo wiki page][jaco_gazebo_wiki] for details on how
to adjust the control parameters (e.g. PID values) for all control methods described
in the following.

**Using joint_state_publisher**

You can load up a [joint_state_publisher][joint_state_publisher] GUI which you can use
to control the individual joints if you specify the additional argument *load_joint_state_publisher*:

``roslaunch jaco_on_table jaco_on_table_gazebo_controlled.launch load_joint_state_publisher:=true``

Note that on melodic and higher this will require the `joint_state_publisher_gui` installed, `sudo apt install ros-<distro>-joint-state-publisher-gui`.

The robot will move from the "home" position into 0 angles position, because that is the 
default in [joint_state_publisher][joint_state_publisher]. You can now use the GUI to change
the angles.

[[https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/images/JacoGazeboJSP.png|Gazebo]]


**Control with joint velocity**

If you would like to control the jaco arm with joint velocity commands instead, you *cannot*
use [joint_state_publisher][joint_state_publisher], because it sends sensor_msgs/JointState messages with
positions, not velocities.

To control the arm with velocity commands (note: *load_joint_state_publisher* argument defaults to false):

``roslaunch jaco_on_table jaco_on_table_gazebo_controlled.launch``

The arm will load up in "home" position and should maintain it. The maintenance of the 
current pose is achieved by a mix of position and velocity controllers. See also 
[the discussion here][VelocityPositionControllers].
   
You can now send a sensor_msgs/JointState message to the topic */jaco/joint_control* in which
you specify the velocities of the joints. There is a simple example ROS node which does that for you:

``rosrun jaco_gazebo test_set_joint_state_publisher_vel <joint-number> <velocity>``

This will send a sensor_msgs/JointState message to set the *velocity*
of *joint-number* i, **i=[0..8]**, and hold this velocity for 5 seconds.
Joint numbers for the Jaco arm are [0..5] for the arm joints and [6..8] for the finger joints.

For example, run

``rosrun jaco_gazebo test_set_joint_state_publisher_vel 0 1``

to make the arm rotate around its first joint a 1 rad/s.

*Notes*    
*   With velocity controllers, it is important to specify a target *position* in the
    sensor_msgs/JointState message for *all* joints which are set to zero velocity,
    or for which no velocity value is specified at all.
    You can find an explanation for this [on this wiki page][VelocityPositionControllers].
    The example test program *test_set_joint_state_publisher_vel* used above does this
    for you.

*   A gazebo *model* plugin needs to be loaded which takes care of the joint control.
    Gazebo "model plugins" have to be loaded from within the URDF. This tutorial uses 
    [gzplugin_joint_control.urdf.xacro][gzplugin_joint_control.urdf.xacro]
    which is loaded by [jaco_on_table_gazebo_controlled.launch][jaco_on_table_gazebo_controlled.launch].


**Executing a joint trajectory**

The package [jaco_gazebo][jaco_gazebo]
offers a ROS action server which provides joint trajectory execution of
a [control_msgs/FollowJointTrajectoryAction][FollowJointTrajectoryAction].
It uses the implementation in packages [gazebo_joint_control][gazebo_joint_control_wiki].

Lauch the robot as before:

``roslaunch jaco_on_table jaco_on_table_gazebo_controlled.launch``

You can now reach the action server on the topic */jaco/joint_trajectory_action/*.
You may either send your own JointTrajectory, or use *RViz* to generate one, as described in
[the jaco MoveIt! tutorial][jaco_moveit_tutorial].

For more details about the trajectory execution, please also refer to the [wiki page for jaco_gazebo][jaco_gazebo_wiki].

## Executing a hand-crafted grasp

You can test the grasping ability in a hand-crafted grasp scenario. Try the difference with and without the [gazebo grasp plugin][gazebo-grasp-plugin].

A cube is spawned at a fixed predefined position. Then, the arm moves to a pre-defined state to grasp the cube.
There is no motion planner, so there will be no smooth trajectory execution,
and it will only work for the exact cube pose used in this tutorial. This is only intended as a demonstration and test.

### Step 1. Start up Jaco arm

``roslaunch jaco_on_table jaco_on_table_gazebo_controlled.launch load_grasp_fix:=true``

(or set `load_grasp_fix:=false` to not use the grasp plugin)

### Step 2. Spawn the cube and move the arm

The arm will move to the pre-defined state in two steps: First, it will move in pre-grasp state,
then it will move to to the grasp state, but without doing the grasp yet. The two steps are
required because there is no real motion planning, and not using the pre-grasp state would make it
sweep the cube off the table.

``roslaunch jaco_on_table spawn_and_reach_cube.launch``

*Or do the spawning and moving separately:*
```
rosrun gazebo_test_tools cube_spawner cube1 0.2 0 0.76 robot_base
rosrun jaco_on_table set_arm_to_cube
```
### Step 3. Grasp the cube

Now, you can grasp the cube. If you are using the Gazebo grasp plugin, a message that the
cube has been attached should be printed in the terminal where you launched Gazebo.

``rosrun jaco_on_table grasp_cube``

### Step 4. "Home" the arm

Move the arm back to the home pose. It will lift the cube (at least when the grasp plugin is used):

``rosrun jaco_on_table set_arm_to_cube --home --no-fingers``

The last argument is required so the arm moves into the "Home" position but leaves the finger
joints as they are now (to keep hold of the cube).

### Step 5. Release the cube

Now, you may release the cube again and observe how it falls down.

``rosrun jaco_on_table grasp_cube --ungrasp``

If you are using the Gazebo grasp plugin, a notice should be printed that the object was detached.

## Where to next?

Learn how to execute a joint trajectory using MoveIt! with the *RViz* plugin in
[this tutorial][jaco_moveit_tutorial].

There are also a more advanced grasping tutorial in [grasp-execution-pkgs][simple-grasp-tutorial-exeuction-pkgs].


## Referenced wiki pages

* [Using ros_control with Jaco][JacoROSControl]
* The [jaco_arm wiki page][jaco_arm_wiki] for more details.
    * The [jaco_on_table package][jaco_on_table]
    * The [jaco_gazebo package][jaco_gazebo]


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
[jaco_joints]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_joints
[VelocityPositionControllers]:  https://github.com/JenniferBuehler/joint-control-pkgs/wiki/Controlling-joints-with-velocity-commands
[JacoROSControl]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Using-gazebo_ros_control-for-the-Jaco-arm
[joint_state_publisher]: http://wiki.ros.org/joint_state_publisher
[jaco_gazebo]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_arm/jaco_gazebo
[jaco_on_table]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_tutorial/jaco_on_table
[FollowJointTrajectoryAction]: http://docs.ros.org/hydro/api/control_msgs/html/action/FollowJointTrajectory.html
[JacoMoveItTutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Testing-Jaco-with-MoveIt
[jaco_arm_wiki]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Kinvoa-Jaco-arm-example
[jaco_gazebo_wiki]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Gazebo-plugins-for-controlling-the-joints
[JacoTrajectoryActionServer]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_joints/include/jaco_joints/JacoTrajectoryActionServer.h
[gazebo_joint_control_wiki]: https://github.com/JenniferBuehler/joint-control-pkgs/wiki/gazebo_joint_control
[joint_trajectory_execution_wiki]: https://github.com/JenniferBuehler/joint-control-pkgs/wiki/joint_trajectory_execution
[jaco_moveit_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Testing-Jaco-with-MoveIt
[gazebo-grasp-plugin]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/The-Gazebo-grasp-fix-plugin
[simple-grasp-tutorial-exeuction-pkgs]: https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/Grasping-with-Jaco-in-Gazebo