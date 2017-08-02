# Human Demonstration

We use the tactile glove from [https://github.com/xiaozhuchacha/VCLATactileGlove](https://github.com/xiaozhuchacha/VCLATactileGlove) to collect human demonstrations, and segment the data using the guide in the rosbag Annotations page.

The data is dumped to a CSV for processing using `transition_srv`

# Robot Execution

1. Use the `force_torque_writer` to write the force-torque sensor readings and current action to a csv file
```
rosrun force_torque_writer force_torque_writer
```

This data will be used by `transition_srv` to train the bottom-up transiton model.