A collection of mathematical routines called from elsewhere in the program.

**mult16** -- 16-bit multiply.  Multiplies 16-bit multiplicand at `mulA` by 16-bit multiplier at `mulB`.  Places 32-bit product at `product`.  Preserves X on stack, does not touch Y.

**add16** -- 16-bit clear carry and add.  The address given by wkspace+X contains the augend initially, which will be replaced by the sum.  The address given by wkspace+Y contains the addend.  On exit, both X and Y will have been increased by 2 from their initial values.  The Z, C, N and V flags will be correct for the addition.

**adc16** -- alternative entry point immediately after the initial CLC, in case it be desired to preserve the carry flag e.g. for the upper 16 bits of a 32-bit value.

**sub16** -- 16-bit set carry and subtract.  The address given by wkspace+X contains the minuend initially, which will be replaced by the difference.  The address given by wkspace+Y contains the subtrahend.  On exit, both X and Y will have been increased by 2 from their initial values.  Z, C, N and V will be correct for the subtraction.

**sbc16** -- alternative entry point after the initial SEC.

All the main working variables are organised together in page &A.  Many operations take a "source" and "destination" address within this workspace in X and Y, or sometimes an address of a single argument.

## PROGRAM OUTPUT

When the program is `RUN`, it assembles the maths library code in memory.  After a silent first pass, the assembler code is displayed on screen; press the SHIFT key to allow it to scroll.  When the code is finished assembling, the program displays  (but does not execute)  a *SAVE statement with the correct starting address, length, execution address  (aimed at the first `RTS` instruction)  and reload address, and another similar statement for the variable workspace; then halts with a `STOP` statement.  Use the cursor up and COPY keys to copy the `*SAVE` commands.  Then resume execution with `GOTO ERL+10`.  This will generate a `*SPOOL` file on disk containing BASIC statements to initialise variables corresponding to the entry points within the machine code.  This can then be read with `*EXEC` into any subsequent programs which make use of the maths subroutines.

## MAGIC NUMBERS

25802 = &64CA : Multiply a number of hundredths of a millimetre by this to get a 32-bit product; the upper 16 bits of the product are the equivalent amount in thousandths of an inch.  

The important maths is: 25802 * 254  (hundredths)  DIV 65536 = 100  (thousandths).  It's accurate  (for multiples of 2.54mm. / 0.1in.)  up to 327.66mm., which is almost as high as BCP's maths routines can go.

