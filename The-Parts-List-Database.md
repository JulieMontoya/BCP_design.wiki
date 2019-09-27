Each entry in the parts list database consists of the following fields:

* Designator (e.g. IC3)
* X co-ordinate
* Y co-ordinate
* Wiring List offset
* Side
* Rotation angle
* Footprint _(which implies the number of pins ∴ wiring list length)_

## Parts List Records

Each record in the parts list is 8 bytes long, as follows:

BYTES | BITS | MEANING
------|------|---------------------
0     | 2-7  | Designator letter(s)
0     | 0-1  | Designator number high bits
1     |      | Designator number low bits
2-4   |      | Packed X,Y co-ordinates
5-6   |      | Wiring list offset
7     | 6-7  | Angle in 90° steps
7     | 5    | Side (0 = top, 1 = under)
7     | 0-4  | Footprint

## Designators

Every component has a designator such as R1.  This can consist of one letter or one of an enumerated set of pairs of letters; and a number between 1 and 999.  This combination can be packed very neatly into 16 bits as follows; where "L" refers to bits of the letter(s) and "N" refers to the number as a simple binary number  (10 bits corresponds to the range 0-1023 in decimal, which is a very good fit for 3 digits):

0:7 | 0:6 | 0:5 | 0:4 | 0:3 | 0:2 | 0:1 | 0:0 | 1:7 | 1:6 | 1:5 | 1:4 | 1:3 | 1:2 | 1:1 | 1:0
----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|----
 L5 | L4  | L3  | L2  | L1  | L0  | N9  | N8  | N7  | N6  | N5  | N4  | N3  | N2  | N1  | N0

The available letter pairs are defined as follows:

L bits     | yyy000 | yyy001 | yyy010 | yyy011 | yyy100 | yyy101 | yyy110 | yyy111
:----------|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:
**100xxx** |   BR   |   BZ   |   CH   |   CN   |   CP   |   CR   |   CV   |   DZ
**101xxx** |   FS   |   IC   |   JK   |   JP   |   LD   |   LP   |   LS   |   ME
**110xxx** |   MT   |   PL   |   PT   |   RL   |   RP   |   RT   |   RV   |   SK
**111xxx** |   TH   |   TP   |   TR   |   VC   |   VR   |   VT   |   ZD   |

Single letters have L5=0, and then L4-L0 are just bits 0-4 of the corresponding upper-case letter in ASCII.

## Co-Ordinates

Component co-ordinates are given in units of 0.127mm. / 5 thou., giving a theoretical range up to 520mm. / 20in.  However, there is a "forbidden zone": Y values between -2048 and -1792  (i.e., where the high nybble of Y is 1000 = &8)  are reserved for special purposes.  They are given in the usual 12+12-bit packed format:

0:7 | 0:6 | 0:5 | 0:4 | 0:3 | 0:2 | 0:1 | 0:0 | 1:7 | 1:6 | 1:5 | 1:4 | 1:3 | 1:2 | 1:1 | 1:0 | 2:7 | 2:6 | 2:5 | 2:4 | 2:3 | 2:2 | 2:1 | 2:0 |
----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
X:7 | X:6 | X:5 | X:4 | X:3 | X:2 | X:1 | X:0 | Y:7 | Y:6 | Y:5 | Y:4 | Y:3 | Y:2 | Y:1 | Y:0 | Y:11| Y:10| Y:9 | Y:8 | X:11| X:10| X:9 | X:8

Whenever co-ordinates are unpacked from 24 to 32 bits, bit 11 of X or Y is replicated into bits 12, 13, 14 and 15 of the unpacked representation, thus extending the sign.  (-32767 + 16384 + 8192 + 4096 + 2048 == -2048).

## The Wiring Table

Each pin in the component has an entry in the wiring table, which indicates the circuit node to which that pin is connected.

## Footprint

The last byte of a component record contains its footprint index, the side on which it is mounted and its rotation angle  (in 90 degree steps).
