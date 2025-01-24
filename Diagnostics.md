# Diagnostics Overview
Diagnostics seem to be more of an after-thought when developing typical ROS applications.  In EROS, Diagnostics are front and center.

Diagnostics are useful for the following reasons:
* Function return type: If you write a really cool function to process some data, and the function isn't able to process the data the way you envision, how do you tell the caller what happened?  If you only return a true/false, you lose all context to why that function failed.  If you print out the message to a console window, what happens when you aren't actively monitoring the console?  Of course you can return your own unique parameter, such as an int.  Sometimes a function return might be valid if it returns a "0" value, or sometimes it can be valid for a "1".  Therefore we need a much stronger datatype that can be used and standardized across an application.
* Logging: Human readable and actionable diagnostics are a primary concern in robotics.  How do you know when your thing isn't working?  What should you do if it's not working?  Simply printing out error cases to a console window just won't do.
* System Monitoring: An easy to use dashboard to see how well a system is performing would be useful.  There are various tools already in ROS, but they have very limited use case support.
* How do you design your system from the ground up to be easy to troubleshoot?  Often times in robotics research that aspect tends to get pushed back for future development, but then adding this functionality later on can involve a huge software tear-up.  Why not integrate it from the start?

Applications may also have their own use cases for diagnostics:
* Arming/Disarming a robot automatically.
* Generating error codes that can be tied back to malfunctioning Hardware.

# EROS Diagnostic Philosophy
* Should not require ROS
* Diagnostics are NOT to be used as a heartbeat.  Diagnostics should only be generated on an as-needed basis, as they may contain a large amount of data.
* Diagnostics should be enabled on a node by node basis.  
* Diagnostics should only be transmitted on change (or requested).  Diagnostics should not be continually published when their data does not significantly change.
* A Node may report 0, some or diagnostics for every diagnostic type.
  * Prefer to have every Node report the following Diagnostic Types (but not required): SOFTWARE,COMMUNICATIONS,DATA_STORAGE,SYSTEM_RESOURCE

# [DiagnosticDefinition Structure](https://dgitz.github.io/eros/structeros_1_1Diagnostic_1_1DiagnosticDefinition.html)
The following data should be common across all diagnostics defined on a single node:
  * Device Name: The name of the device that the node is currently running on.
  * Node Name: The unique name of the node that has an instance of a Diagnostics Class.
  * System: The enum of a System the node represents.  See: 
  * Subsystem: The enum of a Subsystem that that node represents:
  * Component: The enum of a Component that the node represents:

* Multiple Diagnostics can be enabled on a Node.  These diagnostics will have the following additional fields:
  * Diagnostic Type: The enum of a Diagnostic Type that the node reports.  A Node can report a diagnostic on multiple diagnostic types.
  * Level: Each Diagnostic should have a Level attached to it.
  * Message: A enum containing a summary of the Diagnostic.
  * Description: A human readable string representing the diagnostic.

# 

![](https://github.com/dgitz/eros/blob/master/doc/Diagnostic/output/DiagnosticClassDiagram.svg)

# Future Feature List
* Diagnostic Aggregator: Collects diagnostics on system and aggregates on Diagnostic Type.
* Integrate with ROS Diagnostics: http://wiki.ros.org/diagnostics
