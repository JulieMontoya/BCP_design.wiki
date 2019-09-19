BCP uses several co-ordinate systems internally.

## The Main Grid

The principal co-ordinate system is a space 65536 points by 65536, with X and Y values ranging from -32768 to 32767.  All calculations are performed on this grid, with signed 16-bit integer values.  The point spacing is 0.0254mm. or 0.001 inch.  An old British engineer would call this a "thou", short for "thousandth".  An American engineer would call this a "mil"; but to anyone else, that would sound as though it were short for "millimetre".

## Units

There is a whole mess of units going on here; but you can safely assume that any value with a fraction in it most probably is in millimetres, and any integer most probably is in thousandths of an inch.  There are exceptions; like a "five by point one" capacitor meaning 5mm. diameter with a pin spacing of 2.54mm. = 0.1in.

## The Placement Grid

All components and track vertices are aligned to a "placement grid".  This uses a bit packing scheme to fit a 12-bit X co-ordinate and a 12-bit Y co-ordinate into 3 bytes, giving a space 4096 points by 4096.  If we use a grid spacing of 0.127mm., this allows a space 520.192mm. by 520.192mm or 20.48in. by 20.48in., which fits well into the main grid.

## The Viewport

The **viewport** is the area within the co-ordinate system that is visible on screen.  We create a temporary co-ordinate system relative to the bottom left corner of the viewport; then scale this to logical screen pixels when plotting.

## Footprints

Footprints use a 1 thou grid, with all co-ordinates relative to the component centre.  The pin co-ordinates use this grid directly. The "silkscreen outline" portion of a footprint uses a robbed bit from each co-ordinate to store a **plot mode** for each vertex.  The packing scheme works by shifting the low byte one bit to the right with a `ROR` instruction and one of the plot mode bits in the carry flag; when we unpack, we do an `ASL` on each low byte in turn to realign the bits properly, and the plot mode bit is caught in the carry flag where we can `ROL` it into a pre-zeroed memory location.  