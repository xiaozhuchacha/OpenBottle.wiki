This code is designed for Rethink Baxter dual arms robot. Before running the ROS packages for robot control, please read the following instructions.

## 1. Prerequisite:
We utilize MoveIt! interface to implement robot control. Please make sure you know how MoveIt! works.

## 2. If you have a rethink baxter robot:
Please git clone the following repos from Rethink
- baxter_interface: `https://github.com/RethinkRobotics/baxter_interface.git`
- baxter_tools: `https://github.com/RethinkRobotics/baxter_tools.git`
- baxter_common: `https://github.com/RethinkRobotics/baxter_common.git`


## 3. If you do not have a baxter:

## 4. What are in robot_control folder:
- `huroco_left/right_arm` are the packages that actually control the robot's arm.
- `huroco_grasping` is for grasping objects and Kinect calibration.  
- `action_manager` encodes all the possible atomic actions that the robot will execute as we describe in our paper.
- `baxter_moveit_config` is from Rethink, it maintains MoveIt! configuration of Baxter.

## 5.