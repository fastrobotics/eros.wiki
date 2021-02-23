A Snapshot Node is ran on every ROS Device.  

# Features
* Generates a Device Snapshot by sending a message to <DEVICE>_snapshot_node_SystemCommand/goal with a Command==GENERATE_SNAPSHOT
* Runs the configured commands in the xml file and outputs to a file, when the Device Snapshot is generated collects this information into a zip file.
* Configuration file is Architecture specific to allow for different commands to be ran.

# Future Features
* Generate System Snapshot from System Monitor
* System Snapshot is a collection of Device Snapshots and ROS Bag's.
* Device Snapshot will copy files and folders as specified in configuration file.
* Generate a ROS Bag snapshot and pack into System Snapshot