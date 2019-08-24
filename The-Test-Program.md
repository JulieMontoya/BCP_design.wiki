## WHAT IT CAN DO

* Select a part by typing its designator, e.g. IC1
* Position it on screen  (it will be rendered as an outline with a mark for pin 1)  using the keyboard.
* Press RETURN.  Select another component.

You can escape out  (or fail with an error)  and re-save the wiring list, which will have parts in their new positions when you next attempt placement.

At the moment, parts can only be placed on the topside; the handling code is going to need updating anyway and the necessary work to allow underside placement will be included along with that mission.

## KEYS

Z, X, :, / : directions.

1, 2, 3, 4 : set rotation angle (0, 90°, 180°, 270°)

> 5 : place on topside  (not implemented yet)

> 6 : place on underside  (not implemented yet)

8 : 0.635mm. / 25th. grid

9 : 1.27mm.  / 50th. grid

0 : 2.54mm. / 100th. grid

W : Wipe -- draw component in background colour over its starting location to wipe it out.

> J : Jump to last component location  (broken)

Space : Display co-ordinates (in thou)

Return: Place

> = : enter co-ordinates directly  (not implemented yet)

There is no way _yet_ to reposition the viewport or change the scale _except_ by leaving the program and adjusting the relevant memory locations.  The co-ordinate system handling code is already working in readyness for that.

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      