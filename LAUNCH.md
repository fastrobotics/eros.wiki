# Overview
To make it easier to work with different systems and to control the boot process for each module, multiple strategies are defined to run processes at startup.
# BootLaunch
These shell scripts will be run on each module at startup.  These can be any shell script and are defined in the following location: /home/robot/config/scenarios/<ACTIVE SCENARIO>/launch/BootLaunch/<HOSTNAME>/
In this folder place as many shell scripts as desired.


# NodeList Usage
The NodeList.txt file is structured like so:
```
AlwaysOnNodes = {
    "Node1" => device["Device1"]
    "Node1" => device["Device2"]
}
RunningNodes = {
    "Node3" => device["Device1"]
}
```

The AlwaysOnNodes Section is used to control Nodes that should not be turned off.  An example of this would be the TimeMaster Node that publishes a PPS Output.
When the eROS StopSystem Script is ran on a device, it ignores any Node that is from this Section.

When the eROS SyncSoftware Script is ran on a device, it will automatically generate the appropriate ROS Launch files for the device based on this NodeList.txt file and the individual ROS Node Launch files.  2 ROS Launch files will be generated for each ROS Device: "<DEVICE>.launch" and "<DEVICE>_AlwaysOn.launch"

# OtherPackageLaunch Usage
This folder is used to specify any other launch files that should be launched by a device at boot.  This is defined by having a folder for each host (with the appropriate hostname) in this folder, and the contents of that folder are each launch file that should be ran at boot.  These individual files will then get put into a "running_config" catkin workspace in the ROS environment which should have access to every other package on the system.  Here is a sample directory structure:

* scenarios/
  * scout_app/
    * launch/
      * NodeLaunch/
        * ICARUS ROVER Node1 xml
        * ICARUS ROVER Node2 xml
      * OtherPackageLaunch/
        * GPUModule1/
          * openni2.launch
        * ControlModule1/
          * camera.launch
    * NodeList.txt
