# EROS
Welcome to the EROS Wiki!

[Source Code Documentation](https://dgitz.github.io/eROS/html/index.html)

EROS is: "Enhanced ROS".  For more information on ROS, see: https://www.ros.org/ 

ROS is a great tool for developing software for robotics.  However there are definitely features lacking in ROS that I have encountered over the years, starting with my first forays into ROS Diamondback back in the day.  After more than 25 years of robotics development, I've found that the biggest hurdle with developing robots is knowing exactly what is going on with a robot (good or bad), in a timely fashion.  

The purpose of EROS is the following:

* Make developing robot software easier
* Make troubleshooting robot software easier
* Make robot software more resilient

See the sidebar for more information on this project.  

I am very interested in what other people have to say about this project how they can integrate this into their applications.  Please let me know about any feature requests, bugs, etc that you encounter.  
# Compatability
This package is currently compatible with the following architectures:
* Any x86/64 compatible system
* AArch Linux (such as a Jetson Nano)
* ARM7L (such as Raspberry Pi 2 or 3)

There are currently only a few features of eROS that actually need to be compatible with these architectures:
  * Resource Monitor

If you would like to use this in your project on an architecture that is not currently supported (but is still ROS compliant), let me know and I'll see what I can do to help.

# Install
```
sudo apt-get install libncurses5-dev libncursesw5-dev
cd <ROS WORKSPACE>/src # Wherever your workspace is.
git clone https://github.com/dgitz/eROS.git
cd ../
rosdep install eros
catkin_make
mkdir -p ~/var/log/output/ # For Log output files
catkin_make run_tests_eros
```

# Usage in your Package
Update your package CMakeLists.txt:
```
find_package(catkin REQUIRED COMPONENTS
...
  eros
...
)
```

Update your package.xml:
```
<depend>eros</depend>
```
OR
```
<build_depend>eros</build_depend>
```