# Call Order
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
  read_launchparameters()  // Node specific configuration values (loaded from launch, xml, etc).
  process->initialize(...)
  process->enable_diagnostics(...)
  process->finish_initialization()
  finish_initialization()
  return;
}

preinitialize_basenode(...) {
 * Includes initializing the ROS Node Handle
 * Node Heartbeat, getting the hostname, getting logger level from config, getting loop rates from config, setting up base node pubs, subs, service clients, etc.
}

read_launchparameters() {
}

finish_initialization() {
}
```