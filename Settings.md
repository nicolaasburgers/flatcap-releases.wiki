## Overview
The settings file is optional and the plug-in will work without it, but it will not work with a malformed settings file.  The path for this file is fixed at: `%appdata%\FlatCap\settings.json`.

## Contents
The file is a JSON file containing key/value pairs, which are all optional.  Note that some fields which might be obvious inclusions, like dovetail angle, are currently missing and will likely be added in the future.

#### IsDebug
If this is true, the default debug setting is true.  Running `FlatCapToggleDebug` overrides this once it's loaded, but the value here is the initial value.

#### LayerProfileOutsideName
This is the name of the layer containing all curves which essentially show the outlines of the finished pieces.

#### LayerProfileInsideName
This is the name of the layer containing all curves which essentially are the boundaries of the holes/penetrations (all the way through the stock material) in the pieces.

#### DovetailBottomRadius
This is the radius of the dovetail bit (currently fixed at 15 degrees) at the bottom (widest point) of the bit.

#### StraightBitDiameter
This is the diameter of the straight bit used for profile cuts.

#### TrackingConsent
This signifies whether basic tracking information is to be sent to the author to help with community engagement and evolving this plug-in.  It is set to true by default but can be turned off by adding this and setting it to false in the settings file.  Refer to the Telemetry page for more information about the tracking data sent.

#### UserAccessKey
Adding this to the settings file with a valid value enables FlatCap to access the server and run CncSimEx commands and components.  Though not strictly secret, the keys are intended to be used by a single person, in good faith.  More information can found on the Server page.