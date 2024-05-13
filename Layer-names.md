## Overview

FlatCap parses layer names and reads the settings file to obtain all the non-geometric information needed to create 3D polysurfaces representing the post-milling result.  Some of this information can be expressed in the layer names only, some can be expressed in either with the information in the layer names taking precendence, and some can currently only be expressed in the settings.json file.

For all the layer formats below, the depths are currently assumed to be from the top surface.

These aspects of FlatCap's implementation are currently fixed and not able to be altered through the settings file nor layer names:
- for all deep cuts, where the top of the cutting edge is beneath the top surface of the stock material, FlatCap will create a channel from the top surface down to the top of the cutting edge; the width of this is the width of the bit at the top of the cutting edge
- for bits which are wider at the bottom of the cutting edges than the top (currently this is only true for the dovetail), a "well" is created at the start and end of the engraving lines; the diameter/width of this is the diameter of the bit at the bottom of the cutting edge

### Supported layer name formats

#### Profile cuts

#### Pockets

#### Straight bit engravings

#### Chamfer/v-bit/bevel engravings

#### Roundnose and fillet/roundover engravings

#### Dovetail engravings