Commands consist of a letter, a series of optional modifiers, and optional parameters delimited by spaces.

If a file operation goes wrong, or a command cannot be made sense of, the program will exit to BASIC with a meaningful error message.

## DRAW (D) ##

The D command takes no modifiers and no parameters.  It simply draws all components that are visible within the viewport.

_D {component} e.g. D R1 will draw just that component._

## VIEWPORT (V) ##

The **V** command moves the viewport over the design, allowing a portion to be worked on.  The viewport is 1280 logical pixels wide, or 320 physical pixels  (160 pixels on a Model B).  The **OS** command (q.v.) determines what real world distance this represents.

* **VL** Viewport Left.  If a number is given, that will be treated as the distance to move, in thou; if no parameter is given, the viewport will be moved by half its width.
* **VR** Viewport Right.  Likewise.
* **VU** Viewport Up.  Likewise.  If no parameter is given, the viewport will be moved by half its height.
* **VD** Viewport Down.  Likewise.
* **VH** Viewport Home.  This does not take a parameter, but sets the viewport to its default, home position.
* **V** If no modifier is given  (or if an unrecongised modifier is given),  the bottom left and top right co-ordinates of the viewport are displayed.

## MOVE (M) ##

The M command moves components about on screen.  It usually expects a component designator as its parameter.

+ **M {component}** -- move the selected component.
+ **M** -- repeats a move.  (Strictly: moves the last component mentioned.  If you have done anything but **M** in the meantime, this may have been updated.)
+ **MN** -- Move Next.  Advances along the parts list, wrapping back to the beginning at the end.

The component  (represented on screen by its boundary rectangle, with a dot at the centre of pin one)  can then be moved about on the screen using the following keys:

### KEYS ###

