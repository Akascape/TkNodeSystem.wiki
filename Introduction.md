## What is TkNodeSystem?
**TkNodeSystem** can be used to implement a flow based operation in your application.
It can be implemented with tkinter or customtkinter easily as it is created with tkinter canvas.

## How is TkNodeSystem created?
These group of widgets are created with tkinter canvas. But one thing is to note that the node components are not separate items like customtkinter widgets. The whole canvas is one parent widget and other components are drawn under that canvas.

Internal components of TkNodeSystem are: 
- **node canvas:** containing the grid image and other bindings
- **node frame:** containing a round rectangle and a text
- **node sockets:** containing a circle which acts a connector, attached to the node frame
- **node wires:** the lines are created when output is connected to some input
- **node menu:** a separate widget for searching and spawning new nodes

**The flow is always from `output-->input(s)`**

### Important Note
This node system is not like the **Blender** node system, but similar to the node system of **Davinci Resolve (fusion) or Natron**.

We cannot place any widget inside the nodes which limits that functionality, this is because other widgets are always on top of canvas objects. The problem was also asked [here](https://stackoverflow.com/questions/76216894/how-to-put-a-tkinter-canvas-item-in-top-of-other-tkinter-widgets), but there is no solution to it.