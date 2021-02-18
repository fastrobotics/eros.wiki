The EROS System Monitor is a nice tool to aid in viewing different aspects of a ROS system.
![](https://github.com/dgitz/eROS/blob/master/media/SystemMonitor/SystemMonitor_TaskList1.png?raw=true)
![](https://github.com/dgitz/eROS/blob/master/media/SystemMonitor/SystemMonitor_TaskList2.png?raw=true)
The following features are currently supported:
- View active nodes (EROS nodes have more info, regular ROS nodes will also show up though).
- View when the node was last able to be pinged/received a heartbeat from.  Note that if the System Monitor is started after a node has shutdown, it will not see it.
- Node will change color based on its current operation state.
- System Monitor is still an EROS Node, so all output file information is available.
- View Node Firmware version (if Node is an EROS Node).  Select Task (up/down keys) and press "F".
- Change Node Log Level (if Node is an EROS Node). Select Task (up/down keys), press "L" and then press 1-6 (DEBUG-FATAL).

# Usage Instructions:
After building the eros application, simply run:
```
rosrun eros system_monitor
```
# Future Features
- Show CPU, RAM, PID of Nodes
- Control Node States (Reset,Pause,Run, etc)
- Change Logger Level of Nodes
- View Firmware of Nodes
- View Device information (available RAM, CPU, Disk Usage, etc)
- Snapshot request