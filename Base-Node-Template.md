# Creating a new node from the Base Node
EROS features a cookie cutter template.  To use this you will need to install cookiecutter at the following:  https://cookiecutter.readthedocs.io/en/1.7.2/installation.html

The EROS Template Node is designed to be created under a brand new ROS package.  Here is the folder structure created:
```
|-catkin_ws/
  |- src/  !! Cookie Cutter executed from this directory
    |- new_package/ 
      |- CMakeLists.txt
      |- include/ (empty)
      |- launch
        |- new node.launch
      |- nodes/
        |- !!  CMakeLists.txt  Have to create this manually!
        |- NodeClassName/
          |- CMakeLists.txt
          |- NodeClass.cpp
          |- NodeClass.h
          |- NodeProcessClass.cpp
          |- NodeProcessClass.h
          |- test/
            |- CMakeLists.txt
            |- Node Process Unit Test.cpp
      
```
Execute the following:
```
cd <ROS WORKSPACE>
cd src
cookiecutter -f eROS/auto_template/ 
```

Fill in prompts as desired.  Current prompts are:
```json
{
    "author_name": "Your Name",
    "author_email": "Your Email Address",
    "license": "The name of your license",    
    "project_name": "The name of your package",
    "process_name_binary": "The name of the node process binary",
    "process_classname": "The class name of the node process",
    "node_name_binary": "The name of the node binary",
    "node_classname": "The class name of the node binary",
    "system":"The System the node falls under (see eROS_Definitions.h)",
    "subsystem":"The Subsystem the node falls under (see eROS_Definitions.h)",
    "component":"The Component the node falls under (see eROS_Definitions.h)"
}
```

Note that this can be ran multiple times to create as many nodes as you want.  You will have to add an entry in the new package/nodes/CMakeLists.txt for each folder to build, like this:
```
add_subdirectory(NodeClass1)
add_subdirectory(NodeClass2)
```
