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

