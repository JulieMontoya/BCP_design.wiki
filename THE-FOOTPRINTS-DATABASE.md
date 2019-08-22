The footprints database consists of a number of records, each having:
* Name
* Boundary left, right, bottom and top co-ordinates relative to centre
* Legend X and Y co-ordinates relative to centre, angle and size
* Several instructions for plotting the silkscreen outline
* Several pins

Each pin within a footprint has a record with the following fields:
* X co-ordinate relative to centre
* Y co-ordinate relative to centre
* Top side pad
* Underside pad
* Hole size

Each instruction in the silkscreen plotting sequence has the following fields:
* X co-ordinate relative to centre
* Y co-ordinate relative to centre
* Plot mode: MOVE, DRAW, TRIANGLE or CLOSE
The CLOSE instruction does a DRAW to the given co-ordinates, then another DRAW to the last point MOVEd to.  This affords an economy of one vertex of a closed shape.  As a special case, MOVE followed immediately by CLOSE draws an outline rectangle, thus affording a further saving.

## The Fixed-Size Portion

The fixed-size portion of a footprint record is 23 bytes long.
