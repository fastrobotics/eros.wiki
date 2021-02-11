The EROS Logger has the following features:
* No ROS Dependencies (i.e. can be used in Nodes, Unit Tests, etc).
   * Can be used with ROS Console Output if Installed/Enabled.
* Logger initialized on a per node basis.
* Logger has a verbosity level (DEBUG,INFO,NOTICE,WARN,ERROR,FATAL) that can be changed at run-time.  When an item is requested to be logged at a certain verbosity level, and the logger has a configured verbosity level higher than the requested item, that item won't be logged.
* Logger writes to console window (can be disabled).  Console output is color coded: <= INFO: White, == NOTICE: Green, == WARN: Yellow, >= ERROR: Red
* Logger writes to text file output that gets reset when the logger is initialized.
* Logger output text file has the FILE and the LINE Number from the item that requested the log entry.
* All output is timestamped.
* Logger can take as an input either "std::string" or a Diagnostic.
* Can be used in a Node or in a Unit Test

# Examples:

TO-DO When Base Node is added.

# Usage Instructions:
NOTE: If using the Base Node (future feature) the Logger will automatically be added, all you have to do is write to it.

## CMakeLists
In your CMakeLists.txt, update the following entry:
target_link_libraries(<BINARY> ${catkin_LIBRARIES} ${Boost_LIBRARIES} logger)

## Node
In your Node, add the following:
TO-DO When Base Node is added.

# Future Features
* Integration with Base Node
* Integration with ROS Logger