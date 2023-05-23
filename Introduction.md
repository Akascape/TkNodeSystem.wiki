## What is TkNodeSystem?

**TkNodeSystem** is a nodal-interface, basically a [DAG](https://en.wikipedia.org/wiki/Directed_acyclic_graph) where each node performs an operation on it's input connections, and outputs something (which you can connect to another node).

It can be used to implement flow-based operations in your application. It can be used with **tkinter or customtkinter** easily as it is created with tkinter canvas.

Note that the node components are not separate widgets like customtkinter. The whole canvas is one parent widget and other components are drawn inside that canvas.

Internal components of TkNodeSystem are: 
- **node canvas:** containing the grid image and other bindings
- **node frame:** containing round rectangle and text
- **node sockets:** containing circle which acts as connector, attached to the node frame
- **node wires:** the lines are created when output is connected to some input
- **node menu:** a separate widget for searching and spawning new nodes

Final components of TkNodeSystem:
- **NodeCanvas**
- **NodeValue**
- **NodeOperation**
- **NodeCompile**
- **NodeMenu**

**The flow is always from `output_socket-->input_socket(s)`**

### Importing
This is the preferred way of importing the package:
```python
from tknodesystem import *
```
or 
```python
from tknodesystem import NodeCanvas, NodeValue, NodeOperation, NodeCompile, NodeMenu
```
### Important Note
This node system is not like the **Blender** node system (where the nodes have various widgets like sliders and options), but it is similar to the node system of **Davinci Resolve (fusion), Natron or Nuke**. So, basically you have to place controls on a separate frame in your application. An advanced example is also provided [here](https://github.com/Akascape/TkNodeSystem/blob/main/examples/advanced_example.py).

_We cannot place any widget inside the nodes which limits that functionality, this is because other tk widgets are always drawn on top of canvas objects. The issue was also asked on [StackOverflow](https://stackoverflow.com/questions/76216894/how-to-put-a-tkinter-canvas-item-in-top-of-other-tkinter-widgets), but there is no valid solution to it._