# Introduction 
Getting started can be a difficult task when trying to use other peoples code, for that i am writing this wiki, to better understand the why and how this collection of packages works.

### 1. Packages
First of all, we are running ros2 humble and all dependencies can be configure via `rosdep`, but in any case here is a list of all the dependencies that this repository uses:

```
sudo apt install ros-humble-xacro
sudo apt install ros-humble-joint-state-publisher-gui
sudo apt install ros-humble-gazebo-ros-pkgs
sudo apt install ros-humble-gazebo-ros2-control
sudo apt install ros-humble-mqtt-client
sudo apt install ros-humble-rmw-cyclonedds-cpp
sudo apt install ros-humble-robot-localization
sudo apt install ros-humble-navigation2
sudo apt install ros-humble-nav2-bringup
sudo apt install ros-humble-geographic-msgs
```

As we will be using Nav2, it is very likely that you will need to change ros2 middleware, from `rmw_fastrtps_cpp` to `rmw_fastrtps_cpp`, this can be done editing the `./bashrc` file and adding the following line of code:
```
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp 
```
As far as i know this problem only concerns humble and probably will be fix shortly, nav2 community have already spoke about it.


