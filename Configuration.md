# Configuration
## Requirements
* Node Launch files must have an argument: `robot_namespace` defined, like this:
```
<arg name="robot_namespace" value="MACH1" />
    <include file="$(find eros)/launch/launch_master.launch">
        <arg name="robot_namespace" value="$(arg robot_namespace)"/>
    </include>
```