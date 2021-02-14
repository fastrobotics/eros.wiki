A Template for a Node Process and a Base Node is provided. 

# Base Node Process Features:
* Diagnostic Handler: Enable Diagnostics for different Diagnostic Types.  Software can update a specific diagnostic without losing context to other diagnostics.  For example, if a node is executing (DiagnosticType=SOFTWARE), it can just be at an INFO level.  But if the node is having trouble communicating with a sensor (DiagnosticType=SENSORS) that diagnostic can be at a WARN level.  Both of these diagnostics (and more) can be set at the same time.

# Base Node Features:
* Timing Loops: Has multiple timing loops that can be used to execute user-defined content at regular intervals.  Includes Loops at rates:
  * 10 Hz
  * 1 Hz
  * .1 Hz
  * Noisy .1 Hz (When system is time sync'd, all all timing loops will run at the same time and rate.  This can lead to problems when multiple processes are executing content at the same time causing brief high CPU usage.  This loop runs at .1 Hz with a random time offset to alleviate this problem.
  * .01 Hz
  * 3 User configured Loop Rates (Loop1, Loop2, Loop3)
* Instantiating Logger
* Continuously publishes a Node Heartbeat
* Instantiating a Node Process (user defined code that can be more readily unit tested without the ROS message framework involved).
* Uses Interrupt Handlers to kill node (no more hanging node executions when you hit Ctrl-C!)
* Run Node defined Unit Tests while Node is running!  Can be used for troubleshooting.

# Future Features
* Request Diagnostics
* Request Firmware
* Change Logger Level
* Request Node State Change
# Call Order for Initialization
When using the BaseNodeProcess and the BaseNode, the proper call order is as follows:

NOTE: The following code will not compile, this is for illustrative purposes.

```
SampleNode *node = new SampleNode();  // Instantiate the Node
bool status = node->start(argc, argv);  // Call the Node Start Function (user provided, should follow a template)

start(...) {
  initialize_diagnostic(...) // Set the Root Diagnostic
  process = new SampleNodeProcess();  // Instantiate the Node Process
  initialize_firmware(...) // Set the Firmware Variables
  preinitialize_basenode(...) // Run pre-initialize Node content.  
  read_launchparameters()  // Node specific configuration 
  process->initialize(...)  // Initialize the Node Process
  process->enable_diagnostics(...) // Enable configured Diagnostic Types
  process->finish_initialization() // Finish initialization of the process
  finish_initialization() // Any other initialization that needs to happen at the end.
  request_statechange(Node::State::INITIALIZED);
  return;
}

preinitialize_basenode(...) {
Includes:
 * Initializing the ROS Node Handle
 * Node Heartbeat
 * Getting the hostname
 * Getting logger level from config
 * Getting loop rates from config
 * Setting up base node pubs, subs, service clients, etc.
}

read_launchparameters() {
Includes: 
 * Read node specific configuration values loaded from launch file.
 * Read node specific configuration values from other config files.
}
```

# Creating a new node from the Base Node
EROS features a cookie cutter template.  To use this you will need to install cookiecutter at the following:  https://cookiecutter.readthedocs.io/en/1.7.2/installation.html

The EROS Template Node is designed to be created under a brand new ROS package.  Here is the folder structure created:
```
|-catkin_ws/
  |- src/  !! Cookie Cutter executed from this directory
    |- new_package/ 
      |- CMakeLists.txt
      |- include/ (empty)
      |- launch
        |- new node.launch
      |- nodes/
        |- !!  CMakeLists.txt  Have to create this manually!
        |- NodeClassName/
          |- CMakeLists.txt
          |- NodeClass.cpp
          |- NodeClass.h
          |- NodeProcessClass.cpp
          |- NodeProcessClass.h
          |- test/
            |- CMakeLists.txt
            |- Node Process Unit Test.cpp
      
```
Execute the following:
```
cd <ROS WORKSPACE>
cd src
cookiecutter -f eros/auto_template/ 
```

Fill in prompts as desired.  Current prompts are:
```json
{
    "author_name": "Your Name",
    "author_email": "Your Email Address",
    "license": "The name of your license",    
    "project_name": "The name of your package",
    "process_name_binary": "The name of the node process binary",
    "process_classname": "The class name of the node process",
    "node_name_binary": "The name of the node binary",
    "node_classname": "The class name of the node binary",
    "system":"The System the node falls under (see eROS_Definitions.h)",
    "subsystem":"The Subsystem the node falls under (see eROS_Definitions.h)",
    "component":"The Component the node falls under (see eROS_Definitions.h)"
}
```

Note that this can be ran multiple times to create as many nodes as you want.  You will have to add an entry in the new package/nodes/CMakeLists.txt for each folder to build, like this:
```
add_subdirectory(NodeClass1)
add_subdirectory(NodeClass2)
```