**Z**, **X**, **:**, **/** : directions.

**1**, **2**, **3**, **4** : set rotation angle (0, 90°, 180°, 270°)

**5** : place on topside

**6** : place on underside

**7**, **8**, **9**, **0** : Set grid spacing  (step)  5, 25, 50, 100 thou.

_F : Forget -- abandon placing part and select another_

**H** : Home -- move to centre of viewport

**Space** : Display mounting side, rotation angle and co-ordinates (in thou)

**Return** : Place Part  (i.e., store its position, angle and side into the wiring list)

## RAT NEST (R)

The **R** command draws "rat nest" lines showing which component pins are connected to each other.  These are drawn with an "inverting" action so they can be removed simply by drawing them again.  It takes one modifier, or it can take several different kinds of parameters as follows:

* **R {node no}** -- draws rat nest lines for a particular numbered circuit node  (refer to your scribbled-on wiring diagram ;) )
* **R {component} {pin}** -- draws rat nest lines connected to a particular pin of a particular component.  
* **R {component}** -- draws rat nest lines connected to _all_ pins of a particular component.
* **R** -- draws rat nest lines connected to most recently accessed node; for quick undrawing.
* **RA** -- draws all rat nets lines.

_* **R {component} {pin} {pin} ...** -- draws rat nest lines connected to each given pin of the component._

## WIRE (W) ##

The W command allows you to route connections.  This works as though there were a piece of elastic from the starting point to the destination, which can be passed around pins to insert vertices.

+ **W {component} {pin}** e.g. W R2 1 begins routing from R2 pin 1.
+ **W {component} {pin} {component} {pin}** e.g. W R2 1 R1 2 begins routing from R2 pin 1 with R1 pin 2 already selected as destination.  (If the pin given is not connected to the wanted circuit node, BCP will search forwards through the wiring list for the next connected pin.)
+ **W {component} {pin} {component}** e.g. W R2 1 R1 begins routing from R2 pin 1 with the first found connected pin on R2, or the next connected pin in the wiring list, already selected as destination.  (In other words, it is equivalent to specifying pin 1 of the destination component and relying on BCP to search for the next connected pin.)

### WN -- WIRE NEXT ###

+ **WN** steps forward through the wiring list from the last pin used as a beginning of a route  (i.e. usually, to the next pin of the same component)  and begin wiring from the next pin; beginning the search for a destination pin from pin 1 of the most recently used destination component.  This probably will be connected to the wrong node, but BCP is going to search for a pin connected to the correct node.  Starting from pin 1 means the pin will be found within that component by the forward search, even if it is connected to a lower-numbered pin than the previous destination  (which may be the case e.g. on the right hand side of an IC).

### WC -- WIRE CORRESPONDING ###

+ **WC** -- **W**ire **C**orresponding.  Steps forward through the wiring list from the last pin used as the beginning of a route to the next _component_ and begins wiring from the corresponding numbered pin.  For example, if you just wired from R2 pin 2, **WC** will begin wiring from R3 pin 2  (assuming R3 was next in the wiring list).  If the next component has fewer pins than the previous one, wiring will originate from pin 1.  The destination pin will be determined as **WN**  (it actually jumps to the same code).

### WO -- WIRE ONWARDS ###

+ **WO** begins routing from the last destination pin.

### WT -- WIRE THROUGH

+ **WT** begins routing from the _next_ pin on the last destination component  (wrapping around to the first pin of it).  For example, if you just wired to R2 pin 1, **WT** will begin wiring from R2 pin 2.  This is useful for wiring onward through series resistors.  

### WU -- WIRING UNDO ###

+ **WU** simply rips up and removes the last route added.  It will be erased from the screen by drawing over it with the background colour, and internal pointers updated to mark the space it once occupied as free for the next route.  If the screen is unreadable for the gaps left behind, you can redraw it with the **D** command.

### WE -- WIRING EDIT ###

+ **WE {component} {pin}**
+ **WE {node}**

A route segment connected to the specified node  (which may be given directly or by specifying a component and pin)  is highlit.  Press **N** to select the **N**ext route segment, **K** to kill it  (i.e., delete it from the database)  or RETURN to exit.

_This will be improved, eventually._

### EXAMPLE SHOWING USE OF MODIFIERS ###
Suppose your wiring list included this snippet:
```
CN1 1 0 MOLEX2X0.1 * HM2X1
CN2 4 0 MOLEX2X0.1 * HM2X1
R1 1 2 10K * RQ4X1
ZD1 0 2 BZV55C4V7 * D1A4X1
R2 2 3 10K * RQ4X1
R3 4 5 10K * RQ4X1
ZD2 0 5 BZV55C4V7 * D1A4X1
R4 5 6 10K * RQ4X1
```

Now **W CN1 1** will start wiring from CN1 pin 1  (node 1),  search for a destination pin and find R1 pin 1.  You can insert vertices as required, then press @ when satisfied.  

From this state, having wired a track from CN1 pin 1 to R1 pin 1,
+ **WT** will wire "through" R1 and start the next route from R1 pin 2, to ZD1 pin 2 (the cathode); and **WO** will wire onwards from ZD1 pin 2 to R2 pin 1.
+ **WC** will wire from the corresponding pin of the next component in the wiring list; this will be CN2 pin 1  (node 4),  and the destination will be R3 pin 1.
+ **WN** would wire from the next pin of the starting component, i.e. CN1 pin 2 which is ground.

### KEYS ###

**Z**, **X**, **:**, **/** : directions.

**1**, **2**, **3**, **4** : Select track width.

**5** : Route on top side of board.

**6** : Route on underside of board.  (A change of layer and/or width can be accommodated in a single waypoint; so for all the above mentioned operations, if the most recently-added waypoint was a layer or width change, this will be altered in situ _without_ adding a new waypoint.)

**7**, **8**, **9**, **0** : Set grid spacing  (step)  5, 25, 50, 100 thou.

**Space** : Display current route info and co-ordinates (in thou).

**N** : Next destination:  tries to choose another pin connected to the same circuit node.

**Return** : Add vertex

**@** : Done:  Join to destination without adding a new vertex, and save route.

