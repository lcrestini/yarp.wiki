# ROS

## - [ROS.org](http://www.ros.org/)

## - [ROS rationals IMO]

Software projects are subject to the change in the underlying software technology. It happened to me to develop at Linux kernel level in my university days and to see most of the effort lost because of a major change of the kernel itself. In the project Yarp, I would like to avoid as much as possible this inconvenient trying to decouple the low-level details and the logic and trying to avoid reinventing the wheel each time.
These rationales brought me to study and use ROS the robot operating system. ROS provides a way to separate code and a logical mean to exchange information and it does it at a good abstraction level.
There is a community working on it and using it, ad it looks a defacto standard in robotics, providing libraries, tools and lots of knowledge made available by the community itself.

The cost of this approach is the knowledge and the benefit is a clean building block approach.

- ## [ROS installation]

   ### [ROS Kinetic on Ubuntu](http://wiki.ros.org/kinetic/Installation/Ubuntu) 

   ### [ROS Kinetic on Rasbpian](https://www.intorobotics.com/how-to-install-ros-kinetic-on-raspberry-pi-3-running-raspbian-stretch-lite/)

_**Install editor and change hostname**_

sudo apt-get install vim
sudo hostname rpi

**fix the hosts file**
[[ -e /etc/hosts ]] && sudo mv /etc/hosts /etc/hosts.bak
echo "127.0.0.1  localhost" | sudo tee /etc/hosts
echo "127.0.1.1  $(</etc/hostname)" | sudo tee -a /etc/hosts



sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-
latest.list'

wget http://packages.ros.org/ros.key -O - | sudo apt-key add -

sudo apt-get update

sudo apt-get install -y python-rosdep python-rosinstall-generator python-wstool python-rosinstall build-essential cmake

sudo apt install dirmngr

sudo rosdep init

rosdep update

rosinstall_generator ros_comm --rosdistro kinetic --deps --wet-only --tar > kinetic-ros_comm-wet.rosinstall

wstool init src kinetic-ros_comm-wet.rosinstall

rosdep install -y --from-paths src --ignore-src --rosdistro kinetic -r --os=debian:stretch

sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/kinetic -j2

source /opt/ros/kinetic/setup.bash

echo 'source /opt/ros/kinetic/setup.bash' >> ~/.bashrc

   ### Catkin

mkdir -p ~/catkin_workspace/src

cd catkin_ws/src

catkin_init_ws

cd ~/catkin_ws/

catkin_make

source ~/catkin_ws/devel/setup.bash

echo 'source ~/catkin_workspace/devel/setup.bash' >> ~/.bashrc

export | grep ROS

### Enable SSH access and PI camera

sudo raspi-config




- [ROS configuration]

