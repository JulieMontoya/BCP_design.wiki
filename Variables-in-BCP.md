Besides some zero page addresses, used for `(indirect), Y` addressing modes and storage of loop variables, an entire page of memory is devoted to variables.  The following table gives the BASIC names of the memory locations used to store them.  

Co-ordinates are in absolute space unless otherwise stated, and arranged as X, Y pairs -- or sometimes left X, bottom Y, right X, top Y -- in succession.

Name        | Address | Length  | Meaning
------------|---------|---------|-------------------------------------------
wkspace     |   &A00  |         | The beginning of variable space.
dcode_table |         | 32 (64) | Table of aperture sizes
cenX        |         |      2  | X co-ordinate of selected component centre
cenY        |         |      2  | Y co-ordinate of selected component centre
curX        |         |      4  | Co-ordinates of cursor
_dstX_      |         |      4  | Screen co-ordinates of destination
pinX        |         |      4  | Co-ordinates of pin relative to centre
absX        |         |      4  | Absolute co-ordinates
relX        |         |      4  | Co-ordinates relative to viewport
scaleM      |         |      2  | Scale factor multiplier
scaleD      |         |      2  | Scale factor divisor
vptL        |         |      2  | X co-ordinate of left hand side of viewport
vptB        |         |      2  | Y co-ordinate of bottom of viewport
vptR        |         |      2  | X co-ordinate of right hand side of viewport
vptT        |         |      2  | Y co-ordinate of top of viewport
scrX        |         |      4  | Screen co-ordinates of selected point
lmX         |         |      4  | Screen co-ordinates of last moved point


.plotmode EQUB0
.padL EQUB0
.padW EQUB0
.padR EQUB0
.padS EQUB0
.rotv EQUW rts
.flipv EQUW rts
.mulA EQUD0
.mulB EQUW0
.mul8A EQUW0
.mul8B EQUW0
.product EQUD0
.divd EQUW0
.divr EQUW0
.quot EQUW0
.rem EQUW0
.movecmd EQUB25
EQUB4
.moveX EQUW0
.moveY EQUW0
.tricmd EQUB25
EQUB4
.triX EQUW0
.triY EQUW0
.plotbuf
.cXA EQUW0
.cYA EQUW0
.cXB EQUW0
.cYB EQUW0
.cXC EQUW0
.cYC EQUW0
.cXD EQUW0
.cYD EQUW0
.cXE EQUW0
.cYE EQUW0
.cXF EQUW0
.cYF EQUW0
.cXG EQUW0
.cYG EQUW0
.cXH EQUW0
.cYH EQUW0
EQUD0
EQUD0
EQUD0
EQUD0
.temppal EQUD0
.step EQUB0
.scale_mode EQUB0
.nfp EQUW0
.refindex EQUW0
.letter EQUW0
.decnum EQUW0
.dncpy EQUW0
.desP EQUW0
.fprt EQUB0
.pside EQUB0
.pangle EQUB0
.pins EQUB0
.part EQUB0
.nparts EQUB0

Name        | Address | Length  | Meaning
------------|---------|---------|-------------------------------------------
fpbase      |         |       2 | Beginning of footprints data
pnbase      |         |       2 | Beginning of pins data
ssbase      |         |       2 | Beginning of silkscreen data
plbase      |         |       2 | Beginning of parts list data
wlbase      |         |       2 | Beginning of wiring list data
_rtbase was route_      |         |       _2_ | _Beginning of route data_
_wpbase was rtdata_     |         |       _2_ | _Beginning of waypoints data_

.fpbase EQUW0
.pnbase EQUW0
.ssbase EQUW0
.plbase EQUW0
.wlbase EQUW0
.bdyL EQUW0
.bdyB EQUW0
.bdyR EQUW0
.bdyT EQUW0
.cpyL EQUW0
.cpyB EQUW0
.cpyR EQUW0
.cpyT EQUW0
.brdL EQUW0
.brdB EQUW0
.brdR EQUW0
.brdT EQUW0
.layers EQUB&FF
.palette EQUD&01020301
EQUD0
EQUD0
EQUD0
.padmode EQUB0
.lgdmode EQUB0
.rt_width EQUB0
.rt_layer EQUB0
.route EQUW0
.rtdata EQUW0
.nnodes EQUB0
.nroutes EQUB0