**DELETE** : Backspace:  removes the last vertex added, and allows the "elastic" to snap back to the point before that.  _(If the most recent waypoint was a layer or width change, nothing moves, but the previous layer and width will be restored.)_

_Please ignore_

_**WC** -- **W**ire **C**orresponding._

_WF : Wire Forwards.  Uses previous destination as origin for new route._

_WT : Wire from T-junction.  Begins routing from the saved T-junction point._

_B : Beginning -- jump to the selected starting pin._

_E: End -- jump to the selected destination pin.  (B and E may be useful if you define one of the function keys to perform a series of steps, to create multiple parallel routes.)_

_F : Forget -- abandon wiring.  (Rat nest lines will remain on screen.  This is deliberate!)_

_T : Save this point to tee-off from in future_

_R : Toggle "rat nest" lines for selected node_

## SAVE (S) ##

The **S** command takes no modifiers, just a single parameter: a filename, such as `:1.D.AMP1A`.  This saves the current design database.

## LOAD (L) ##

The **L** command takes no modifiers, just a single parameter: a filename, such as `:1.D.AMP1A`.  This loads a design database from disk.

Note for testers:  If you load in a design database saved by an earlier version, you should quit out of the program and check the values at `plbase`, `wlbase`, `route`, `wpbase` and `nextwp` in case you run afoul of any change to the way these were saved. 

## OPTIONS (O) ##

O takes various modifiers which each have their own parameters, and probably should be thought of as a series of related commands, as opposed to a single command, to set options relating to how things are displayed on screen.

### OL -- LAYERS ###
+ **OL {[0|1|N|n|Y|y]}...**
+ e.g. **OL NYYY**

This takes as a parameter a string of 1 and 0 (Y and N also work; in fact, any character with an odd ASCII code will be treated as 1, and any even ASCII code will be treated as 0), and uses them to set the visibility of layers within the design. Each bit in the binary number corresponds to a layer as follows: 3 (eights) = topside copper, 2 (fours) = underside copper, 1 (twos) = topside silkscreen, 0 (units) = underside silkscreen. Higher numbered layers not explicitly mentioned are assumed to be _on!_ This means **OL A** will turn on **ALL** layers.

### OS -- SCALE ###
+ **OS {multiplier} {divisor}**
+ **OS**

This takes two parameters which must be positive integers representing, respectively, the multiplier and the divisor for converting thous in the design to logical pixels on the screen.  For instance, **OS 4 5** -- the default in a fresh build -- means "multiply thous by 4 and divide by 5 to get logical pixels".  Thus the 1280 logical pixels across the screen represent 1600 thou = 1.6 inches = 40.64mm.  **NB** You need to do **VH** after **OS** -- this will be addressed shortly.  

If no parameters are given, the current multiplier and divisor will be displayed, e.g.  `M16 D25` .

### OV -- VISIBILITY ###
+ **OV [P|p][D|d][T|t][L|l]**

This takes a string of characters which affect the way various features are drawn, as follows:
+ **P** = **P**ads -- causes pads and vias to be drawn as outlines; **p** causes pads to be filled.
+ **D** = **D**ifferent -- causes pads on the topside only to be drawn when they have a different D-code from the corresponding pad on the underside; **d** draws pads always.
+ **T** = **T**racks -- causes tracks to be represented by parallel lines  (which probably will not join up properly on the diagonals, but it's fast ;) ); **t** causes tracks to be represented as wide lines.
+ **L** = **L**egends -- causes component legends to be hidden; **l** causes legends to be shown.

LETTER | MENMONIC  | MEANING
-------|-----------|------------------------------------------
**P**  | Pads      | Draw component pads and vias as outlines
**p**  | Pads      | Draw component pads and vias solid
**D**  | Different | Don't draw pad on topside if same shape as underside
**D**  | Different | Always draw pad on topside
**T**  | Tracks    | Draw tracks as pairs of parallel lines
**t**  | Tracks    | Draw tracks as wide lines
**L**  | Legends   | Hide component legends
**l**  | Legends   | Show component legends
