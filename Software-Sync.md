# Software Sync
Used to sync software to different devices.  Here are some features:
- Configurable directories to sync (currently hard-coded in script) that has the following types "Source","Config", and "Binary"
- Can specify to build on target device after syncing

# Configuration
1. Create a config directory (if not already done).  Default: `/home/robot/config/`
1. Create a SyncConfig.xml file in this directory.
1. Create the basic file information by copying/pasting this into this new file:
```xml
<?xml version="1.0" ?>
<SyncConfigFile>
    <Folders>
    </Folders>
</SyncConfigFile>
```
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