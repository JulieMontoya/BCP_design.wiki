## BeebAsm Build ##

Main development takes place on [this version](https://github.com/JulieMontoya/BCP_design/blob/master/beebasm/README.md), which uses the excellent [BeebAsm](https://github.com/stardot/beebasm).

## To Build the Latest Version ##
For the desperately impatient:
```
$ nano bcp_main.6502 #    comment where indicated
$ beebasm -i bcp_main.6502 -di bbcpcb111_nocode.ssd -do bbcpcb111.ssd -v > bcp_main.log
```
Then mount and boot `bbcpcb111.ssd` in a BBC Emulator, or transfer the disc image to a real floppy disc and boot in a real BBC Micro.

## BBC Native Build ##

This is a secondary target, which will be generated from time to time to ensure the [target-side build process](https://github.com/JulieMontoya/BCP_design/wiki/The-BBC-Native-Build-Process) is still viable.  _Otherwise, BCP is no BBC application, just a PC application with a runtime dependency on a BBC emulator._

***

# Old Stuff #

## bcpdemo2.ssd ##

This contains the build files up to version 23 of the new "playable demo".

## bcpdemo3.ssd ##

This contains the new version of the design application code and build files, and version 27 of the demo which now begins to implement [the command language](https://github.com/JulieMontoya/BCP_design/wiki/The-Command-Language)  (which see for keys).  **Note:** the **W**ire command is not implemented yet!

## bcpdemo7.ssd ##

This contains build files for the latest versions of the maths, graphics, database and design application code and version 38 of the demo  (which now has wiring mostly implemented and allows backspacing, but not yet specifying a destination along with the origin in the command).

# The Full Build Process  (for masochists)

_Note: Do all this in  one session.  This is assuming a Model B.  You may wish to relocate the code for use on a Master 128 or 6502 second processor._

## The Mathematics Library

First build the maths library.  The version presented is for a Model B.  It should run fine as-is on a Master, but you may wish to change S% so as to fit at the very top end of RAM.

The file `L.MTH04SC` is the `*SPOOL`ed listing of the BASIC source code for the maths library.  Get it onto a disc image somehow  (see my project [DFSBuster](https://github.com/JulieMontoya/DFSBuster) if you have nothing better ;))  Enter `NEW` to clear any program, `*EXEC` the source listing and `SAVE` the resulting BASIC program to disc.

When you `RUN` the program, the code will be assembled  (press SHIFT to scroll the screen).  When the assembler finishes, the program will `END`.  Two `*SAVE` commands will be displayed on screen, to save the machine code and the program workspace respectively.  Note they are just there for show, and not actually executed!  You should use the cursor to copy these commands.  Now `PROCev` -- this will cause a file `L.M4VARS` to be generated.  This is needed to "seed" the next program: it consists mainly of a series of variable definitions for the entry points for these subroutines we have just defined, plus some additional setup code.

## The Graphics Library

Build the graphics library -- which calls the maths library -- as follows:

```
NEW
*EXEC L.GFX45SC
*EXEC L.M4VARS
SAVE"GFX45SC"
RUN
PROCev
```

We read in the source file, import the variables from the maths library, save the composite file, assemble the code, save the code, and then generate another variable dump.

## The Database Library

```
NEW
*EXEC L.DBM54SC
*EXEC L.M4VARS
*EXEC L.G45VARS
SAVE"DBM54SC"
RUN
*| copy the *SAVE command from screen
PROCemv
RUN
*| needed to re-initialise variables
GOTO ERL+10

```

This generates a "minimal variables" dump `L.MV54` suitable for the demonstration program  (which nowadays is being used as the main test suite)  and a "program variables" dump `L.D54VARS` which is used to seed the design application.

## The design application

```
NEW
*EXEC L.DES14SC
*EXEC L.M4VARS
*EXEC L.G45VARS
*EXEC L.D54VARS
SAVE "DES14SC"
RUN
PROCev
*| copy the `*SAVE` command to save the code
```

## The Demonstration Program

```
NEW
*EXEC L.DT38
*EXEC L.MV54
SAVE"DT38"
RUN
```

To run in MODE 4, `GOTO2200` or to run in MODE 5, `GOTO2300`.  Then `GOTO3800` to begin placing components. `GOTO4800` draws all components in the design.  `GOTO14200` to route tracks.  Select a component and pin where the track begins  (e.g. Q1 1).  A blinking line will be drawn from the selected starting point, to the current vertex, to another pad connected to the same circuit node.  Use Z, X, :, / to move around, 7, 8, 9 to select step size, N to select next connected pad, R to toggle "rat nest" lines, RETURN to add a vertex  (which will be used as the new starting point),  @ to add a vertex and complete the track to the ending pad.  `GOTO14290` to go around again without redisplaying the menu.

It doesn't actually store any routing co-ordinates yet, unfortunately, so your masterpieces will be lost for all time -- you can't even backspace yet  :(  Although some of the necessary assembly code to store and retrieve route vertices is written already .....

## The report generator

Import `L.REP10` onto the target system. `*EXEC L.MINVARS` to import the variables dumped from the database code build.
`Z%=4` for underside copper, `Z%=8` for topside copper.
`RUN` then `GOTO 14200`.

