If you're not much of a reader, just check the "What to test for the beta ?" and "How to report an issue ?" sections of this page.

## Description of the UI : 

 * On the top a simple header with two buttons allowing you to save to and load from a json file.
 * In the bottom a footer in which error messages are displayed.
 * On the left, the node graph. It is empty when the app is launched.
 * On the right, a sidebar which is used to display and modify the parameters of any selected node.

## How to use : 

Press space to bring up the node selector, allowing you to add a node in the graph. There are 45 types of node at the time of writing. Some are purely input/generator nodes (image, color, grayscale, linear gradient, bricks, checkers, shape, noises...), others a pure filters (blurs, sharpen, transform, wraps, blend, ...).

Any newly created node is automatically selected, allowing you to see its parameters in the sidebar.

The box in the middle of the node is a thumbnail of the node output. You can see a full-window preview of the output of the node by double clicking on it. This still allows you to modify the node parameters in the sidebar. This preview mode can be quit by pressing ESC or double clicking on it.

The circles on the left of the node are its inputs. Some nodes have no input, some have more than one.

The circles on the right of the node are its outputs. Some nodes have no input, some have more than one (ie Channel splitter).

You can create a connection between two nodes by dragging from one node output to another node input.

You can delete a connection by clicking on it and pressing DELETE or BACKSPACE. Likewise, nodes can also be deleted in the same fashion.

You can organize the graph by dragging the nodes with the mouse. Dragging the nodes while pressing SHIFT will snap them to a grid.

You can browse the graph by clicking on an empty space and dragging with the mouse.

The unselect a node or connection, press ESC.

## Tips : 

A few things to know to use the tool more efficiently :

 * When creating a new node (with at least one input) while having a node (with at least one output) selected in the node graph, the new node will be placed on the right of the selected node and they will be automatically connected.
 * When creating a new node (with at least one input and one output) while having a connection selected in the node graph, the new node will be placed at the middle of connection, connecting itself at both of the connection's nodes.

## What to test for the beta ?

Honestly, do whatever you want. Play around with it for 10 minutes or moreI'd recommend to first load one of the presets further down the page but that's about it.

Please do not share / tweet the url of the application.

## How to report an issue ?

 * If you see a graphical bug in the interface, send me screenshot. TBH I've noticed a few graphical bugs on Chrome and I don't think they're fixable on my end.
 * If you see a parameters which doesn't seem to do anything, tell me which one and send me a save so I can check if it is a bug.
 * Iy you encounter a bug with the graph (i.e. a node which does not update when its input are updated), please send me a save and if possible tell me what you did to make it happen (it's very likely
 * Anything else, a suggestion, a question, a remark on the clarity of this document or want to discuss the technical side of things, please let me know.

Preferably, send me all this as DM on Twitter.
Yes, I know that the design of the application is pretty shabby.

## Presets

I'm supposed to have send you the url of the presets, ping me if I forgot...


