BCP uses several co-ordinate systems internally.

## The Main Grid

The principal co-ordinate system is a space 65536 points by 65536, with X and Y values ranging from -32768 to 32767.  All calculations are performed on this grid, with signed 16-bit integer values.  The point spacing is 0.0254mm. or 0.001 inch.  An old British engineer would call this a "thou", short for "thousandth".  An American engineer would call this a "mil"; but to anyone else, that would sound as though it were short for "millimetre".

## Units

There is a whole mess of units going on here; but you can safely assume that any value with a fraction in it most probably is in millimetres, and any integer most probably is in thousandths of an inch.  There are exceptions; like a "five by point one" capacitor meaning 5mm. diameter with a pin spacing of 2.54mm. = 0.1in.

## The Placement Grid

All components and track vertices are aligned to a "placement grid".  This uses a bit packing scheme to fit a 12-bit X co-ordinate and a 12-bit Y co-ordinate into 3 bytes, giving a space 4096 points by 4096.  If we use a grid spacing of 0.127mm., this allows a space 520.192mm. by 520.192mm or 20.48in. by 20.48in., which fits well into the main grid.

## The Viewport

The **viewport** is the area within the co-ordinate system that is visible on screen.  We create a temporary co-ordinate system relative to the bottom left corner of the viewport; then scale this to logical screen pixels when plotting.

## Footprints

Footprints use a 1 thou grid, with all co-ordinates relative to the component centre.  The pin co-ordinates use this grid directly. The "silkscreen outline" portion of a footprint uses a robbed bit from each co-ordinate to store a **plot mode** for each vertex.  The packing scheme works by shifting the low byte one bit to the right with a `ROR` instruction and one of the plot mode bits in the carry flag; when we unpack, we do an `ASL` on each low byte in turn to realign the bits properly, and the plot mode bit is caught in the carry flag where we can `ROL` it into a pre-zeroed memory location.

## Storage

Co-ordinates are stored in workspace thus:

Byte | Meaning
-----|------------
0    | X bits 0-7
1    | X bits 8-15
2    | Y bits 0-7
3    | Y bits 8-15

Packed co-ordinates are stored in workspace thus:

0:7 | 0:6 | 0:5 | 0:4 | 0:3 | 0:2 | 0:1 | 0:0 | 1:7 | 1:6 | 1:5 | 1:4 | 1:3 | 1:2 | 1:1 | 1:0 | 2:7 | 2:6 | 2:5 | 2:4 | 2:3 | 2:2 | 2:1 | 2:0 |
----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
X:7 | X:6 | X:5 | X:4 | X:3 | X:2 | X:1 | X:0 | Y:7 | Y:6 | Y:5 | Y:4 | Y:3 | Y:2 | Y:1 | Y:0 | Y:11| Y:10| Y:9 | Y:8 | X:11| X:10| X:9 | X:8

Whenever co-ordinates are unpacked from 24 to 32 bits, bit 11 of X or Y is replicated into bits 12, 13, 14 and 15 of the unpacked representation, thus extending the sign.  (-32767 + 16384 + 8192 + 4096 + 2048 == -2048).

There is a special representation for silkscreen vertices, incorporating an additional plot mode K and forcing bits 0 of X and Y to be 0, as follows:

0:7 | 0:6 | 0:5 | 0:4 | 0:3 | 0:2 | 0:1 | 0:0 | 1:7 | 1:6 | 1:5 | 1:4 | 1:3 | 1:2 | 1:1 | 1:0 | 2:7 | 2:6 | 2:5 | 2:4 | 2:3 | 2:2 | 2:1 | 2:0 |
----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
K:1 | X:7 | X:6 | X:5 | X:4 | X:3 | X:2 | X:1 | K:0 | Y:7 | Y:6 | Y:5 | Y:4 | Y:3 | Y:2 | Y:1 | Y:11| Y:10| Y:9 | Y:8 | X:11| X:10| X:9 | X:8

K represents the plot mode according to the following table:

K | Meaning
--|----------------------------------
0 | Move  (and remember co-ordinates)
1 | Draw
2 | Triangle
3 | Close; close after move => box

MOVE moves the cursor without drawing and remembers the co-ordinates supplied.  DRAW and TRIANGLE work as DRAW and PLOT 85 in BASIC.  CLOSE draws a line to the given co-ordinates and then on to the co-ordinates remembered from the last MOVE instruction  (this saves three bytes when drawing a closed outline).  A MOVE immediately followed by a CLOSE draws an outline box using the two co-ordinate pairs as two diagonally-opposite corners and calculating the other two corners.