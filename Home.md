# Introduction

This repository contains a C++ library and also a ROS package to communicate with SOSCO's WMR robot,
# Installation

In order to compile and install the C++ library, go to the repository path (from terminal) and enter the following commands:

```
cd WMR
qmake
make
sudo make install
```
You can compile the ROS package (wmr_ros) by just copying the downloaded wmr_ros directory to your catkin workspace and do a `catkin_make`.

# Using WMR ROS Node
## Subscribed Topics
* cmd_vel ([geometry_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html))

## Published Topics
* odom ([nav_msgs/odometry](http://docs.ros.org/api/nav_msgs/html/msg/Odometry.html))
* ir ([sensor_msgs/PointCloud](http://docs.ros.org/api/sensor_msgs/html/msg/PointCloud.html))

## Parameters
* ~robot_ip(string,default: 192.168.1.1)
* ~command_port (int,default: 6000)
* ~robot_status_port(int,default: 5003)
* ~sensors_port(int,5002)
