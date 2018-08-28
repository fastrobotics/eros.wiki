# REQUIRES UPDATING

# Requirements
Most of these Scripts require knowledge of what ROS devices are available.  This is provided by the DeviceFile.xml, with any device that has the Capability Tag == "ROS".

# Sync Software
./scripts/syncSoftware.py --help
Usage: syncSoftware.py [options]

Options:
  -h, --help            show this help message and exit
  -s SYNCMODE, --syncmode=SYNCMODE
                        all,remote,local,display [default: all]
  -b BUILD, --build=BUILD
                        True,False [default: False]
  -d DEVICE, --device=DEVICE
                        DeviceName [default: ]
# Stop System
./scripts/stopSystem.py --help
Usage Instructions: stopSystem.
No Options: This Menu.
-?/-h This Menu.
-s Stop all Devices, but leaves Always On Nodes Running.
-d <DeviceName> Stop this Device, but leaves Always On Nodes Running.
-k Stop all Devices, including Always On Nodes.

# Shutdown System
./scripts/shutdownSystem.py --help
Usage Instructions: shutdownSystem.
No Options: This Menu.
-?/-h This Menu.
-s/-a Shutdown all Devices.
-r Reboot all devices.
