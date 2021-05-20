Welcome to the BCP_design wiki!

# Demo Disc Images

## bcp_latest.ssd ##

This contains a pre-built version of the latest sources, and will be updated whenever they are: https://github.com/JulieMontoya/BCP_design/blob/master/beebasm/bcp_latest.ssd

## bcp_utils.ssd ##

This contains the latest versions of the utility programs.  Note that these are built against BBC-native builds of the BCP library code, and thus probably are using slightly out-of-date code; but everything is called through static entry points, and it is believed there is no dependence on workspace locations being static across versions as long as the BASIC programs are actually pre-initialising the right places.

https://github.com/JulieMontoya/BCP_design/blob/master/utils/bcp_utils.ssd

It is possible to create a PCB design from a wiring list and produce photoplot and drill files  (as used for manufacturing)  which display correctly in every on-line viewer the author has tried.  (However, it must be borne in mind that the current state of the design application is such that this can only be done strictly in sequence and must be right first time.  Editing connections already made on screen is to be worked on next.)

## bcp_raspberry_pi_datasette.ssd ##
There is a worked example disc image [here](https://github.com/JulieMontoya/BCP_design/blob/master/bcp_raspberry_pi_datasette.ssd) with a version of a circuit to interface a Raspberry Pi to a Commodore computer  (PET, VIC-20, 64, 128, 16 or Plus+4)  to emulate a Commodore Datasette -- see [here](https://github.com/RhinoDevel/cbmtapepi/blob/v1.7.0/README.md) and [here](https://www.vintage-radio.net/forum/showthread.php?t=179630) for what this is about.  

### Obligatory Screenshots ###
The first picture shows components placed but not yet wired.  The second picture shows tracks wired up roughly, all with 90 degree bends.

![Components placed, not yet routed](https://github.com/JulieMontoya/BCP_design/blob/master/screenshots/bcp_rpi_datasette_1s.png?raw=true)
![All tracks routed](https://github.com/JulieMontoya/BCP_design/blob/master/screenshots/bcp_rpi_datasette_2s.png?raw=true)

### Files on the Pi Datasette Disc ###

Filename  | Description
----------|-----------------------------------------------------------------
!BOOT     | Boot script; initialises workspace from `M.PAGEA` and runs DT42K
M.M13D58  | Machine code for maths and database, used by `APER` and `WL2DES`
M.G51     | Machine code for graphics library, used by `APER`
M.DCODES  | Aperture definitions
M.PAGEA   | Aperture definitions and workspace state
ALLCODE   | Machine code for design application and libraries
L.MINVARS | Minimal subset of variables with entry points and workspace locations
DT42K     | Design application test program
APER      | Aperture editor
FPGEN     | Footprint generator
D.FTPRNT  | Master footprint library, used by `WL2DES`
WL2DES    | Wiring list to design utility
W.PDS0A   | Wiring list for Raspberry Pi Datasette
D.PDS0A   | Design file for Raspberry Pi Datasette
FPGEN0    | Old version of `FPGEN` missing some footprints
L.MORE_FP | BASIC lines to add some footprints to FPGEN

# QUICK START #

Download the main and utilities disc images.  Run the footprints generator and aperture editor to see what you will need to add for yourself.  Design  (on paper)  any new footprints that will be required in your design  (and any apertures that will also be required)  and see [here](https://github.com/JulieMontoya/BCP_design/blob/master/utils/README.MD) to find out how to extend the `FPGEN` program; then `RUN` it and `*SAVE` your footprint library.

Create a wiring list similar to a SPICE input file  (deck)  but with an additional * on each line and a field containing the footprint name:
```
D1 11 9 1N4007 * D1A4X1
C1 9 0 100U * CE5X1
R1 9 8 100 * RQ4X1
ZD1 0 8 BZV84C6V8 * D1A4X1
C3 8 0 100N * CP2X1
```
If you have no better way to get this into a text file on the target, create `DATA` statements with one component "card" per line in speech marks and insert these right into the `WL2DES` program [here](https://github.com/JulieMontoya/BCP_design/blob/master/utils/WL2DES), following the example already at lines 20000 onwards.  Run the program.  Accept the default sizes for each section at first; you will only need to increase them if the program stops with an error.  `*SAVE` the design database once it is successfully created.

Note that if you edited the aperture definitions, you will need to copy them over to the main disc.  Apertures occupy the first 64 bytes of workspace; the entire workspace is held in a file `M.PAGEA`.  You will therefore need to `*LOAD M.PAGEA` from the design disc, `*LOAD` your new apertures over the top of the ones that were there before, then `*SAVE M.PAGEA A00 B00` to save them to the design disc.

Once you have a usable design file that can be loaded into the design program on the main disc using the L command, you can modify the BASIC program on the design disc to load it by default.  The command language reference may be found [here](https://github.com/JulieMontoya/BCP_design/wiki/The-Command-Language).

# WHAT'S NEW #

## 2021-04-25 ##

Latest version now supports extensions to the **W** command.  See [here](https://github.com/JulieMontoya/BCP_design/wiki/The-Command-Language) for details.  Also fixes an embarrassing problem with nodes not being counted on **L**OADing a design. 

# OLD STUFF #

## bcpdemo2.ssd ##

This contains the build files up to version 23 of the new "playable demo".

## bcpdemo3.ssd ##

This contains the new version of the design application code and build files, and version 27 of the demo which now begins to implement [the command language](https://github.com/JulieMontoya/BCP_design/wiki/The-Command-Language)  (which see for keys).  **Note:** the **W**ire command is not implemented yet!

## bbcpcb110.ssd ##

Latest preview (2020-10-08).

# BBC Native Build Disc Images #

## bcp_beeb_build3.ssd ##

Proof-of-concept target-side build edition.  (2020-11-17)

# Special Notes for L.PUT25

`L.PUT25` is a technology preview.  You can do the usual stuff as in earlier versions of the placement test.  There is a pre-saved wiring list with a mix of SMD and through-hole parts; because why not?

```
RUN:REM set up variables and load machine code
GOTO 2200:REM for MODE 4
GOTO 2300:REM for MODE 3
?&AE1=247:REM to suppress drawing of top copper layer
GOTO 3800:REM if you want to place components manually
GOTO 4800:REM draw footprints on screen at saved locations
GOTO 14200:REM start routing
```

Select a component and pin where the track begins  (e.g. Q1 1).  Press SPACE to select the ending pad  (from among pads connected to the starting one)  then RETURN when you have the desired destination.  Use Z, X, :, / to move around, 7, 8, 9 to select step size, RETURN to add a vertex, @ to add a vertex and complete the track to the ending pad.  `GOTO14290` to go around again without redisplaying the menu.

It doesn't actually store any routing co-ordinates yet, unfortunately, so your masterpieces will be lost for all time  :(  There is too much BASIC here; I really need to compact some of it down into assembly language.
