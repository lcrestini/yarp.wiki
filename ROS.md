# [ROS](http://www.ros.org/)

## - ROS rationals imo

Software projects are subject to the change in the underlying software technology. It happened to me to develop at Linux kernel level in my university days and to see most of the effort lost because of a major change of the kernel itself. In the project Yarp, I would like to avoid as much as possible this inconvenient trying to decouple the low-level details and the logic and trying to avoid reinventing the wheel each time.
These rationales brought me to study and use ROS the robot operating system. ROS provides a way to separate code and a logical mean to exchange information, and it does it at a good abstraction level.
There is a community working on it and using it, ad it looks a defacto standard in robotics, providing libraries, tools and lots of knowledge made available by the community itself.

The cost of this approach is the knowledge, and the benefit is a clean building block approach.

## - ROS installation
***
### My Ros install for rpi 3

After some tests, to set up a production/development environment for ROS robot, my chosen configuration is:

_**on the rpi**_
 - [Ubuntu MATE 16.04 for ARMv7 computers](https://www.raspberrypi.org/downloads/) at the "Third Party Operating System Images" section
 - [Ros Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)

_**on the virtual box**_
 - [Ubuntu MATE 16.04 64 bit](https://ubuntu-mate.org/download/)
 - [Ros Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)

***
### Other possible installation

_**on the rpi**_
## [Pre defined linux images with ROS kinetic](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi)

_**on the rpi**_
## Install rasbpian and install ROS kinetic on it

[1) introrobotics.com](https://www.intorobotics.com/how-to-install-ros-kinetic-on-raspberry-pi-3-running-raspbian-stretch-lite/)

- [script](https://github.com/lcrestini/yarp/blob/master/script/ros_install_on_rasbpian.py)

[2) wiky.ros.org](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi#Prerequisites)

***
## - ROS configuration

TBC