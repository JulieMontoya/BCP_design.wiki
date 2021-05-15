# The Supplied Footprints #

The footprints generating program included in the utilities disc provides the following component footprints:

NAME    | PINS | DESCRIPTION
--------|-----:|--------------------------------------------------------
B9A21   |    9 | Valve holder, B9A, pins on 21mm. circle
CE5X1   |    2 | Capacitor, electrolytic, 5mm. dia, 100 thou lead pitch
CE7X2   |    2 | Capacitor, electrolytic, 7.5mm. dia, 200 thou lead pitch
CE10X2  |    2 | Capacitor, electrolytic, 10mm. dia, 200 thou lead pitch
CE15X2  |    2 | Capacitor, electrolytic, 15mm. dia, 200 thou lead pitch
CP2X1   |    2 | Capacitor, poly film, 200 thou lead pitch, 100 thou spacing
D1A4X1  |    2 | Diode, 1A, 400 thou lead pitch, 100 thou spacing
DIP8    |    8 | Dual inline package, 8 pins
DIP14   |   14 | Dual inline package, 14 pins
G2R5    |    5 | Relay, G2R type, single pole changeover
G2R8    |    8 | Relay, G2R type, double pole changeover
HM2X1   |    2 | Header, miniature = 100 thou pitch, 2 pins, 1 row
HM3X1   |    3 | Header, miniature = 100 thou pitch, 3 pins, 1 row
HS2X1   |    2 | Header, standard = 200 thou pitch, 2 pins, 1 row
LED5    |    2 | LED, 5mm.
R3216W  |    2 | Resistor or capacitor, 3216 surface mount package, for wave soldering
RQ4X1   |    2 | Resistor, 0.25W, 400 thou lead pitch, 100 thou spacing
RQ5X1   |    2 | Resistor, 0.25W, 500 thou lead pitch, 100 thou spacing
RQ6X1   |    2 | Resistor, 0.25W, 600 thou lead pitch, 100 thou spacing
SOT23W  |    3 | Transistor, SOT23 surface mount package, for wave soldering
TO92CBE |    3 | Transistor, TO92 "D" shape package, base in middle
TO92BCE |    3 | Transistor, TO92 "D" shape package, collector in middle
TO220T  |    3 | Transistor, TO220, pins arranged 2-1-3 so collector is in middle
TO220VR |    3 | TO220 package with pins arranged 1-2-3, for dissipative voltage regulator
...     |  ... | And eventually, one day .....
_DIP16_   |   _16_ | _Dual inline package, 16 pins_
_DIP18_   |   _18_ | _Dual inline package, 18 pins_
_G2R8T_   |    _8_ | _Relay, G2R type, double pole changeover, with "thoroughfares" between pads_
_JS1C_    |    _5_ | _Relay, JS1C type, single pole changeover_
_LED5-3_  |    _3_ | _LED, 5mm., 3 pins_
_TO220-5_ |    _5_ | _5-pin TO220 package, for power amplifier or switching voltage regulator_

# Adding New Footprints #

First of all, you will need to plan your new component footprint on paper; you will need to know the positions of each pin, the aperture shapes to use for the pads on the mounted and opposite sides and the hole size to be drilled, if any.  Each pin has a pair of X and Y co-ordinates relative to the nominal centre of the component, which are stored internally in thousandths of an inch  (= 0.0254mm).  A component can also have a silkscreen outline drawn on its side of the board; its vertices have co-ordinates described likewise.  A legend will also be drawn on the board; it needs a starting point, which is the top left corner of the text, a size  (currently the photoplotting program only supports one text size)  and a rotation angle.  Lastly there needs to be a boundary rectangle which encompasses the entire component, extending to the outermost edges of the pads furthest from the centre; and a name of up to 7 characters completes the ensemble.

