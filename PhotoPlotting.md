## Generating Triangles on the Photoplotter ##

The BBC Micro provides an instruction to draw a triangle just by specifying its vertices.  A standard photoplotter does not support anything like this, so BCP's report generation program will have to do this itself.

Consider a triangle ABC where A and C are the horizontal extremes, and B is positioned somewhere between them horizontally.  Now for any horizontal position between A and C, we can draw a vertical line from a point on AC to a point on _either_ AB _or_ BC.  We can draw a series of such parallel lines, slightly less than a pen stroke's width apart so they overlap slightly, to shade in the complete interior of the triangle; and any roughness at the edges will be concealed by the outline, which we can draw first or last.  

Obviously this means we are going to have to consider the equations of the lines AC, AB and BC somehow.  The obvious straight-line equation

```
Y = M * X + C         (i)
```

is a problem if we have only integer mathematics available, but we can instead use a modified equation

```
M * X + N * Y = P     (ii)    
Y = (P - M * X) / N   (iia)
X = (P - N * Y) / M   (iib)
```

which moves the division step to the last minute, and so does not require us to store any fractions; it _does_ require us to be able to handle 32-bit quantities, but this is not a problem as our multiply and divide routines already do this  (it's pretty central to every scaling operation).  Given two points (X1, Y1) and (X2, Y2) on a line, we can calculate its M, N and P values as follows:

```
M = Y2 - Y1           (iii)
N = X2 - X1           (iv)
P = M * X1 + N * Y1   (v)
```

_During development, test that P also = M * X2 + N * Y2; if this is not the case, then we must have gone wrong in our maths.  Use an acute-angled triangle so as to ensure we have both positive and negative slopes.  This will give a quick litmus test that we are handling signed quantities correctly._

And then, given one co-ordinate (X or Y) of any point on the line, we can calculate the other co-ordinate.  So all we need do is something like the following pseudocode:

```
X = Xa + Xs
.loop
    calculate Y1 on AC
    if X < Xb
        calculate Y2 on AB
    else
        calculate Y2 on BC
    tell photoplotter move X, Y1
    tell photoplotter draw X, Y2, D70
    X = X + Xs
if X < Xc, back to loop

```

There is a possible complication if AB or BC is vertical.  In this case, the line equation will be of the form `Y = (P - M * X) / 0`.  However, _we need never actually attempt to evaluate this_.  We only need to find a Y co-ordinate to AB when X < Xb.  If AB is vertical, the first value of X (= Xa + Xs) will already be greater than Xb; and obviously BC cannot also be vertical.  On the other hand if BC is vertical then at the end of the loop, when we increase the X co-ordinate, we will have X greater than or equal to Xc and thus exited from the loop.  So we will never have to worry about division by zero!

This works well if the triangle is taller than it is broad; the lines that fill its interior will be long and few in number.  If the triangle's proportions are the other way, then we can do something similar with A, B and C ordered vertically and drawing horizontal lines to form the shading.

Since we have to perform comparisons on both the X and Y co-ordinates to get the extreme points and therefore the height and width, we might as well proceed according to the following pseudocode:
```
copy A, B and C to workspace
copy A, B, C again as D, E, F
sort A, B, C into order on X co-ordinates
sort D, E, F into order on Y co-ordinates
calculate height = Yf - Yd
calculate width = Xc - Xa
if width < height
    evaluate cross-sums and differences
    X = Xa + Xs
    .xloop
        calculate Y1 on AC
        if X < Xb
            calculate Y2 on AB
        else
            calculate Y2 on BC
        tell photoplotter move X, Y1
        tell photoplotter draw X, Y2, D70
        X = X + Xs
    back to xloop if X < Xc
else
    overwrite A,B,C with D,E,F
    evaluate cross-sums and differences
    Y = Ya + Ys
    .yloop
        calculate X1 on AC
        if Y < Yb
            calculate X2 on AB
        else
            calculate X2 on BC
        tell photoplotter move X1, Y
        tell photoplotter draw X2, Y, D70
        Y = Y + Ys
    back to yloop if Y < Yf
done
```
The reason for this is, we need to find the greatest Y difference and the greatest X difference in order to work out whether we are dealing with a "tall" triangle or a "wide" one; so we might as well make two copies of the points, sort one copy according to X, sort the other copy according to Y, and then we know where in workspace the smallest and largest X co-ordinates are and where the smallest and largest Y co-ordinates are.  If we find the height greater than the width, we just use the points sorted by X as our working copies.  If we find the width greater than the height, we overwrite the working copies of the points with the co-ordinates sorted on Y.

The calculation routines can have the addresses of the cross-sums, differences and (when evaluating the cross-sums) a point on the line passed in registers.  (The known co-ordinate can be loaded into the multiplier before calling the subroutine to find the other co-ordinate, which will remain in the quotient.)
