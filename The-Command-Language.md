Commands consist of a letter, a series of optional modifiers, and optional parameters delimited by spaces.

## DRAW (D)

The D command takes no modifiers and no parameters.  It simply draws all components within the viewport.

_D {component} e.g. D R1 will draw just that component._

## VIEWPORT (V)

The V command moves the viewport.

* **VL** Viewport Left.  If a number is given, that will be treated as the distance to move, in thou; if no parameter is given, the viewport will be moved by half its width.
* **VR** Viewport Right.  Likewise.
* **VU** Viewport Up.  Likewise.  If no parameter is given, the viewport will be moved by half its height.
* **VD** Viewport Down.  Likewise.
* **VH** Viewport Home.  This does not take a parameter, but sets the viewport to its default, home position.
* **V** If no modifier is given  (or if an unrecongised modifier is given),  the bottom left and top right co-ordinates of the viewport are displayed.

## MOVE (M)

The M command moves components about on screen.  It expects a component designator as its parameter.  That component can then be moved about on the screen using the following keys:

### KEYS

**Z**, **X**, **:**, **/** : directions.

**1**, **2***, **3**, **4** : set rotation angle (0, 90°, 180°, 270°)

**5** : place on topside

**6** : place on underside

**7**, **8**, **9**, **0** : Set grid spacing  (step)  5, 25, 50, 100 thou.

_F : Forget -- abandon placing part and select another_

**Space** : Display co-ordinates (in thou)

**Return** : Place Part  (i.e., store its position, angle and side into the wiring list)

## WIRE (W)

_This will allow you to route connections.  W R2 1 begins routing from R2 pin 1.  W R2 1 R1 2 begins routing from R2 pin 1 with R1 pin 2 already selected as destination.  W R2 1 R1 begins routing from R2 pin 1 with the first found connected pin on R2 already selected as destination._

_F : Forget -- abandon wiring.  (Rat nest lines will remain on screen.  This is deliberate!)_

_N : Next pin connected to same circuit node_

_R : Toggle "rat nest" lines for selected node_

