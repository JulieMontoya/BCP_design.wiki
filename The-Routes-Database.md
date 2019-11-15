Every route consists of a fixed-length record header, an initial layer and width and a variable number of waypoints  (which may be vertices specified by X and Y co-ordinates, component pins, junctions with a waypoint along another route or layer/width changes).

Different types of waypoints are indicated using a robbed bit scheme.

* The first byte, pointed to by the offset into the waypoints list, is the starting layer and width to use for the route.
* X and Y co-ordinate pairs are packed in the usual 8+8+4+4 fashion.
* If the top 4 bits of the Y co-ordinate are 1000  (meaning a Y value between -2048 and -1793)  this indicates a special value.
* If bit 7 of Y is set, then this is a pointer to a waypoint along another route; (X AND &FF) indicates the route, and (Y AND &7F) is the step along the route.
* If bit 7 of Y is clear and bit 6 of Y is clear, then this is a pointer to a component and pin within that component: (X AND &FF) is the component index, and (Y AND &3F) is the pin.  (A footprint can only have a maximum count of 51 pins, since a pin record is 5 bytes.)
* If bit 7 of & is clear and bit 6 of Y is set, then this is a change of layer and width.  (X AND &F0) indicates the layer, and (X AND &F2) indicates the width.
* If the top 4 bits of the Y co-ordinate are anything but 1000  (meaning a Y value between -1792 and 2047)  this is treated as a simple X,Y co-ordinate pair.

### Route Header

Bytes | Meaning
------|---------------------
0-1   | Offset to Waypoints
2     | Length
3     | Circuit Node

### Waypoints Header (layer and width)

bit 7 | bit 6 | bit 5 | bit 4 | bit 3 | bit 2 | bit 1 | bit 0
------|-------|-------|-------|-------|-------|-------|------
L:3   |  L:2  |  L:1  |  L:0  |  W:3  |  W:2  |  W:1  |  W:0

L=2 for underside, L=3 for topside.  (Other values reserved for future expansion)

W  | D-Code
---|------------------------------------------
0  | none (indicates disused route)
1  | D70
2  | D71
3  | D72
4  | D73
5  | D73 (extension, for modern photoplotters)
6  | D74 
7  | D75
8  | D76
9  | D77

_Only apertures D70 - D73 are strictly part of the Gerber command set, but all modern photoplotters  (i.e., not using a mechanical aperture wheel)  should support the continuous range D10-99._

There are several reasons for storing this here as the first byte of the variable-length portion, rather than part of the fixed-length portion. Firstly, it makes the maths easier when it comes to selecting a route  (multiplying by 4 can be done with just bit-shift instructions).  Secondly, there is no need for a full layer/width change record if every route is going to start with a layer and width.  And thirdly, whenever we add a new route, we will ultimately have to divide the length of the route in bytes by three to get the number of records.  Adding one and multiplying by 85 is mathematically equivalent to multiplying by 256 and dividing by three, over the range X=0 to X=84.  (1 * 85 = 85; 4 * 85 = 340 = 256 + 84; 7 * 85 = 595 = 512 + 83; ..... 253 * 85 = 21505 = 85 * 256 + 1.)  We already have a routine to multiply two 8-bit values giving a 16-bit product.  All we need do to get the number of waypoints is multiply our offset  (which, since we have that odd first byte, must be one more than a multiple of 3)  by 85, and then the top 8 byte of the product will be equal to the number of waypoints.

### Waypoint: simple X,Y co-ordinate pair

0:7 | 0:6 | 0:5 | 0:4 | 0:3 | 0:2 | 0:1 | 0:0 | 1:7 | 1:6 | 1:5 | 1:4 | 1:3 | 1:2 | 1:1 | 1:0 | 2:7 | 2:6 | 2:5 | 2:4 | 2:3 | 2:2 | 2:1 | 2:0 |
----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
X:7 | X:6 | X:5 | X:4 | X:3 | X:2 | X:1 | X:0 | Y:7 | Y:6 | Y:5 | Y:4 | Y:3 | Y:2 | Y:1 | Y:0 | Y:11| Y:10| Y:9 | Y:8 | X:11| X:10| X:9 | X:8

### Waypoint: Waypoint along another route

0:7 | 0:6 | 0:5 | 0:4 | 0:3 | 0:2 | 0:1 | 0:0 | 1:7 | 1:6 | 1:5 | 1:4 | 1:3 | 1:2 | 1:1 | 1:0 | 2:7 | 2:6 | 2:5 | 2:4 | 2:3 | 2:2 | 2:1 | 2:0 |
----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
R:7 | R:6 | R:5 | R:4 | R:3 | R:2 | R:1 | R:0 |  1  | S:6 | S:5 | S:4 | S:3 | S:2 | S:1 | S:0 |  1  |  0  |  0  |  0  |  *  |  *  |  *  |  *

R = route
S = step along route

### Waypoint: Component and Pin

0:7 | 0:6 | 0:5 | 0:4 | 0:3 | 0:2 | 0:1 | 0:0 | 1:7 | 1:6 | 1:5 | 1:4 | 1:3 | 1:2 | 1:1 | 1:0 | 2:7 | 2:6 | 2:5 | 2:4 | 2:3 | 2:2 | 2:1 | 2:0 |
----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
C:7 | C:6 | C:5 | C:4 | C:3 | C:2 | C:1 | C:0 |  0  |  0  | P:5 | P:4 | P:3 | P:2 | P:1 | P:0 |  1  |  0  |  0  |  0  |  *  |  *  |  *  |  *

### Waypoint: Layer / Width change

0:7 | 0:6 | 0:5 | 0:4 | 0:3 | 0:2 | 0:1 | 0:0 | 1:7 | 1:6 | 1:5 | 1:4 | 1:3 | 1:2 | 1:1 | 1:0 | 2:7 | 2:6 | 2:5 | 2:4 | 2:3 | 2:2 | 2:1 | 2:0 |
----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
L:3 | L:2 | L:1 | L:0 | W:3 | W:2 | W:1 | W:0 |  0  |  1  | S:5 | S:4 | S:3 | S:2 | S:1 | S:0 |  1  |  0  |  0  |  0  |  *  |  *  |  *  |  *
