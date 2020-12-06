There are actually two footprints databases: a master database which contains all footprints you have designed, and an optimised local copy in each design database containing just the footprints used in that design.  The data format in each case is the same; only the offsets into the lists of pin and silkscreen data are different.

## Footprint Record Format ##

Each record has a fixed-size portion, consisting of:
* Name
* Boundary left, right, bottom and top co-ordinates relative to centre
* Legend X and Y co-ordinates relative to centre, angle and size
* Several instructions for plotting the silkscreen outline
* Several pins

Each pin within a footprint has a record with the following fields:
* X co-ordinate relative to centre
* Y co-ordinate relative to centre
* Mounted side pad
* Opposite side pad
* Hole size

Each instruction in the silkscreen plotting sequence has the following fields:
* X co-ordinate relative to centre
* Y co-ordinate relative to centre
* Plot mode: MOVE, DRAW, TRIANGLE or CLOSE
The CLOSE instruction does a DRAW to the given co-ordinates, then another DRAW to the last point MOVEd to.  This affords an economy of one vertex of a closed shape.  As a special case, MOVE followed immediately by CLOSE draws an outline rectangle, thus affording a further saving.

## The Fixed-Size Portion ##

The fixed-size portion of a footprint record is 23 bytes long.

BYTES | BITS | MEANING
------|------|--------
0-6   |      | Name
7     | 0-5  | Pin count
8-10  |      | Boundary co-ordinates: left X, bottom Y (all relative to centre)
11-13 |      | Boundary co-ordinates: right X, top Y
14-16 |      | Legend co-ordinates
17    | 6-7  | Legend angle
17    | 0-3  | Legend size
18-19 |      | Silkscreen offset
20    |      | Silkscreen length
21-22 |      | Pins offset

## Packed Co-ordinates

Co-ordinates are packed into 12 bits X, 12 bits Y, giving a range -2048 to 2047.  Units are 1 thou.  This allows for a footprint to be up to 104mm. square.  (= 4.095 inches.)

0:7 | 0:6 | 0:5 | 0:4 | 0:3 | 0:2 | 0:1 | 0:0 | 1:7 | 1:6 | 1:5 | 1:4 | 1:3 | 1:2 | 1:1 | 1:0 | 2:7 | 2:6 | 2:5 | 2:4 | 2:3 | 2:2 | 2:1 | 2:0 |
----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
X:7 | X:6 | X:5 | X:4 | X:3 | X:2 | X:1 | X:0 | Y:7 | Y:6 | Y:5 | Y:4 | Y:3 | Y:2 | Y:1 | Y:0 | Y:11| Y:10| Y:9 | Y:8 | X:11| X:10| X:9 | X:8

Whenever co-ordinates are unpacked from 24 to 32 bits, bit 11 of X or Y is replicated into bits 12, 13, 14 and 15 of the unpacked representation, thus extending the sign.  (-32767 + 16384 + 8192 + 4096 + 2048 == -2048).

## Pin Records

Pin records for all footprints are flattened into one list, which is positioned to begin on a page boundary relative to the beginning of the file.  For each footprint, an offset is given into this list, relative to its starting address, and we also have a count of pins.

Each pin is described by a 5-byte record.  The simple use of the `(ZP),Y` addressing mode  (keeping the same base address for a component, and just increasing the index to move on to the next pin)  allows for a maximum of 51 pins per footprint.  _This is not reckoned to be an onerous limitation._  (Anyway, what the hell do you expect out of a 6502? ;) )

BYTES | BITS | MEANING
------|------|--------
0-2   |      | X, Y co-ordinate of pin relative to centre
3     | 4-7  | Mounted side pad style
3     | 0-3  | Opposite side pad style
4     |      | Drill size

Pad styles refer to D-codes in the table:

PAD STYLE | D-CODE, 0° / 180° | D-CODE, 90° / 270° | *
----------|-------------------|--------------------|---
0         | none              | none               |
1-10      | D10-D19           | D20-D29            |
11-15     | D30-D34           | D35-D39            | *

* _D30-D39 are extensions to the original Gerber file format -- they probably will be supported on all modern photoplotters._

## The Silkscreen Outline ##

Like the pin records, silkscreen vertex records are flattened into one list; each footprint has an offset into the list and a length.  

Each footprint includes a silkscreen outline consisting of a number of vertices, each with a PLOT mode forming a sequence of instructions to draw the outline.  The plot mode is encoded in with the co-ordinates using a robbed-bit scheme, so each record is just three bytes long.  As above, the addressing mode used means a maximum of 85 vertices are allowed within any footprint.

Bit 0 of each of X and Y is always 0 when unpacked.  This halves the effective resolution, but the space saving is worth the trade-off.

0:7 | 0:6 | 0:5 | 0:4 | 0:3 | 0:2 | 0:1 | 0:0 | 1:7 | 1:6 | 1:5 | 1:4 | 1:3 | 1:2 | 1:1 | 1:0 | 2:7 | 2:6 | 2:5 | 2:4 | 2:3 | 2:2 | 2:1 | 2:0 |
----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
X:7 | X:6 | X:5 | X:4 | X:3 | X:2 | X:1 | K:1 | Y:7 | Y:6 | Y:5 | Y:4 | Y:3 | Y:2 | Y:1 | K:0 | Y:11| Y:10| Y:9 | Y:8 | X:11| X:10| X:9 | X:8

After unpacking as a standard co-ordinate pair, we perform an `ASL` on the low bytes of X and Y, with a `ROL A` after each shift so as to catch the bits that fell out of the end in the accumulator.

## File Header ##

The 23-byte fixed portion conveniently allows 11 footprint records and a 3-byte header to fit in a single page.  If we have 22 or fewer different footprints in our database, then no record will require an access which crosses a page boundary and incurs a clock cycle penalty.  We may need to contrive matters so the 23rd footprint in a database is a rarely-used one.

The header format is as follows:

BYTES | BITS | MEANING
------|------|--------
0     |      | Number of footprints
1     | 4-7  | Length of silkscreen records portion in 256-byte pages
1     | 3-0  | Length of pin records portion in 256-byte pages
2     | 4-7  | Currently 1, reserved for future use
2     | 3-0  | Currently 1, will indicate packing format in future versions

This is used in the post-`LOAD` subroutine to work out the values in `fpbase`, `pnbase`, `ssbase` and `plbase`.  **Testers please note, you may have to adjust these values when `LOAD`ing databases saved by earlier versions!**