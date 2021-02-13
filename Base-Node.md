# Call Order
When using the BaseNodeProcess and the BaseNode, the proper call order is as follows:

NOTE: The following code will not compile, this is for illustrative purposes.

```
SampleNode *node = new SampleNode();  // Instantiate the Node
bool status = node->start(argc, argv);  // Call the Node Start Function (user provided, should follow a template)

start(...) {
}
```