Knowing all this, it is not difficult to create your own footprint definitions.  The internal format is described extensively [here](https://github.com/JulieMontoya/BCP_design/wiki/The-Footprints-Database) but probably the easiest way is to edit the footprint generating program `FPGEN` on the utilities disc.  This contains a series of `DATA` statements which are used to build up the definition of each component footprint within the database.

An example footprint definition follows:
```
20610DATA"CP2X1",2,-150,-50,150,50,-150,150,0,1,2
20620DATA-100,0,5,5,10
20630DATA100,0,5,5,10
20640DATA"M",-150,-50
20650DATA"C",150,50
```
This breaks down as follows:
+ **"CP2X1"** -- the footprint name (up to 7 characters).
+ **2** -- the number of pins in the component, plus 128 if it is a surface mount device
+ **-150,-50,150,50** -- the left, bottom, right and top co-ordinates of the bounding rectangle, in thou
+ **-150,150,0,1** -- the X and Y co-ordinates of the legend in thou, the rotation angle and the size (the photoplot utility has a problem in this incarnation, and treats this as always = 1)
+ **2** -- the number of vertices in the silkscreen outline.
+ **-100,0,5,5,10** -- the X and Y co-ordinates in thou of pin 1, the pad shape  (aperture code)  on the mounted side, the pad shape on the opposite side and the drill diameter in tenths of a millimetre
+ **100,0,5,5,10** -- likewise pin 2.
+ **"M",-150,-50** -- move to (-150, -50) thou
+ **"C",150,50** -- close shape to (150, 50) thou.

Note that the header line includes the number of pins and the number of vertices in the silkscreen outline, so the program knows exactly how much DATA to expect; there is no need for any delimiters between sections.  

**Footprint names** may be up to 7 characters.  Some of the ones used here are based on a shortened form of the stores codes used by one of the author's former employers; for instance "Capacitor, Polyester, 2 by 1 Veroboard holes".  (Veroboard holes, = 100 thou = 2.54mm., are a convenient measuring unit when space is limited!)

The **bounding rectangle** should include the silkscreen outline and the extreme edges of all pads.  Co-ordinates are relative to the component centre, with a 1 thou resolution and a maximum range of -2048 to 2047.

**Pin co-ordinates** are relative to the component centre, with a 1 thou resolution and a maximum range of -2048 to 2047.  A pin also has:
+ An aperture code (1-15) for the pad on the side of the board where it is mounted
+ An aperture code (1-15, or 0 for no pad on the reverse of a surface-mounted device) for the pad on the opposite side of the board
+ A hole diameter, given in tenths of a millimetre.

**Silkscreen co-ordinates** are relative to the component centre, with a 2 thou resolution  (the program will automatically round odd numbers down).  Each co-ordinate pair also has one of four plot modes, as follows:
+ **M** -- Move  (and remember this point, to allow a closed shape to be drawn saving a vertex).  
+ **D** -- Draw; draws a line from the last point visited to the co-ordinates supplied.
+ **T** -- Triangle  (using last 2 points visited as other two vertices).  A solid rectangle may be drawn by visiting the corners in a Z shape, move - move - triangle - triangle.
+ **C** -- Close.  Draws a line to the given co-ordinates, then on to the point specified in the last **M** instruction; this allows a shape to be specified with one fewer instruction.  As a further economy, **C** immediately after **M** draws an outline rectangle using the two points as opposite corners.

Simply follow the existing syntax to convert a design on paper to the format used by the program!

### Pin Ordering ###

The wiring list format is based on SPICE and as such, certain components must have their pins numbered in a specific order:
+ Electrolytic capacitors must have the positive terminal as pin 1, and the negative terminal as pin 2
+ Diodes (including Zeners and LEDs) must have the anode as pin 1, and the cathode as pin 2
+ Transistors must have the collector as pin 1, base as pin 2 and emitter as pin 3
+ FETs must have the drain as pin 1, gate as pin 2 and source as pin 3

## Hints and Tips ##

Some knowledge of the 39.37 times table probably will not go amiss!  But you can use the computer to do a lot of the maths for you.  While you are in BASIC, you can run a series of immediate mode commands to `PRINT` several sums to the screen  (even using a `FOR`-`NEXT` loop to compute a series of values for regularly-spaced pins);  then enter lines of DATA into the program using the cursor keys to COPY the answers from the screen.

If you get a `Type mismatch` error, this almost certainly indicates too much or too little data somewhere; the program was expecting a number but got a string, or vice versa.

Make a temporary copy of the program, delete all the existing `DATA` lines and start your own DATA at a line number after the end of the original program.  This will save time rebuilding largely-unchanged data.  Then you can use `*SPOOL` filename to create a file on disc, `LIST` just your DATA statements, `*SPOOL` to stop spooling; then re-`LOAD` the original and `*EXEC` your added data lines into the program.

Edge connectors will need to have pairs of undrilled pads at the same co-ordinates on opposite sides of the board; something like this for a 16-way edge connector using pads of shape 15 on a 2.54mm. pitch:
```
DATA-350,0,15,0,0
DATA-250,0,15,0,0
REM..pins 3-7 omitted..
DATA350,0,15,0,0
DATA-350,0,0,15,0
DATA-250,0,0,15,0
REM..pins 11-16 omitted..
```
Here pins 1-8 go from left to right across the top of the board, and pins 9-16 are directly underneath pins n-8.  If we wanted the numbering to run so pin 2 was under pin 1, pin 4 under pin 3 and so forth, we would need this instead:
```
DATA-350,0,15,0,0
DATA-350,0,0,15,0
DATA-250,0,15,0,0
DATA-250,0,0,15,0
REM..pins 5-14 omitted..
DATA350,0,15,0,0
DATA350,0,0,15,0
```
It is possible to specify something similar to create footprints for connectors such as D-type with two rows of pins, soldered at the edge of a board.
