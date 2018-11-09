## Application : 

 * On the top a simple header with two buttons allowing you to save to and load from a json file.
 * In the bottom a footer in which error messages are displayed.
 * On the left, the node graph. It is empty when the app is launched.
 * On the right, a sidebar which is used to display and modify the parameters of any selected node.

## How to use : 

Press space to bring up the node selector, allowing you to add a node in the graph.

Any newly created node is automatically selected, allowing you to see its parameters in the sidebar.

The box in the middle of the node is a thumbnail of the node output. You can see a full-window preview of the output of the node by double clicking on it. This still allows you to modify the node parameters in the sidebar.

The unselect a node or connection, hit ESC.

You can browse the graph board by dragging it with the mouse.

You can move a node by dragging it with the mouse.

You can select a node by clicking on it.





## Tips : 

A few things to know to work more efficiently :

 * When creating a new node (with at least one input) while having a node (with at least one output) selected in the node graph, the new node will be placed on the right of the selected node and they will be automatically connected.
 * When creating a new node (with at least one input and one output) while having a connection selected in the node graph, the new node will be placed at the middle of connection, connecting itself at both of the connection's nodes.