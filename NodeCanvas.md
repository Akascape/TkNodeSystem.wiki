# NodeCanvas
This is the parent widget where all nodes will be drawn. The wires/lines are placed under this class.

### Features
- We can add our own grid images in the canvas. (Make sure the image size is big enough)

  Default grids are: `["lines", "dots", None]`
- It has drag and zoom ability, every canvas object is moved except the grid image.
- It can save or load node trees.

![canvas_types](https://github.com/Akascape/TkNodeSystem/assets/89206401/d5568962-50c0-404c-bf71-79d66f79e3b7)

### Usage
```python
root = tkinter.Tk()
canvas = NodeCanvas(root)
canvas.pack()
...
```

### Arguments
| Parameter | Description |
|-----------| ------------|
| **master** | parent widget to which the canvas will be attached |
| bg | specify the bg color of canvas (it is not visible if grid_image have no transparency) |
| width | width of the canvas |
| height | height of the canvas |
| **grid_image** | paste the grid image to the canvas, _default grid name: "lines"_ |
| zoom | enable/disable the zoom feature _(boolean)_|
| move | enable/disable the drag feature _(boolean)_|
| **wire_color** | change the line colors of attached nodes |
| wire_hover_color | change the activefill color of the lines |
| wire_width | change the width of the lines |
| wire_dash | enable/disable dotted lines _(boolean)_|

### Methods
- **.configure(args...)**: change some attributes for the canvas like wire_colors, bg, grid_image etc.
- **.save(filename)**: save the node tree to a file. `Eg: canvas.save("canvas.json")`
- **.load(filename)**: load the node tree back to the canvas. `Eg: canvas.load("canvas.json")`
- **.clear()**: deletes all the nodes from the canvas