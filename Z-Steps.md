## Tuning Z Steps

No two belt printers come from the factory with properly tuned belt Z steps. This is because no two belts are identical nor are they tensioned identically. Improperly tuned Z steps can mimic under or over extrusion and often results in belt adhesion issues.

The basic steps for tuning are:

1. print [a calibration slab](https://storage.googleapis.com/static.grid.space/stl/100x20x5.stl)
2. measure the length of the slab
3. calculate the ratio of desired to actual length
4. modify z-steps to fit (firmware specific)
5. re-run these steps until the print length is 100%

In most slicers, you can start with a basic cube and re-scale it to make a suitable test slab. The size typically used for belt printing is 100mm long (Z) by 20mm wide (X) and 5mm tall (Y). There are also [pre-made STLs](https://github.com/GridSpace/BeltPrinting/blob/main/models/100mm-calibration.stl) of test slabs available.

## Example

If you print a 100mm slab and the printed slab is measured at 98.4mm, then your Z steps are too small by a factor of 0.984 -- In Marlin, for example, you would take your existing Z steps and multiply by (1 / 0.984) to get your new Z steps setting.