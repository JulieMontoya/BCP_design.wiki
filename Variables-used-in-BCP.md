## Zero Page

The machine code portion of BCP has to co-exist with a BASIC program, so only the safe locations &70 to &8F are used.

Locations &80-&8F have well-defined uses; they are used as the bases for various ` (ZP),Y` instructions.
Locations &70-&7F are more random, used for general temporary storage  (often: as temporary storage for the aforementioned Y register).

LOCATION | NAME | USED FOR                                                    | ROUTINES
---------|:----:|-------------------------------------------------------------|-------------
&70-&71  |  -   | Vector for jump to pad shape plotting routine; plotbuf base | Pad plotting
&72      |  -   | Pad shape                                                   | Pad plotting
&73      | sgn  | Negative flag                                               | Division
&74      | pci  | Packed Co-Ordinate Index                                    | Pad selection
&75      | wli  | Current circuit node                                        | Node search
&76      |      | Topside pad style                                           | Pad selection
&77      |      | Underside pad style                                         | Pad selection
&78      | nod  | Current circuit node | 
&79      |      |  | 
&7A      |      |  | 
&7B      |      |  | 
&7C      | fit  | Indicates whether or not selected point is within box       | Box test
&7D      |      |  | 
&7E      |      |  | 
&7F      |      |  | 
&80-81   | fpb  | Footprint base                                              | 
&82-83   | ssb  | Search string base                                          | 
&84-85   | cbb  | Card buffer base                                            | Input parsing
&86-87   | pcb  | Packed co-ordinates base                                    | graphics library
&88-89   | plb  | Parts list base                                             | 
&8A-8B   | wlb  | Wiring list base                                            | 
&8C-8D   | bxb  | Box base                                                    | 
&8E-8F   | ptb  | Point base                                                  | 

The locations plb and wlb store the addresses parts list and wiring list entries for the selected component.  If we need its footprint, fpb gets loaded with the address of the footprint, obtained from the parts list.