# WAS #

```
.wkspace
.dcode_table
EQUB81:EQUB41    \ vacant
EQUB130:EQUB80   \ D10
EQUB100:EQUB100  \ D11
EQUB90:EQUB40    \ D12
EQUB160:EQUB140  \ D13
EQUB80:EQUB80    \ D14
EQUB131:EQUB21   \ D15
EQUB41:EQUB56    \ D16
EQUB37:EQUB64    \ D17
EQUB131:EQUB1    \ D18
EQUB130:EQUB80   \ D19
EQUB130:EQUB81   \ D30
EQUB130:EQUB80   \ D31
EQUB131:EQUB80   \ D32
EQUB130:EQUB80   \ D33
EQUB131:EQUB1    \ D34
.cenX EQUW0 \ component centre
.cenY EQUW0
.curX EQUW0
.curY EQUW0
EQUD0 \ another temp. X,Y pair
.pinX EQUW0 \ rel. to comp ctr
.pinY EQUW0
.absX EQUW0 \ absolute pos
.absY EQUW0
.relX EQUW0 \ relatve pos in VP
.relY EQUW0
.scaleM EQUW4
.scaleD EQUW5
.vptL EQUW0 \ viewport
.vptB EQUW0
.vptR EQUW0
.vptT EQUW0
.scrX EQUW0 \ screen co-ords
.scrY EQUW0
.lmX EQUW0 \ last MOVE, for CLOSE
.lmY EQUW0
.plotmode EQUB0
.padL EQUB0
.padW EQUB0
.padR EQUB0
.padS EQUB0
.rotv EQUW rts
.flipv EQUW rts
.mulA EQUD0
.mulB EQUW0
.mul8A EQUW0
.mul8B EQUW0
.product EQUD0
.divd EQUW0
.divr EQUW0
.quot EQUW0
.rem EQUW0
.movecmd EQUB25
EQUB4
.moveX EQUW0
.moveY EQUW0
.tricmd EQUB25
EQUB4
.triX EQUW0
.triY EQUW0
.plotbuf
.cXA EQUW0
.cYA EQUW0
.cXB EQUW0
.cYB EQUW0
.cXC EQUW0
.cYC EQUW0
.cXD EQUW0
.cYD EQUW0
.cXE EQUW0
.cYE EQUW0
.cXF EQUW0
.cYF EQUW0
.cXG EQUW0
.cYG EQUW0
.cXH EQUW0
.cYH EQUW0
EQUD0
EQUD0
EQUD0
EQUD0
.temppal EQUD0
.step EQUB0
.scale_mode EQUB0
.nfp EQUW0
.refindex EQUW0
.letter EQUW0
.decnum EQUW0
.dncpy EQUW0
.desP EQUW0
.fprt EQUB0
.pside EQUB0
.pangle EQUB0
.pins EQUB0
.part EQUB0
.nparts EQUB0
.fpbase EQUW0
.pnbase EQUW0
.ssbase EQUW0
.plbase EQUW0
.wlbase EQUW0
.bdyL EQUW0
.bdyB EQUW0
.bdyR EQUW0
.bdyT EQUW0
.cpyL EQUW0
.cpyB EQUW0
.cpyR EQUW0
.cpyT EQUW0
.brdL EQUW0
.brdB EQUW0
.brdR EQUW0
.brdT EQUW0
.layers EQUB&FF
.palette EQUD&01020301
EQUD0
EQUD0
EQUD0
.padmode EQUB0
.lgdmode EQUB0
.rt_width EQUB0
.rt_layer EQUB0
.route EQUW0
.rtdata EQUW0
.nnodes EQUB0
.nroutes EQUB0
```