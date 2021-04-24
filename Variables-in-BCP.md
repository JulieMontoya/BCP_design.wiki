Besides some zero page addresses, used for `(indirect), Y` addressing modes and storage of loop variables, an entire page of memory is devoted to variables.  The following table gives the BASIC names of the memory locations used to store them.  

Many of the maths routines accept parameters in the X and/or Y registers, which point to 16-bit values in this workspace  (sometimes also, X is uses as a pointer to an address in zero page).

Co-ordinates are in absolute space unless otherwise stated, and arranged as X, Y pairs -- or sometimes left X, bottom Y, right X, top Y -- in succession.



Name                 | Address | Length | Meaning
---------------------|---------|--------|---------------------------------------
dcode_table          |   &A00  |   32   | Table of aperture sizes used for pads
track_sizes          |   &A20  |   16   | Table of track sizes
via_sizes            |   &A30  |   16   | Table of via drill sizes
cenX                 |   &A40  |    2   | Centre X co-ordinate
cenY                 |   &A42  |    2   | Centre Y co-ordinate
curX                 |   &A44  |    2   | Current X co-ordinate
curY                 |   &A46  |    2   | Current Y co-ordinate
dstX                 |   &A48  |    2   | Destination X co-ordinate
dstY                 |   &A4A  |    2   | Destination Y co-ordinate
pinX                 |   &A4C  |    2   | Pin X co-ordinate  (relative to centre)
pinY                 |   &A4E  |    2   | Pin Y co-ordinate  (relative to centre)
absX                 |   &A50  |    2   | Absolute X co-ordinate
absY                 |   &A52  |    2   | Absolute Y co-ordinate
relX                 |   &A54  |    2   | Relative X co-ordinate  (relative to bottom left of viewport)
relY                 |   &A56  |    2   | Relative Y co-ordinate  (relative to bottom left of viewport)
scaleM               |   &A58  |    2   | Scale Multiplier
scaleD               |   &A5A  |    2   | Scale Divisor
vptL                 |   &A5C  |    2   | Viewport left
vptB                 |   &A5E  |    2   | Viewport bottom
vptR                 |   &A60  |    2   | Viewport right
vptT                 |   &A62  |    2   | Viewport top
scrX                 |   &A64  |    2   | Screen X co-ordinate  (logical pixels)
scrY                 |   &A66  |    2   | Screen Y co-ordinate  (logical pixels)
lmX                  |   &A68  |    2   | Last moved-to X co-ordinate  (logical pixels)
lmY                  |   &A6A  |    2   | Last moved-to Y co-ordinate  (logical pixels)
fprt                 |   &A6C  |    1   | Footprint
pins                 |   &A6D  |    1   | Number of pins
pside                |   &A6E  |    1   | Mounted side
pangle               |   &A6F  |    1   | Rotation angle
part                 |   &A70  |    1   | Part index
lgdmode              |   &A71  |    1   | Legend mode
bdyL                 |   &A72  |    2   | Boundary left
bdyB                 |   &A74  |    2   | Boundary bottom
bdyR                 |   &A76  |    2   | Boundary right
bdyT                 |   &A78  |    2   | Boundary top
lgdX                 |   &A7A  |    2   | Legend X co-ordinate
lgdY                 |   &A7C  |    2   | Legend Y co-ordinate
step                 |   &A7E  |    1   | Amount to move cursor per keystroke
plotmode             |   &A7F  |    1   | Plotting mode
padL                 |   &A80  |    1   | Pad length
padW                 |   &A81  |    1   | Pad width
padR                 |   &A82  |    1   | Pad corner chamfer
padS                 |   &A83  |    1   | Pad centre hole size
rotv                 |   &A84  |    2   | Rotate vector
flipv                |   &A86  |    2   | Flip vector
nfp                  |   &A88  |    1   | Number of footprints
refindex             |   &A8A  |    2   | Index in `cardbuf` of reference (or other interesting feature)
letter               |   &A8C  |    1   | Designator letter
decnum               |   &A8E  |    2   | Decimal number
dntext               |   &A90  |    6   | Decimal number as ASCII text representation
desP                 |   &A96  |    2   | Packed designator
brdL                 |   &A98  |    2   | _Board left_
brdB                 |   &A9A  |    2   | _Board bottom_
brdR                 |   &A9C  |    2   | _Board right_
brdT                 |   &A9E  |    2   | _Board top_
layers               |   &AA0  |    2   | Bit vector indicating visibility of each layer
palette              |   &AA2  |   16   | Colours to use to draw each layer
padmode              |   &AB2  |    1   | Pad mode; visibility flags set by OV command
pv_width             |   &AB3  |    1   | Previous width
pv_layer             |   &AB4  |    1   | Previous layer
rt_width             |   &AB5  |    1   | Current width
rt_layer             |   &AB6  |    1   | Current layer
nparts               |   &AB7  |    1   | Number of parts
fpbase               |   &AB8  |    2   | Base address of footprint data
pnbase               |   &ABA  |    2   | Base address of pins
ssbase               |   &ABC  |    2   | Base address of silkscreen
plbase               |   &ABE  |    2   | Base address of parts list
wlbase               |   &AC0  |    2   | Base address of wiring list
route                |   &AC2  |    2   | Base address of route records
wpbase               |   &AC4  |    2   | Base address of waypoints
nextwp               |   &AC6  |    2   | Address of next waypoint
nnodes               |   &AC8  |    1   | _Number of nodes in circuit_
nroutes              |   &AC9  |    1   | Number of routes
moveX                |   &ACA  |    2   | Constant &00000000
moveY                |   &ACC  |    2   | 
_XA                  |   &ACE  |    2   | 
_YA                  |   &AD0  |    2   | 
_XB                  |   &AD2  |    2   | 
_YB                  |   &AD4  |    2   | 
_XC                  |   &AD6  |    2   | 
_YC                  |   &AD8  |    2   | 
_XD                  |   &ADA  |    2   | 
_YD                  |   &ADC  |    2   | 
_XE                  |   &ADE  |    2   | 
_YE                  |   &AE0  |    2   | 
_XF                  |   &AE2  |    2   | 
_YF                  |   &AE4  |    2   | 
_XG                  |   &AE6  |    2   | 
_YG                  |   &AE8  |    2   | 
_XH                  |   &AEA  |    2   | 
_YH                  |   &AEC  |    2   | 
design               |   &AEE  |    2   | Base address of database
desend               |   &AF0  |    2   | First address after end of database
colour               |   &AF2  |    1   | Selected layer colour
pv_part              |   &AF3  |    1   | Previous part
pv_pin               |   &AF4  |    1   | Previous pin
pv_node              |   &AF5  |    1   | Previous circuit node
prvX                 |   &AF6  |    2   | Previous X co-ordinate
prvY                 |   &AF8  |    2   | Previous Y co-ordinate
lboX                 |   &AFA  |    2   | Last-but-one X co-ordinate
lboY                 |   &AFC  |    2   | Last-but-one Y co-ordinate

