# Software Sync
Used to sync software to different devices.  Here are some features:
- Configurable directories to sync (currently hard-coded in script) that has the following types "Source","Config", and "Binary"
- Can specify to build on target device after syncing

# Configuration
1. Create a config directory (if not already done).  Default: `/home/robot/config/`
1. Create a SyncConfig.xml file in this directory.
1. Create the basic file information by copying/pasting this into this new file: (make sure to change catkin workspace and user directories as appropriate)
```xml
<?xml version="1.0" ?>
<SyncConfigFile>
    <Folders>
        <Folder>
            <Name>eROS</Name>
            <Type>Source</Type>
            <Directory>/home/robot/catkin_ws/src/eROS/</Directory>
            <Architecture>x86_64</Architecture>
            <Architecture>armv7l</Architecture>
            <Architecture>aarch64</Architecture>
        </Folder>
        <Folder>
            <Name>main_config</Name>
            <Type>Config</Type>
            <Directory>/home/robot/config/</Directory>
            <Architecture>x86_64</Architecture>
            <Architecture>armv7l</Architecture>
            <Architecture>aarch64</Architecture>
        </Folder>
        <Folder>
            <Name>main_devel</Name>
            <Type>Binary</Type>
            <Directory>/home/robot/catkin_ws/devel/</Directory>
            <Architecture>x86_64</Architecture>
            <Architecture>armv7l</Architecture>
            <Architecture>aarch64</Architecture>
        </Folder>
        <Folder>
            <Name>main_build</Name>
            <Type>Binary</Type>
            <Directory>/home/robot/catkin_ws/build/</Directory>
            <Architecture>x86_64</Architecture>
            <Architecture>armv7l</Architecture>
            <Architecture>aarch64</Architecture>
        </Folder>
    </Folders>
</SyncConfigFile>
```
1. Add other Folders as needed.
  * `Name` is a user defined Name, does not have to match anything.
  
# Usage
## Sync Mode: build_server
- Essentially syncs all folders marked "Source" and "Config" to the specified target(s) and optionally builds them.  

## Sync Mode: buildserver_target
- The idea with this mode is to take advantage of one device's higher processing capabilities to act as a build server (that may or may not be the same architecture as the development system) and copy those binaries built on the build server to any other specified targets.  
- Sync's all folders marked "Source" and "Config" to first specified target, optionally builds them, and then the first target then syncs to all following targets with all folders marked "Config" and "Binary".  

Run the script:
```python3 scripts/syncSoftware.py --help``` 


## Future Features
- When syncing binaries, checks remote with origin architecture