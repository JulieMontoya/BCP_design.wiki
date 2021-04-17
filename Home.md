Welcome to the BCP_design wiki!

# Demo Disc Images

## bcp_latest.ssd ##

This contains a pre-built version of the latest sources, and will be updated whenever they are: https://github.com/JulieMontoya/BCP_design/blob/master/beebasm/bcp_latest.ssd

## bcp_utils.ssd ##

This contains the latest versions of the utility programs.  Note that these are built against BBC-native builds of the BCP library code, and thus probably are using slightly out-of-date code; but everything is called through static entry points, and it is believed there is no dependence on workspace locations being static across versions as long as the BASIC programs are actually pre-initialising the right places.

https://github.com/JulieMontoya/BCP_design/blob/master/utils/bcp_utils.ssd

It is possible to create a PCB design from a wiring list and produce photoplot and drill files  (as used for manufacturing)  which display correctly in every on-line viewer the author has tried.  (However, it must be borne in mind that the current state of the design application is such that this can only be done strictly in sequence and must be right first time.  Editing connections already made on screen is to be worked on next.)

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
