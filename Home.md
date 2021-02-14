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

# Install
```
sudo apt-get install libncurses5-dev libncursesw5-dev
cd <ROS WORKSPACE>/src # Wherever your workspace is.
git clone https://github.com/dgitz/eROS.git
cd ../
catkin_make
```

# Usage
## Template
Simply complete the code from eros/template/ into your new workspace.  Change constants as needed and you're set!

## Manual
```
In your project CMakeLists.txt, do the following:
find_package(catkin REQUIRED COMPONENTS 
 eros
)
catkin_package(
  INCLUDE_DIRS include
  CATKIN_DEPENDS eros
)
```

For every library/node using the Base Node Process library, add "baseNodeProcess" to the target_link_libraries() 
For every library/node using the Base Node library, add "baseNode" to the target_link_libraries()

In your package.xml, add the following:
```
<depend>eros</depend>
```

Then in your node process add:
```
#include <eros/BaseNodeProcess.h>
```
And in your node add:
```
#include <eros/BaseNode.h>
```

Then just make sure to follow the template examples for the necessary construction of your node and process classes.

# Future Features
* System Snapshot
* Auto generate code from template
* LOTS More!
