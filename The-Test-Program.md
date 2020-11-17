## WHAT IT CAN DO SO FAR ##

Implements most of [the command language](https://github.com/JulieMontoya/BCP_design/wiki/The-Command-Language).  Doesn't yet implement the **O**PTIONS command.  Saves routes to memory; but the only way actually to draw them on screen, so far, is to exit to BASIC and `CALL` the subroutines directly.  **L**OAD and **S**AVE now work; but note that loading old version saved databases directly will cause problems, as this version includes some workspace pointer values after the parts list in the saved file, and old saved files will not have the necessary values.  See how `DT43G` initialises workspace variables when loading `D.JSI0`.  (In fact, just change the filename in the program .....)

## NOTES ##

In the absence of a proper **O**PTIONS command;

Set the contents of `?padmode` by adding together the following values:
+ 128 - draw pads as outlines
+ 64 - only draw pads on the top if different from underside
+ 32 - draw tracks as outlines
+ 16 - omit designators
 
Set `PROCpoke(scaleM,M%)` and `PROCpoke(scaleD,D%)` to set the scale multiplier to M% and divisor to D% respectively; D% thou in real life will be equivalent to M%  (logical)  pixels on screen.  (Default is multiply by 4, divide by 5, so 1 thou = 1 physical pixel (MODE 4).)




# THE OLD TEST PROGRAM #

## WHAT IT CAN DO SO FAR

This is just a test of component placement.

* Select a part by typing its designator, e.g. IC1
* Position it on screen  (it will be rendered as an outline with a mark for pin 1)  using the keyboard.
* Press RETURN.  The part's copper pads and silkscreen outline will be rendered on screen.
* Or press F to forget it; the outline will disappear.

You are then ready to select another component.

You can escape out  (or fail with an error)  and re-save the wiring list, which will have parts in their new positions when you next attempt placement.  It is even possible to adjust the contents of the memory locations referring to the viewport and scaling factors.

You can now place components on the topside or underside, though it does not yet handle displaying topside and underside pads in different colours.  (The plan is to get this fully working in MODE 5; then maybe just for fun, try it in MODE 129 on an emulated Master 128.)

## KEYS

**Z**, **X**, **:**, **/** : directions.

1, 2, 3, 4 : set rotation angle (0, 90°, 180°, 270°)

5 : place on topside

6 : place on underside

> 7 : 0.127mm.  / 5th. grid  (not implemented yet)

8 : 0.635mm. / 25th. grid

9 : 1.27mm.  / 50th. grid

0 : 2.54mm. / 100th. grid

W : Wipe -- draw component in background colour over its starting location to wipe it out.

> J : Jump to last component location  (broken)

F : Forget -- abandon placing part and select another

**Space** : Display co-ordinates (in thou)

**Return** : Place Part  (i.e., store its position, angle and side into the wiring list)

> = : enter co-ordinates directly  (not implemented yet)

(**BOLD** indicates an assignment that is absolutely, cast-iron guaranteed not going to change in a later version.  All other keys may be remapped as functionality improves.)

There is no way _yet_ to reposition the viewport or change the scale _except_ by escaping out of the program and adjusting the relevant memory locations.  The co-ordinate system handling code is already working in readyness for that if you want to try it, though.

If you do escape out of the program, you can use `PROCsave_wl(filename$,length%)` to save the current wiring list file; it will insert the directory prefix D.  (The need for the length parameter is an ugly temporary hack.  The file produced by the test program was &300 bytes long; substitute any value you may have changed it to, if you edited it and made a different wiring list.)  You can load a wiring list back with `PROCload_wl(filename$)`.  `GOTO3880` will resume execution without removing anything from the screen.  `GOTO3800` will clear the screen and start again.  (You should be able to redraw parts by selecting them and just placing them down without moving them). _The 3880 is subject to change, so be sure to LIST the program and check for yourself before you create anything irreplaceable._

## The Routing Demo

This allows you to select vertices along a route, although it does not yet store anything .....  It works like an elastic band running around a series of pegs.  You enter a starting component and pin, such as `R1 2` and it will be connected to another pin on the same circuit node.  Press N to select the next connected pin.  Press ENTER to add a vertex, which will be used as the new starting point.  Press @ to add the final vertex and complete the route.

Unfortunately, at this stage, it does not actually store the routing data anywhere  (you can't even back up).

## KEYS

**Z**, **X**, **:**, **/** : directions.

7 : 0.127mm.  / 5th. grid

8 : 0.635mm. / 25th. grid

9 : 1.27mm.  / 50th. grid

0 : 2.54mm. / 100th. grid

F : Forget -- abandon routing

R : Toggle "rat nest" lines for selected node

**Space** : Display co-ordinates (in thou)

**@** : Add vertex and complete route

**Return** : Add vertex



