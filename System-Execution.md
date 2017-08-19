# Launch

To run the system, first start your robot platform. Next, launch one of the following:

* If you are running the full action sequence sampler (top-down only), run the `sentence_srv` node:
```
roslaunch sentence_srv sentence_srv_node.launch
```

This node provides an entire sentence sampled from the AOG.

* If you are running the haptic feedback transition model (bottom-up only), run the `transition_srv` node:
```
rosrun transition_srv transition_model_srv.launch
```

This node provides actions based on the haptic feedback from the robot.

* If you are running the top-down and bottom-up process, run `transition_srv` and `action_earley_srv` nodes:
```
rosrun transition_srv transition_model_srv.launch
rosrun action_earley_srv action_earley_srv_node.launch
```

The `transition_model_srv` node provides actions based on the haptic feedback from the robot. The `action_earley_src_node` node provides a single action sampled from the AOG using the Earley parser.

Next, launch the `task_manager`:
```
roslaunch task_manager task_manager.launch
```

# Execution

The system is managed through service calls. Specifically, you must tell the `task_manager` which bottle you are opening, so the grasping planner looks for the correct pose from SimTrack:
```
rosservice call /task_manager/grammar_action "bottle_type: 'bottle64'"
```
The system will begin planning and executing actions. Stop the `task_manager` to exit.