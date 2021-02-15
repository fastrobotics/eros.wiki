# Heartbeat (Message)
A Heartbeat is published at approximately 10 Hz and includes the following information:
 - The timestamp when the heartbeat was generated.
 - The HostName of the device the node is running on.
 - The Base NodeName of the node.
 - The actual NodeName of the node.
 - The current Node::State (defined in eROS_Definitions.h)

Example
```
/catkin_ws$ rostopic echo /sample_node/heartbeat 
stamp: 
  secs: 1613389483
  nsecs: 250178248
HostName: "robot-Nitro-AN515-53"
BaseNodeName: "sample_node"
NodeName: "/sample_node"
NodeState: 4

```

# Get Node Diagnostics (Service)

# Logger Level

# Firmware Version