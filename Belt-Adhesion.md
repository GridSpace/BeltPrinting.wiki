## Nothing Sticks

_Filament curls or simply fails to adhere at all to the belt_

1) nozzle is too close or far from belt - run calibration loop
2) heated bed is warped - dismantle and test with straight edge
3) filament isn't compatible with belt - this is a thing
4) extrusion factor is off and needs calibration
5) silicone sock is interfering and hitting the belt

## Part Separation

_The print head is pushing the part or the part is coming loose_

1) extrusion factor is too high (pushing part)
2) heated bed is warped leading to part rocking
3) belt is not tight enough making #1 and #2 worse
4) print is oozing because retraction is insufficient or bowden couplers are failing

## Bed Leveling & Belt Offset

1. Video Guides ([Y Endstop](https://www.youtube.com/watch?v=3c2PW5GNZrE) & [Bed Leveling](https://youtu.be/CvUnHj6OMWo))
1. Grab a sheet of printer paper.
1. Auto home the printer.
1. Raise the nozzle 1mm with manual controls.
1. Insert paper between nozzle and belt.
1. Lower the nozzle 1mm with manual controls.
1. Adjust the bed height until you feel friction between the paper and the nozzle.  You should be able to pull the paper out without tearing it but when you push the paper it bends rather than slides.  Don't over think this, but if in question go slightly looser rather than tighter.
1. Make sure the hot-end sock (rubber cover) isn't in the way.
1. Lock the height on the bed and make sure the paper fit remains the same.  (Sometimes tightening the locking knobs impact the leveling knobs.)
1. Repeat the process with print nozzle on the other side of the bed. (CR-30 far X is 220, but 200 is fine)
1. Verify the gap is correct by checking it with the print nozzle at a middle X (CR-30 mid-X is 110).
1. On the printer go to configuration --> advanced --> set home offsets (Assuming Marlin firmware).  Save settings.
1. Do test prints using a belt offset.  Start at -0.1.  Check adhesion.  If that doesn't work try -0.2, etc.  If you get past -0.5 and the print still won't stick ... well, something else is the problem.
1. Fine tune belt offset.  In theory you can get it to the nearest 0.025mm.
1. Once you have found the best belt offset, auto home the machine.
1. Go to manual controls and lower the Y of the nozzle by the optimal offset.  (In my case this is -0.3).
1. Repeat setting the home offsets (configuration --> advanced --> set home offsets.  Save settings.)
1. Repeat your test, but make sure the belt offset is now 0.  (If you don't you will double the offset and that would be bad.)

Notes:
* If you are having trouble look at the bottom of the model.  The bottom should have some texture transferred to it.  If the layers lines are obvious and shiny then the nozzle is probably too high.
* The shape of the nozzle is important, if the brim around the nozzle is too wide, then the nozzle is pushing the belt down and the filament is never getting close enough to the bed to adhere.  ([Video](https://youtu.be/IzN3miVtRR8))
* Assumes the printer is running recent Marlin firmware (2.0.9.1 as of these instructions.)

## Loop Leveling

Recent Marlin and Klipper firmwares support the `M808` loop command. This allows for ranges of GCode to be repeated. In Klipper, this only works for files printed via the pseudo-SD method.

Taking advantage of this, there is a [Looping Level GCode](https://github.com/GridSpace/BeltPrinting/blob/main/gcode/leveling-repeat.gcode) available that continuously prints lines left and right on the bed allowing you to manually adjust the bed level knobs until it adheres properly across the entire belt.

This is a fine-tuning step that allows for visual and immediate feedback on your leveling.