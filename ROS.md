# [ROS](http://www.ros.org/)

## - ROS rationals imo

Software projects are subject to the change in the underlying software technology. It happened to me to develop at Linux kernel level in my university days and to see most of the effort lost because of a major change of the kernel itself. In the project Yarp, I would like to avoid as much as possible this inconvenient trying to decouple the low-level details and the logic and trying to avoid reinventing the wheel each time.
These rationales brought me to study and use ROS the robot operating system. ROS provides a way to separate code and a logical mean to exchange information, and it does it at a good abstraction level.
There is a community working on it and using it, ad it looks a defacto standard in robotics, providing libraries, tools and lots of knowledge made available by the community itself.

The cost of this approach is the learning curve to get needed knowledge, and the benefits are a clean design approach and a simple, documented, scalable, reusable, product.

## - ROS installation
***
### My Ros install for rpi 3

My ideal setup, for the dev-prod environment, would have been, the one with Ubuntu Mate on both the RPI and VM, but having had a weird rainbow colour problem after installing Ubuntu Mate, I verified the existence some documented issues affecting the Ubuntu mate image on the RPI.
After some tests, the configuration for the production/development ROS environment I chose is:

_**on the rpi**_
 - a Pre built linux/ROS kinetic image: [rosberrypi](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi)

_**on the virtual box**_
 - [Ubuntu MATE 16.04 64 bit](https://ubuntu-mate.org/download/)

_**on both**_
 - [Ros Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)
 - Arduino: sudo apt-get arduino
 - [Rosserial](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup)
***
### Other installations
 - [Ubuntu MATE 16.04 for ARMv7](https://www.raspberrypi.org/downloads/) "Third Party Operating System Images" section ( if it works on your pi) 

### Pre built linux/ROS kinetic images
 - [rosberrypi](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi)

### Rasbpian and ROS kinetic

 - option 1: [introrobotics.com](https://www.intorobotics.com/how-to-install-ros-kinetic-on-raspberry-pi-3-running-raspbian-stretch-lite/) [script](https://github.com/lcrestini/yarp/blob/master/script/ros_install_on_rasbpian.py)

 - option 2 [wiki.ros.org](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi#Prerequisites)

***
