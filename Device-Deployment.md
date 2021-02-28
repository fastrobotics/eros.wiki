eROS currently supports the following types of devices that can run ROS:
- Any x86_64 compatible system (uname -m gives: x86_64)
- Any arm7 compatible system (uname -m gives: arv7l)  (Raspberry Pi...)
- Any aarch64 compatible system (uname -m gives: aarch64)  (Jetson Nano...)

Here are some basic assumptions:
1. eROS assumes that a user account "robot" exists and is the primary account where your ROS packages will live.  If this is not your case then certain config/scripts will be required to be modified.

The following is a brief guide for setup operations on these different devices.

# X86_64
1. Install the following dependencies:\
  `sudo apt-get install libncurses5-dev libncursesw5-dev`
1. Create the following directories: \
  `mkdir -p ~/var/log/output/ # For Log output files`\
  `mkdir -p ~/storage/stage/`

1. Follow the typical ROS Melodic install instructions (use "/home/robot/catkin_ws" as your workspace): http://wiki.ros.org/melodic/Installation/Ubuntu
1. Go to your workspace/src folder and clone eROS: `git clone https://github.com/dgitz/eROS.git`
1. Go back to your catkin_ws directory
1. Install all dependencies and build the
rosdep install eros
catkin_make

catkin_make run_tests_eros

