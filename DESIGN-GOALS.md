# REQUIRES UPDATING

# Overview


1. Nodes running on any ROS device.
One of the design goals for eROS is that most Nodes should be capable of running on any ROS Device.  There are a few exceptions to this:
 * Any ROS device that is directly connected to a piece of hardware has to have a node running on it that is capable of interfacing with that hardware.
 * As much as possible, these Nodes should be launched automatically from the DeviceFile.

1. Scripts to easily sync, update, launch and stop software.

1. Message Generation
 * All comm messages/protocol code should be auto-generated.