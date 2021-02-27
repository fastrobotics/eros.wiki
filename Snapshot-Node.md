A Snapshot Node is ran on every ROS Device.  

# Features
* Generates a Device Snapshot by sending a message to /SystemCommand with a Command of GENERATE_SNAPSHOT
* Runs the configured commands in the xml file and outputs to a file, when the Device Snapshot is generated collects this information into a zip file.
* Configuration file is Architecture specific to allow for different commands to be ran.
* Configuration file allows arbitrary file and folder copy to device snapshot.

# Future Features
* System Snapshot is a collection of Device Snapshots and ROS Bag's.
* Device Snapshot will copy files and folders as specified in configuration file.
* Generate a ROS Bag snapshot and pack into System Snapshot