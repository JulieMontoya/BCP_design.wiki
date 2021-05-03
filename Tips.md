# Correcting Errors in a Wiring List #

Suppose we find an error in our wiring list; we entered the following
```
ZD1 4 0 BZV79C3C3 * DS4X1
```
but realised that this is wrong.  ZD1 should have its anode (pin 1) connected to ground (node 0) and its cathode (pin 2) connected to node 3, and not the way it was in the above wiring list.

By the time you discovered this, you probably have parts roughly placed and maybe even some tracks routed; all a bit bodgily, but still far too nice to spoil by starting again from scratch, for an error which is literally just two wrong bytes.

Fortunately, BCP provides a crude API for some functions in the maths, database and graphics libraries.  And this is enough to help us find out exactly which two bytes in memory we need to alter to correct the wiring error!

Type **Q**  (or any other unrecognised command)  to exit the design program and get back to a BASIC prompt, and press CTRL+L to clear the text window so you can see what is going on.  (You can even press CTRL+Z, CTRL+L to go full screen, if you like.  On a Model B in MODE 5, it might be more readable without the design in the way.)

**Throughout the following, you will have to make appropriate substitutions based on whatever you want to correct in your own wiring list!**

First we need to go back and find the position of the miswired part in the wiring list (which is indexed starting from zero; in this case ZD1 happened to be the seventh part, so it will be number 6). Enter
```
A%=6:CALLselect_part
```
Now we have selected part 6 in the wiring list, which we think is ZD1; but we can make sure by entering
```
CALLdisp_desr
```
to display the designator of the currently selected part.  It should display "ZD1".  Note it will not start a new line, so the prompt will move to the right.  (If you see anything different from what you are expecting, try a different value of A% and `CALLselect_part` again.)  Enter
```
P.~FNpeek(wlb)
```
This should display a 4-digit hex number; mine said 22BA so that's what I will use here, but change it to whatever yours said.  That is the base address of the wiring data for the currently selected part, i.e. ZD1.  Enter
```
P.?&22BA,?&22BB
```
to see the current contents of that address and the following one; the screen will show two numbers, which should be 4 and 0.  (Again, stop and think if you see anything different from what you were expecting.)  These are the node numbers for the pins of ZD1, in order.  So now all we need enter is
```
?&22BA=0:?&22BB=3
```
to connect pin 1 to node 0 and pin 2 to node 3, as they should be.  Lastly press _f1_ to restart the program, enter **D** to redraw the design; and **S**ave the modified design. Enter **R ZD1** if you like, to prove that the wiring list has been changed.