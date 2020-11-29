# Simulate in ROS

Three main points are important in order to simulate with ros-bags  
1. Record all relavent topics, including tf and clock. e.g.
```
rosbag record /clock /tf /tf_static ....
```

2. In Launch file set the **use_sim_time** parameter
```
  <!-- set simulation time -->
  <param name="/use_sim_time" type="bool" value="true" />
```
or before launch set parameter
```
rosparam set use_sim_time true
```

3) Play rosbag with clock flag
```
rosbag play --clock xxxxx.bag
```

# Extract images from bag
E.g. from topic /tello/camera/image_raw
```
rosrun image_view extract_images _sec_per_frame:=1.0 image:=/tello/camera/image_raw
```

# Filter single topics
E.g. without joint_states and without tf_static
```
rosbag filter 2020-11-06-one-plant-1.bag 2020-11-06-one-plant-1-no-static.bag "topic != '/tf_static' and topic != '/joint_states'"
```

# Republish uncompressed image topic
E.g.
```
rosrun image_view extract_images _sec_per_frame:=1.0 image:=/tello/camera/image_raw
```
