This code is designed for Rethink Baxter dual arms robot but it should work for robots that are satisfied the following **Prerequisite**. Before running the ROS packages for robot control, please read the following instructions.

## 1. Prerequisite:
We utilize ROS MoveIt! motion planning interface to implement robot control. Please make sure you know how MoveIt! works and your robot is supported by MoveIt!. If your robot is capable for running MoveIt!, you can move on.

## 2. If you have a rethink baxter robot:
Please git clone the following repos from Rethink
- baxter_interface: `https://github.com/RethinkRobotics/baxter_interface.git`.
- baxter_tools: `https://github.com/RethinkRobotics/baxter_tools.git`.
- baxter_common: `https://github.com/RethinkRobotics/baxter_common.git`.


## 3. If you do not have a baxter:
Please look for instructions of hooking up MoveIt! with your robot.

## 4. What are in robot_control folder:
- `huroco_left/right_arm` are the packages that actually control the robot's arm.
- `huroco_grasping` is for grasping objects and Kinect calibration.  
- `action_manager` encodes all the possible atomic actions that the robot will execute as we describe in our paper.
- `baxter_moveit_config` is from Rethink, it maintains MoveIt! configuration of Baxter.

## 5. Before running control packages:
`huroco_grasping` package is using our own camera calibration. You can modify launch file `kinectlink_base.launch` in this package to change the configuration.

## 6. Launch the control packages:
- `cd` to your catkin workspace.
- Run `rosrun baxter_tools tuck_arms.py -u` to untuck the arms.
- Run `rosrun baxter_interface joint_trajectory_action_server.py` to activate action_lib interface of Baxter.
- Run `roslaunch huroco_left_arm reftServer.launch` and `roslaunch huroco_right_arm rightServer.launch` to launch motion planning modules for Baxter's arms.
- Run `roslaunch huroco_grasping grasping.launch` to launch grasping functions.
- Run `roslaunch action_manager action.launch` to run action manager.
