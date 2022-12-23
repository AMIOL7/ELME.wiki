With **ELME** you can create and simulate logical circuits. At the moment you can only use built in nodes in your projects, this could change in the future.

## The interface
On the left-hand side you can choose your desired node and while holding the left mouse button you can drag it onto the infinite canvas.

Nodes are represented as resizable rectangles. A connection can be made between ports by dragging the mouse from a node's output port to an other one's input node. "On" signals are represented with the colour green, "Off" signals are represented with red. Grey connection mean there's no signal.

<img src="https://imgur.com/jQX3Ygi.gif" alt="interface" width=200/>

Connections can be undone by clicking on the receiving input port.
Nodes can be deleted by clicking the 'x' button in their top-right corner.

_The three menu items on the top of the screen do not function at the moment._

## Controls
**ELME** allows you to pan and zoom the infinite canvas. You can use the mouse wheel to zoom in and out. Dragging the mouse while holding down the right mouse button lets you pan the camera around.

<img src="https://imgur.com/tdNivnZ.gif" alt="interface" width=200/>

## Built-in nodes
Built-in nodes include:

- Not
- And
- Or
- Xor
- Odd
- Constant
- Light

### Constants and lights
Constant nodes let you test your circuit by supplying a signal to their inputs. After connecting a constant node to an input port you can click on the body of the constant to toggle it's value.

Lights allow you to visualize the outputs of your circuit. After connecting them up they glow red (off), green (on) or gray (no signal).