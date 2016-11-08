# Resource Management
Each Node is responsible for reporting its Resource Usage.  Currently Resource Usage is defined by:
* CPU Percentage used
* RAM (in MB) used

As there are many 3rd party packages that do not report resources used, the Master_Node running on each Device is also responsible for reporting the amount of Resources Available.

Finally, Resource Leakage is also monitored.  Resource Leakage is the rate of how much Resource Usage increases over time.