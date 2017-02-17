
To annotate individual examples (assuming they have been segmented with huroco_data_processing bag_splitter.launch), run the following procedure

0) Update huroco_data_processing/config your_task_actions.yaml with the appropiate action_list you wish to segment.
1) launch roscore, rosparam set use_sim_time true
2) rviz, load config jan_9_2016.rviz from huroco_demos/rviz
3) roslaunch huroco_demos jan9_2016/bottle69_meshes.launch
4) roslaunch tac_glove_markers display.launch
5) rosbag play --rate=0.1 --pause --clock bag_file.bag
6) roslaunch huroco_data_processing manual_bag_segmenter.launch trial_name:=output_file_name output_dir:=output_dir 
