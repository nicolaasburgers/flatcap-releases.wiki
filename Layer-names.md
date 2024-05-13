## Overview

FlatCap parses layer names and reads the settings file to obtain all the non-geometric information needed to create 3D polysurfaces representing the post-milling result.  Some of this information can be expressed in the layer names only, some can be expressed in either with the information in the layer names taking precendence, and some can currently only be expressed in the settings.json file.

For all the layer formats below, the depths are currently assumed to be from the top surface.

These aspects of FlatCap's implementation are currently fixed and not able to be altered through the settings file nor layer names:
- Profile and pocket lines are boundaries of the material affected by milling
- Engraving lines are centre lines for the bit
- for all deep cuts, where the top of the cutting edge is beneath the top surface of the stock material, FlatCap will create a channel from the top surface down to the top of the cutting edge; the width of this is the width of the bit at the top of the cutting edge
- for bits which are wider at the bottom of the cutting edges than the top (currently this is only true for the dovetail), a "well" is created at the start and end of the engraving lines; the diameter/width of this is the diameter of the bit at the bottom of the cutting edge
- the geometry of the cutting bits are set by a subset of the Carbitool range and cannot be changed at this stage; this will be changed in due course, and the details on these are in the section below

### Supported layer name formats

#### Profile cuts
There are currently just two recognised names for profile cuts, one for each purpose:
- `Profile outside`: lines on this layer mark the outline of the whole piece
- `Profile inside`: lines on this layer draw the outlines of any holes/full-depth penetrations of the piece

For both of the above, they are boundary lines, not centre lines for any toolpaths.  All lines on these layers must be closed.
The `Profile inside` lines are effectively full-depth pockets.

#### Pockets
Pockets are milled depressions in the stock (relative to the top surface) with a straight walls around the edge.  The lines on pocket layers represent the borders of these areas, not any centre lines for any toolpaths.

The format for pocket layers is:
- `Pocket __mm depth` - where the __ is replaced with an number between 0 and the stock thickness

Examples:
- `Pocket 12mm depth`
- `Pocket 4.5mm depth`

#### Straight bit engravings
The default diameter of a straight bit is set in the settings file (if present, otherwise it's 6.35mm) and can be overridden in the layer name.

The formats for straight bit layers are:
- using default diameter: `Straight bit __mm depth` or `Engraving __mm depth` where __ is replaced with a number between 0 and the stock thickness
- with diameter override: `__mm Straight bit __mm depth` or `__mm Engraving __mm depth` where the first __ is replaced with a positive number and the second __ replaced with a number between 0 and the stock thickness

Examples:
- `Engraving 6mm depth`
- `8mm Straight bit 10mm depth`

#### Fillet/roundover and roundnose engravings
These both have cutting edges which themselves have a radius.  This is specified in the layer name at the start after an `R`.

The format for roundnose bit layers is:
- `R__ Roundnose __ depth` where the first __ is replaced with a positive number and the second __ replaced with a number between 0 and the stock thickness

The format for fillet/roundover bit layers is:
- `R__ fillet __ depth` where the first __ is replaced with a positive number and the second __ replaced with a number between 0 and the stock thickness

Examples:
- `R3.2mm fillet 2mm depth`
- `R5mm roundnose 5mm depth`

#### V-bit/Chamfer engravings
Currently, there is a hardwired rule for the geometry of these bits (this will likely change in the future) where bits with 11.25, 15 and 30 degrees (off vertical) have a 0.5mm gap between the cutting edges at the bottom of the bit, but all other bits are assumed to have no gap at the bottom (i.e. converge to a tip).

Note that all angles are assumed to be in degrees.

The format for v-bit/chamfer bit layers is:
- `__deg fillet __mm depth` or `__deg v-bit __mm depth` where the first __ is replaced with a number between 0 and 90 and the second __ replaced with a number between 0 and the stock thickness

Examples:
- `30deg fillet 10mm depth`
- `45deg v-bit 14.5mm depth`

#### Dovetail engravings
Dovetail engravings is currently assumed to have cutting edges 15 degrees off the vertical and have a maximum cutting height (along vertical) of 13.5mm.  The bottom width is not fixed but can only be specified in the settings file, not in the layer name.

The format for dovetail bit layers is:
- `Dovetail engraving __mm` or `Dovetail engraving __mm depth` where __ is replaced with a number between 0 and the stock thickness

Examples:
- `Dovetail engraving 10mm`
- `Dovetail engraving 15.2mm depth`