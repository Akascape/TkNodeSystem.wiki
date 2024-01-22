# Join Node
Join multiple value/operation nodes to one, outputs a list of all combined values.

- can be used as compile node
- multiple-to-one connections

### Usage
```python
node = NodeJoin(canvas, output=True)
```
![Screenshot](https://github.com/Akascape/TkNodeSystem/assets/89206401/740752e1-4103-48d1-865b-78293a1f3134)

### Arguments
| Parameter | Description |
|-----------| ------------|
| **canvas** | parent canvas where the node will be spawn |
| height | height of the node |
| width | width of the node |
| **show_value** | updates the text on the node if enabled _(boolean)_|
| output | adds output socket for further connections |
| fg_color | foreground color of the node |
| text | change the text of the node |
| text_color | change the text color |
| font | change the font of text |
| justify | change the text anchor |
| highlightcolor | hover color of the node |
| border_width | adds an additional border to the nodes |
| border_color | border color of the node if border_width>0 |
| hover | disable/enable the hover effect |
| socket_color | change the color of the sockets |
| output_socket_color | change the color of the output socket |
| socket_hover_color | change the hover color of the sockets |
| socket_hover | enable/disable the socket hover |
| socket_radius | change the size of the sockets |
| corner_radius | change the roundness of the node frame |
| side | change the side of the socket (left or right) |
| x | specify the x spawn location |
| y | specify the y spawn location |
| fixed | removes the delete key binding, makes the node non-removable |
| **command** | add the final command when the node is connected |
| click_command | add a command when the node is clicked |

### Methods 
- **.configure(args...)**: change some attributes of the node.
- **.destroy()**: deletes the node from the canvas.
- **.exists()**: check if node exist in the canvas.
- **.get()**: get the current output value.