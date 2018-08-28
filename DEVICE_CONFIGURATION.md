# REQUIRES UPDATING

# Device Configuration

A Robot has the following configuration files (stored at /home/robot/config/)
* DeviceFile.xml
* TopicMap.xml

These files are independent of whichever Scenario is being run.  Next these files will be better defined:
## DeviceFile.xml
The DeviceFile.xml has the following required tags:
* DeviceName: The name of the Device.  If the Device has a host name defined, the DeviceName should be the host name.  The DeviceName should be unique for all devices.
* DeviceType: What kind of Device this is.  The following types are defined:
   * ControlModule: A Raspberry PI that is capable of running ROS Indigo and communicating over IP.
   * GPIOBoard: A FAST Robotics GPIO Board.  This Device requires a ControlModule as a parent. 
   * ComputeModule:
   * Joystick: 
   * ForceSensor
* ParentDevice: What device this device is connected to.  
* Architecture: The Processor's architecture.  The following architectures are defined:
   * armv7l: This is the Architecture of the Raspberry Pi (ROS Capability Allowed)
   * P8X32: This is the Architecture of the Parallax Propeller
   * x86_64: This is the standard architecture for all x86 Processors that are 64-bit compliant. (ROS Capability Allowed)
   * arm_64: 
* BoardCount: How many boards are attached to this device.
* SensorCount: How many sensors are attached to this device.
* Capability: The Capabilities of a device.  The following Capabilities are defined:
   * ROS: Indicates that this device is running ROS

There are optional tags:
* PrimaryIP: This IP Address will be used to communicate with a device if the DeviceName is not able to resolve. (In Development)
Other Tags are permissible and usable by the User, but are not implemented in eROS.

# DeviceType specific configuration
## GPIOBoard
A GPIOBoard has a Pin tag for every Pin on the Board that is used.  The Pin tag includes the following:
  * Port
  * Number
  * Function
  * ConnectedDevice: This element represents the device that is connected to this pin.  This Device could be a Sensor or Actuator.
A few examples of this file can be found at:
[DeviceFile samples](https://github.com/dgitz/eROS/tree/development/samplefiles/DeviceFile)
