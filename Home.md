# What is FlatCap?
FlatCap is a combined plug-in for [Rhino 3D](https://www.rhino3d.com/) and [Grasshopper](https://www.rhino3d.com/features/#grasshopper) which can interpret a set of curves, on specifically-named layers, as 2.5D CNC machine operations and simulate the end result of milling from stock material as 3D polysurfaces.  It consists of 5 Rhino commands and 4 Grasshopper components.

The Rhino FlatCap plug-in contains these commands:
- `CncSim`: from a selected closed line on a layer called 'Profile outside', reads all pocket and inside-profile curves inside/around the edge of that line, interprets them as 2.5D CNC router machine operations and generates a 3D polysurface representing the post-milling end result and positions it in-place (directly above the curves)
- `CncSimEx`: extended version of `CncSim`; does the same thing but also recognises any engraving lines found and calls the FlatCap Rhino Compute server to perform the simulation before returning it to Rhino and pasting it in place.  This only works if there has been a user access key saved - refer to elsewhere in this documentation for more information
- `FindInternalCorners`: for a given inside/outside orientation and set of curves which together form a closed loop, prints coordinates of points near intersections where dogbone corners would be necessary
- `Dogbone`: for a given pair of curves which intersect at a point (which is an end point of both), draw dogbone curves
- 'FlatCapToggleDebug': toggles the internal setting which, when true, causes debug information including curves, breps, planes and points generated during processing to appear on sublayers of a layer called `Debug`

The Grasshopper FlatCap plug-in contains these components:
- `CncSim`: the Grasshopper equivalent of the 'CncSim' Rhino command
- `CncSimEx`: the Grasshopper equivalent of the 'CncSimEx' Rhino command which only works if there has been a user access key saved - refer to elsewhere in this documentation for more information
- `FindInternalCorners`: the Grasshopper equivalent of the `FindInternalCorners` command but returns a set of points near to intersection points rather than a text print-out of the coordinates
- `Dogbone`: Grasshopper equivalent of the `Dogbone` Rhino command


# What problems does it solve?
## Difficulty with refining of designs to prepare them for manufacture
When designing for 2.5D CNC routing, most designers start with ideal 3D pieces and then, while using CAM tools, extract the edge and engraving lines to define machine operations and have the CAM tool generate a 3D simulation of the end result, at which point they go back and alter the 3D design piece, and so on.

For at least some applications, and especially if you naturally find yourself thinking in machine operation terms as you design anyway, this isn't the optimal way.  FlatCap offers a way to create the design objects by enabling designers to draw curves (on layers with certain naming conventions) representing machine operations and then simulating that data to create 3D polysurfaces representing the post-milling end results.

## Needing CAM tools to verify data for machine operations
If a designer doesn't have access to a CNC router themselves, it would be inefficient for them to acquire CAM tools and pay for the full set of functionality they offer when they essentially only need to access the simulation capability.  FlatCap offers that to designers outside of CAM tools.

# How does it work?
## Overview
FlatCap essentially interprets the curves and the information in the layer names to construct 3D polysurfaces representing the void that the router bit makes during milling, and subtracts them from an 3D extruded stock object.  

Since the engraving lines are more complex than pockets and since there are plans for further expansion of related functionality in the future, this simulation work for engraving lines is performed by a Rhino Compute server set up for the FlatCap plug-in.  A user access key must be obtained (by posting on the discussion board or contacting the author) and saved in `%appdata%\FlatCap\settings.json` before this is possible.

> Note: the `settings.json` file will often exist even without a user access key, since it's also the place where all non-default values for supported fields are stored, such as straight bit diameter and dovetail bottom radius.

# Principles guiding its design
1.  To ensure the designer is efficiently gaining useful information pertinent to the design, the plug-in should only require the essential kinds of machine-related data to be encoded in the curves, layer names and settings file
2.  To ensure maximum accuracy and small data size, avoid meshes and create 3D polysurfaces (B-reps) instead
