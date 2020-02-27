**Aperture** On a mechanical photoplotter, light is shone through an aperture and focused onto the film, exposing it and leaving the shape of the aperture in the finished design.  For component pads, apertures are "flashed" by turning the light on and off again without moving the film.  To draw tracks and silkscreen outlines, the film is moved while the light is on, leaving a trail exposed behind it.  Modern photoplotters emulate this behaviour using a laser beam which can be precisely focused to a tiny spot on the film.

**D-Code** A code which specifies an aperture on the photoplotter.  Historically only D10-D29 and D70-D73 were available.  Modern laser photoplotters are not so restricted.

**Footprint** The copper pads, silkscreen outline and bounding box for a component.  Components in the same package may share the same footprint.

**Gerber File** An output file for manufacturing.  It contains instructions to draw one layer of the design on a photoplotter, including the specifications of apertures used in a machine-readable format for modern photoplotters.

**Postscript File** An output file suitable for laser printing.

**Silkscreen** A printed layer on the board with the outlines of components.

**Solder Mask** A coating  (traditionally, usually green, but nowadays black, blue, white and red are common)  on the board with a lesser affinity for solder than the bare board material.  Gaps in the solder mask correspond to the component pads.


Gerber and Postscript output files can be compared to a fairground-organ book and a MIDI file of the same song:  all the same notes, instrument sounds and timings are there, but represented in a different form; either palpably as slots in cardboard, or invisibly as zeros and ones in a computer's memory.  BCP's design file can be thought of as the full concert score for all the instruments in the orchestra:  all the information required to produce any individual player's piece  (corresponding to one of the output files),  in yet another different form  (sheet music; or a representation that BCP finds easiest to work with).