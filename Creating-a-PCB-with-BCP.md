The first thing you will need, obviously, is a wiring diagram!  You will require at least one pristine copy, and several more which you will need to scribble on.  You may also need data sheets for the parts in your design if you have to create any new footprints.  (We took especial care to ensure that at least one vital part was not included in the master footprint file   ;) )  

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

## Creating Footprints ##

The centre of the component package is by definition at (0,0) and terminals should be disposed as symmetrically as possible.

### Pins ###
Pin co-ordinates are given in thou., and must be whole numbers.  Each pin also has an aperture code  (D-code)  for each side  (mounted and opposite), indicating its shape, and a drill size  (in tenths of a millimetre).  You can use up to 15 apertures in a design  (only 10, if you are using a _very old_ photoplotter).  Rotated versions will be generated automatically where necessary.  (Or indeed, where _un_necessary .....  But all this is handled transparently anyway.  You don't need to know the actual D-code numbers, but they are D10-D19 and D30-D34, and D20-D29 and D35-D39 for the corresponding pads rotated 90 degrees.)

Each pin record occupies 5 bytes and all the pins within a footprint must fit within a maximum of 256 bytes, so the maximum number of pins allowed in a footprint is 51.

_Tool to show which D-codes are already present in a design and which are available to assign to new footprints_

Footprint names can be up to 7 characters, beginning with a letter.

_Footprint description database_

### The Silkscreen Outline ###

The silkscreen outline is drawn with the following commands:

* **M** = Move -- moves cursor without drawing, and remembers the point.
* **D** = Draw -- draws a line from the current point to the given point.
* **T** = Triangle -- draws a triangle whose vertices are the last-but-one point visited, the current point and the given point.
* **C** = Close -- draws a line from the current point to the given point, and then on to the point remembered from the last **M**ove command.

As a special case, **M**ove followed immediately by **C**lose draws a hollow rectangle with the given opposite vertices, and the other pair automatically calculated.

The resolution of the silkscreen outline is restricted to 2 thou.

### The Boundary ###

The boundary should encompass the entire component, including silkscreen outline and all pads.

## Creating the Design File ##

The design file creator will ask for the amount of space to reserve for each section within the design  (footprint headers, pin definitions, silkscreen definitions, parts list, wiring list, route headers and waypoints).  If you select values that are too small, the program will `STOP` and display a message telling what went wrong; you can then just try again, reserving more space this time.

