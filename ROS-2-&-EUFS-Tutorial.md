This is a tutorial for using ROS 2 & EUFS Sim inside Docker on Ubuntu 22.04.

## Pre-requisites
1. [Ubuntu 22.04 natively installed (WSL 2 not tested](Dev-Tools-Install-Guide#1-install-ubuntu-2204) 
2. [Docker CE installed (not Docker Desktop)](Dev-Tools-Install-Guide#2-install-docker-engine-ce) 
3. [ROS 2 Humble Desktop Full Docker Image](Dev-Tools-Install-Guide#3-pull-ros-2-humble-image) 

## GUI Applications under Docker in Ubuntu

To run graphical applications in Ubuntu under Docker, requires a few more steps than usual:

1. First, we meed to open the X Server port (Graphical server in Ubuntu) to listen to Docker virtual interface
```
sudo xhost +local:docker
```
2. Now anytime we execute a docker image which requires graphical output, we need to add the following arguments to the command'
```
--net=host --env DISPLAY=$DISPLAY
```
3. As an example, let's run the turtlesim demo under ROS 2. First, we need to spin up the ROS 2 using the added commands:
```
docker run -it --rm --env DISPLAY=$DISPLAY --net=host osrf/ros:humble-desktop-full
```
As always when running a ROs image we want to add the `-it` (interactive) argument. In this instance we also add the 
  `--rm` (remove) argument to tell Docker to delete the container after we close it.
4. Now let's test out turtlesim!
```
ros2 run turtlesim turtlesim_node
```
If it ran successfully you should see a little window pop up like this: 
![image](https://github.com/wrongwright/western-autonomous/assets/59275389/f39511a1-69a2-41e1-9a28-980192fb7d8c)
## Running EUFS Sim under ROS 2
EUFS Sim is an FSAE Autonomous Simulator developed by Edinburgh University FSAE Team. It is based on the popular Gazebo simulator.
In order to integrate it with the ROS 2 Image, we need to create a volume and pull the EUFS repo from Github into the volume.