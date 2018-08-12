# Overview
To make it easier to work with different ROS devices and to control how and where ROS Nodes are launched, a NodeList.txt file is used.  This file contains a map between each ROS Node and the ROS device that it should be run on.  For every ROS Node in this file, there should exist a configuration file in the launch/NodeLaunch/ directory.

# Usage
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