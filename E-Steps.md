## Tuning E Steps

E Steps in your printer's firmware controls the amount of filament your extruder will push for every millimeter asked for my GCode. If the value is too low or too high, it will be difficult to obtain proper looking prints and you will likely have adhesion difficulties. While you can compensate for this somewhat with slicer settings, it often affects so many possible variables that it is neither preferred nor realistic.

The easiest method for tuning E steps with bowden drives are

1. load filament until it reaches the nozzle
2. snip the filament flush with the bottom of the extruder
3. back out 100mm of filament
4. snip the filament flush with the bottom of the extruder
5. measure filament using calipers
6. calculate the ratio of filament ejected vs desired
7. update E-steps and start at step 2

Look at [[Z-Steps]] for how to make the adjustment calculation

[Here is a video](https://youtu.be/iiqVbjOao_g) demonstrating this method

Backing out the filament can be done from the control panel on the front of the printer or through a gcode sender like OctoPrint or Pronterface. The printer must be pre-heated or extruder moves will disabled. The command to send will be something like:

`G0 E-100 F300`