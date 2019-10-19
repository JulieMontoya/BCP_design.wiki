The graphics library only needs to draw copper pads on screen; the photoplotter can be instructed to draw them with single commands.  So we can afford some simplifications here.  We can work entirely in screen co-ordinates.  We can set the graphics origin to the centre of the pad on screen, scale the length and width of the pad to screen co-ordinates and draw the pad centred on the origin.  There is no need anymore to work in absolute co-ordinates, translate the co-ordinates to originate from the viewport origin and scale them to screen co-ordinates; none of this is going into the CAM files anyway.

A further assumption we can safely make is that we will only ever be dealing with pads up to 255 pixels in any direction.  So we can work with "9-bit" values  (8 bits, plus a sign extension byte of either 0 or &FF).

## Drawing Circles

Circular pads are rendered as hexadecagons (16 sides).  A trig table is used to look up sines and cosines  (relying on there being a multiple of 4 values, so one flat table can be used for both functions)  which are returned in the range -128 .. +127  (and treated as -1/2 .. +127/256).  The first value is repeated at the end of the table, to save faffing about with the contents of an index register.  The MSB of the product of the trig value and the radius is then doubled to get the final co-ordinate.

Solid discs are plotted as 16 triangles, according to the following simplified pseudocode:

```
move to centre
move to circumference
.loop
    increase angle
    move to centre
    triangle to circumference
if not done all 17 points around circle, back to loop
```

Solid rings are plotted as 32 triangles:

```
move to inner circumference
move to outer circumference
.loop
    increase angle
    triangle to inner circumference
    triangle to outer circumference
if not done all 17 points, back to loop
```

Outline circles are the easiest to draw:

```
move to circumference
.loop
    increase angle
    draw to circumference
if not done all 17 points, back to loop
```

Outline rings are not much harder:

```
move to circumference
.loop
    increase angle
    draw to outer circumference
if not done all 17 points, back to loop
move to inner circumference
.loop2
    decrease angle
    draw to inner circumference
if not done all 17 points, back to loop2
```

You can probably see how these can be generalised for the same code to deal with "rings"  (having both an inner and an outer diameter)  or "discs"  (having only an outer diameter).

We determine whether or not there is an inner circle from its radius  (stored as the "width", with the outer diameter stored as the "length"):  if zero, then draw a solid disc  (or a simple outline circle), otherwise draw a ring.  When drawing the inner circle of an outline ring, we actually work backwards through the trig table and draw it clockwise; this makes no difference to the final rendering, but simplifies the code a bit.

## Drawing Other Shape Pads

The other pad shapes available are: rounded oblong  (renders as an octagon, with a square hole),  rectangular with hole and plain rectangular.

Components may be placed at any of four angles.  All pad shapes used have  (at least)  180° spin symmetry, so each pad which is neither round nor square must exist in two variants.  On the photoplotter, each pad shape translates to one of two "flashed" apertures depending on its orientation  (long axis horizontal or vertical).  On screen, we can rotate a pad by simply swapping its L and W values.  To determine whether or not rotation is required, we simply examine the LSB of the jump to the code for the currently-selected rotation angle; the addresses of these routines are carefully chosen so that the 0° and 180° rotations have this bit cleared, while the 90° and 270° rotations have this bit set.

All these shapes, in solid and outline variants, are handled by a common routine.  It can be seen that only six X-values and six Y-values are needed in order to draw any of the shapes; in fact, two of the Y-values are equal to two of the X values, so we have only ten values to calculate.  Furthermore, these exist in positive, negative pairs:

| plotbuf | plotbuf+1 | plotbuf+2 | plotbuf+3 | plotbuf+4 | plotbuf+5 | plotbuf+6 | plotbuf+7 | plotbuf+8 | plotbuf+9  
|---------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|----------|---------|
|       L |        -L |       R-L |       L-R |         S |        -S |         W |        -W |       R-W |       W-R |

X co-ordinates will only ever be in the range 0-5; Y co-ordinates will only ever be in the range 4-9.  Therefore, we can fit 3 bits for X, 3 bits for Y and two bits for a plot mode K into a single byte:

| Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
|-------|-------|-------|-------|-------|-------|-------|-------|
|   Y2  |   Y1  |   Y0  |   X2  |   X1  |   X0  |   K0  |   K1  |

Note the ordering of the bits of K.  We use `LSR` to force them out of the end and move X into place, but then `ROL` to save them in a byte.  Doing this process of counting out from the right and then in at the left more than once ends up reversing the order of the bits.  

 X2 |  X1 |  X0 | X value |  Y2 |  Y1 |  Y0 | Y value
:--:|:---:|:---:|:-------:|:---:|:---:|:---:|:-------:
  0 |  0  |  0  |    L    |  0  |  0  |  0  |    S
  0 |  0  |  1  |   -L    |  0  |  0  |  1  |    S
  0 |  1  |  0  |   R-L   |  0  |  1  |  0  |    W
  0 |  1  |  1  |   L-R   |  0  |  1  |  1  |   -W
  1 |  0  |  0  |    S    |  1  |  0  |  0  |   R-W
  1 |  0  |  1  |   -S    |  1  |  0  |  1  |   W-R

So for each shape, we then have a series of entries indicating first the number of vertices; and then the X and Y co-ordinates of each vertex chosen from the above list  (Y-values being implicitly offset by 4),  and a plot mode  (move, draw or triangle; also dotted draw, implemented for the sake of completeness but not actually used).

Finally, for each of the eight possible pad shapes  (solid oblong, solid rectangle with hole, solid rectangle, solid ring/disc, outline oblong, outline rectangle with hole, outline rectangle and outline ring/disc),  we have a base address.  For each of the non-round shapes, that address points to the table of co-ordinates; but for the circular pads, that address points to the actual drawing routine.

Here is the actual code:

```
LDA pad_styles,X
STA &70
LDA pad_styles+1,X
STA &71
CPX #6 \ solid circle
BEQ draw_ring0
CPX #14 \ outline circle
BNE draw_other
.draw_ring0 \ &70, &71 = address of drawing routine
JMP (&70)
.draw_other \ &70,&71 = base of co-ordinate list
\ ... stuff omitted ...
LDA (&70),Y
```

There is no "short" form of `JMP(ind)`, so it gets stored as `6C 70 00`.  But more importantly, neither is there a "long" form of `LDA(ind),Y`; so we choose an address in zero page.  