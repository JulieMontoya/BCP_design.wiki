A collection of mathematical routines called from elsewhere in the program.

**mult16** -- 16-bit multiply.  Multiplies 16-bit multiplicand at `mulA` by 16-bit multiplier at `mulB`.  Places 32-bit product at `product`.  Preserves X on stack, does not touch Y.

**add16** -- 16-bit clear carry and add.  The address given by wkspace+X contains the augend initially, which will be replaced by the sum.  The address given by wkspace+Y contains the addend.  On exit, both X and Y will have been increased by 2 from their initial values.  The Z, C, N and V flags will be correct for the addition.

**adc16** -- alternative entry point immediately after the initial CLC, in case it be desired to preserve the carry flag e.g. for the upper 16 bits of a 32-bit value.

**sub16** -- 16-bit set carry and subtract.  The address given by wkspace+X contains the minuend initially, which will be replaced by the difference.  The address given by wkspace+Y contains the subtrahend.  On exit, both X and Y will have been increased by 2 from their initial values.  Z, C, N and V will be correct for the subtraction.

**sbc16** -- alternative entry point after the initial SEC.