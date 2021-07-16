# Configuration
## Requirements
* Node Launch files must have an argument: `robot_namespace` defined, like this:
```xml
<arg name="robot_namespace" value="MACH1" />
<include file="$(find eros)/launch/launch_master.launch">
  <arg name="robot_namespace" value="$(arg robot_namespace)"/>
</include>
```
In the Node Launch config itself, the `robot_namespace` parameter must be set, like this:
```xml
<launch>
<arg name="robot_namespace"/> 
<node name="a_node" pkg="eros" type="some_package" >
  <param name="robot_namespace" value="$(arg robot_namespace)"/>
</node>
</launch>
```