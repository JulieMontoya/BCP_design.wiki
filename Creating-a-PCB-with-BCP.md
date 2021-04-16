The first thing you will need, obviously, is a wiring diagram!  You will require at least one pristine copy, and several more which you will need to scribble on.  You may also need data sheets for the parts in your design if you have to create any new footprints.  (We took especial care to ensure that at least one vital part was not included in the master footprint file   ;) )  A list of footprints already included on the BCP utilities disc is available [on this page](https://github.com/JulieMontoya/BCP_design/wiki/The-Footprints-Database), which also explains how to add your own new ones.

## Initial Requirements

* A wiring diagram!  (At least one pristine copy, and several more to scribble on.)
* A printout of the footprints in the master footprint file.
* Data sheets for the parts in your design if you have to create any new footprints.  (We took especial care to ensure that at least one vital part was not included in the master footprint file   ;) )
* Coloured pens or pencils.

BCP does not have any schematic capture abilities  (yet .....),  so you will have to prepare your wiring list "the old-fashioned way".  Begin by assigning a unique number to every node on the wiring diagram.  The main ground rail by convention is always node 0.  (The author's personal preference is then to begin numbering nodes after pins on the largest IC, but this is entirely a matter of individual taste.)  

Now create a text file as follows.  On each line, begin with a component's designator, followed by a space.  Then for each pin, its node number followed by a space.  Then the component value.  Then a space, a star * and another space; and lastly the footprint for the component.

The file should look something like this:

```
IC1 1 2 3 4 5 6 5 5 9 5 11 0 13 14 LM2901 * DIP14
R1 3 4 100K * RQ4X1
R2 3 6 100K * RQ4X1
R3 3 9 100K * RQ4X1
R4 3 11 100K * RQ4X1
* ...
```

(You may recognise this file format!  It is based on the input format for the famous circuit simulation program SPICE.  BCP's input format is an extension to the SPICE input format, and a valid BCP input file is a valid SPICE input file.  BCP doesn't actually care about the value.  But the * indicates to SPICE that what follows is a comment.  BCP expects each line to contain a comment specifying the footprint.  If you already have some tool at your disposal capable of generating a SPICE input file -- also known as a _deck_ since in the early days, input would have been by means of punched cards -- you could actually use this, in conjunction with a little text editing on the output, as your input to BCP.)

## Polarity and Pin Assignment

For resistors, ceramic and polyfilm capacitors and coils, polarity -- and therefore the order of the pins in the wiring list -- is not important.  For other components, pin assignment is crucial.

The included footprints have pins assigned according to the conventions of SPICE, which generally assume the direction of current flow to be from beginning to end of the line  (most positive pin first):

* Electrolytic and tantalum capacitors must be listed positive terminal first, negative second.
* Diodes  (including LEDs and Zener diodes)  must be listed anode first, cathode second.
* Transistors must be listed as collector, base, emitter.

Complex components  (which would be represented in SPICE as subcircuits)  can have pins assigned more or less at will.

If you end up having to type the wiring list into an actual BBC computer, which does not have a text editor as standard, there are two ways you can proceed.

1. Edit the design file generator program directly and include each line in a `DATA` statement.
1. Create a nonsense BASIC program with line numbers -- it won't be checked for syntax if you don't try to RUN it -- and `*SPOOL` it to disc.  This can be read into the design file generator; line numbers -- and any spaces after them before the designator -- will be ignored.


# Fundamentals #

A design in BCP can be thought of as several layers  (not just layers of circuit board, but layers of abstraction).  The most fundamental is a list of permitted pad shapes and track widths, with a via  (a virtual pad around plated-through holes where a track changes layers)  associated with each track width.  Built upon this layer is a library of component footprints: sets of pads representing components, and corresponding silkscreen outlines.

The footprints library and aperture list provide a solid foundation for the components in the wiring list to be represented on screen or in manufacturing files.  The **wiring list** is the first user-supplied layer; it is a machine-readable description of the components that make up the circuit and how they are connected together.  (It is to a wiring diagram as a MIDI file is to a page of sheet music: each can be interpreted to give the exact same instructions.)  The final layer, supplied by the user, describes the placement of components within the board space and the routing of wired connections between them.

Some footprints and apertures have already been defined.  You will probably need to create some additional ones for your own designs

## Defining Apertures ##

Some aperture definitions are built into BCP at assembly time, but the Utilities disc contains a program for editing them.  (Apertures refer to pre-defined shapes used on the photoplotter to draw pads and tracks.)  BCP allows four possible aperture shapes:
+ OBLONG -- a rounded rectangle with a central hole.
+ RECTANGLE WITH HOLE
+ RECTANGLE
+ CIRCLE

All non-circular pads have a length and a width.  Circular pads may be "rings" with an outer diameter and an inner diameter, or "discs" if the inner diameter is set to zero.  Note that the "hole" in a pad is independent of the drill size, which is specified as part of the component footprint that called up the pad.  This means the same pad shape could be used, with different sized holes, for resistors or diodes of various power ratings; the limiting factor being the width of the pad versus the drill diameter.  As the remaining portion either side of the drilled hole gets smaller, it is more easily damaged during drilling.

The apertures also determine the track widths available using the **1**-**4** keys in the design editor  (there is no way at present to select widths 5-15, but all parts of BCP are already designed to handle them).  Track width 1 will also be used to draw silkscreen outlines.

Wherever a track changes layers away from a component pin, a via is automatically created.  This consists of a round virtual pad with a hole drilled in it which will be plated through to complete the connection from one side of the board to the other.  The copper pads provide something for the metallisation to adhere to.  The diameter of the pad is equal to the width of the track plus the diameter of the hole.  It is possible to change both layer and width at a via; in this case, the larger diameter pad will be used on both layers, as it determines the drill size.

Use pad shapes sparingly!  It is always possible to create a new footprint, but pad shapes are common to all footprints within a library; if you change a pad shape which has already been used in one or more footprints, those footprints will be affected.  If this is unavoidable, you probably should create a new working disc, with a footprints library containing only footprints based on the new aperture definitions.


## Creating Footprints ##

Footprints are defined by `DATA` statements in a BASIC program.

A footprint refers to the physical pattern of pads and a silkscreen outline associated with a particular package.  It is otherwise independent of value; the included `DIP8` footprint could be used for a 555 timer, a dual op-amp such as LM2904 or a microcontroller.  All resistors bent to the same pitch can share the same footprint, almost independent of power rating as long as there is sufficient width to accommodate the necessary hole size.  Diodes of the same power rating but different PIVs would use similar footprints, but with a stripe marking the cathode, and so forth.

A footprint definition includes:
+ Name
+ Number of pins
+ Bounding box co-ordinates
+ Legend position
+ Legend size
+ Legend rotation
+ Number of points in silkscreen outline
+ Pins
+ Silkscreen outline

Footprint names can be up to 7 characters, beginning with a letter.  The footprint name is specified directly in the input file.


The centre of the component package is by definition at (0,0) and terminals should be disposed as symmetrically as possible.

### Pins ###
Each pin has:
+ An X and Y co-ordinate, measured in thou from the centre of the component package which is taken as (0,0). 
+ A pad shape on the side of the board on which it is mounted; this is a number 1-15, or 0 for no pad.
+ A pad shape on the opposite side of the board, likewise.
+ A hole size; this is in tenths of a millimetre, 0 meaning no hole.

Each pin record occupies 5 bytes  (three for the co-ordinates, one for the pad shapes and one for the hole size)  and all the pins within a footprint must fit within a maximum of 256 bytes, so the maximum number of pins allowed in a footprint is 51.

_Tool to show which D-codes are already present in a design and which are available to assign to new footprints_

_Footprint description database_

### The Silkscreen Outline ###

The silkscreen outline is drawn with the following commands:

* **M** = Move -- moves cursor without drawing, and remembers the point.
* **D** = Draw -- draws a line from the current point to the given point.
* **T** = Triangle -- draws a triangle whose vertices are the last-but-one point visited, the current point and the given point.
* **C** = Close -- draws a line from the current point to the given point, and then on to the point remembered from the last **M**ove command.

As a special case, **M**ove followed immediately by **C**lose draws a hollow rectangle with the given opposite vertices, and the other pair automatically calculated.

The resolution of the silkscreen outline is restricted to 2 thou.  This is because the least significant bit of each co-ordinate is robbed to store the plot mode.  Each vertex requires 3 bytes, so a maximum of 85 vertices can be accommodated in a single footprint.

### The Boundary ###

The boundary should encompass the entire component, including silkscreen outline and all pads.

## Creating the Design File ##

The design file creator will ask for the amount of space to reserve for each section within the design  (footprint headers, pin definitions, silkscreen definitions, parts list, wiring list, route headers and waypoints).  If you select values that are too small, the program will `STOP` and display a message telling what went wrong; you can then just try again, reserving more space this time.

## Designing the Board ##

Once you have the design database file prepared, you can start the design program.  

The full command language reference may be found [here](https://github.com/JulieMontoya/BCP_design/wiki/The-Command-Language).  A very quick summary follows:  **M** move {component} e.g. **M R12**, use usual BBC direction keys ZX:/ to move, 1234 select rotation, 56 select side, 7890 select step size, SPACE cursor pos, RETURN place.  **W** wire {beginning component} {pin} [{ending component} {pin}] e.g. **W ZD1 2 C1 2**; 1234 select track width, 5 topside, 6 underside, 7890 step; N next destination pin; RETURN add vertex; @ finish. **VL VR VU VD VH** viewport left / right / up / down / home.