## The Colour Palette ##

BCP has its own colour palette on top of the BBC Micro's own palette .....  It specifies the logical colours used for each layer of the design, and the BBC's palette specifies the physical colour associated with that logical colour.  It is anticipated that BCP will mostly be used in MODE 129 on a Master 128 or MODE 1 on a Model B with sideways RAM; though at present, it remains possible to use MODE 4 or MODE 5 on an unexpanded Model B.  Adding 128 to a colour on a layer which accepts routing will force features on that layer to be displayed in outline mode, which might be useful if you have to do a double-sided design in a two-colour mode. 

Palette entries are presently initialised to the following default values:

Address | Meaning                    | MODE 4 | MODE 5/1 | MODE 2 
--------|----------------------------|--------|----------|--------
0       | Underside silkscreen layer |      1 |        1 |      5 
1       | Topside silkscreen layer   |      1 |        3 |      7 
2       | Underside copper layer     |      1 |        2 |      3 
3       | Topside copper layer       |    129 |        1 |      1 

## Layers ##

The value at `layers` is a bit vector; if a bit is 1, the corresponding layer is drawn and if a bit is 0, the corresponding layer is hidden.  This value is set by the **`OL`** command.

Note that the **`OL`** command sets all higher layers not given to 1.  This should allow routing on these layers once the program has a way to enter layer numbers besides 2 and 3.

## Pad Mode ##

The value at `padmode` is a bit vector which affects the details of how component footprints and tracks are drawn on screen.  The bits within it are set by the **`OV`** command and under program control, and have the following meanings:


Bit | Meaning if 0             | Meaning if 1
----|--------------------------|----------------------
7   | draw Pads solid          | draw pads as outlines
6   | always draw topside pads | draw topside pads only if Different shape
5   | draw Tracks solid        | draw tracks as outlines
4   | display Legends          | suppress legends
3   |                          |
2   |                          |
1   |                          |
0   | honour colour changes    | ignore colour changes when drawing

Pad mode bit 0 is normally set to 0.  It is set to 1, and the equivalent of `GCOL 0,0` issued, when erasing footprints and tracks that have already been drawn on the screen.  Drawing them again will cause them to be erased  (possibly along with other things, which is why we have a redraw command).  