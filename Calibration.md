Calibrating this printer can be pretty tricky so I'll cover the basics here.  Better description of all the steps are found [here](https://www.facebook.com/groups/mpminideltaowners/permalink/2058169440865198/?hc_location=ufi) and [here](https://www.facebook.com/groups/mpminideltaowners/permalink/2186865287995612/) and [here](https://www.reddit.com/r/mpminidelta/comments/7y4a6t/initial_setup_of_mp_mini_delta_3d/).  All principles are the same, with the exception to mesh leveling, and the additional delta rod lengths, delta angles, and delta height, all of which are new to this firmware.
Before starting issue `M503` to see what your current settings are.  Before beginning you should zero out `M666`, `M206`.  
**Steps per mm**
Check the values from the stock firmware before flashing.  You want to use the values from [this table](https://www.mpminidelta.com/howto/steps_per_unit_mm) depending on which revision of the hardware you have.
**M665/M666 Delta parameter calibrations**
All delta adjustments are done by probing various points along the print bed.  The arrangements and coordinates of the towers are like this:

```
     T3            T3:(X0,Y50)
     |
     |
     |
     C             C:(X0,Y0)
    / \
   /   \
  /     \
 /       \
T1       T2        T1:(X-43.3,Y-25) T2:(X43.3,Y-25)
```
The first calibration requires probing these 4 points and adjusting the M666 Delta Endstop values.  G29 P1 no longer does this for you, so you will need to probe these points manually using the following script:
```gcode
G28 ; home
G1 Z15 F6000; go to safe distance
G30 ;probe center
G1 X-43.3 Y-25.0 ; go to tower one
G30 ;probe tower 1
G1 X43.3 Y-25 ; go to tower two
G30 ;probe tower 2
G1 X0 Y50 ;go to tower 3
G30 ;probe tower 3
```

Mesh bed leveling ignores the P0-5 / C parameters that the stock firmware uses. Instead, calling G29 will run a mesh leveling grid over a 7x7 area between -45 to 45mm on the X and Y axes in 15mm increments. Points outside the probeable radius on the print bed will be extrapolated based on probed values. This mesh grid is persistent, and saved/loaded by M500/M501. This means that you should probably not run G29 on startup for every print. Instead, your startup g-code only needs a G28 command at the top and the restored mesh grid should take care of the rest. If you find the initial height is off, then you should adjust the M665 H parameter manually to compensate. The Z parameter for G29 is still valid, but the better way is to use the M851 Z<probe offset> command to compensate for the switch travel of the bed. On my printer I use a value around -0.5mm. YMMV

Mesh bed leveling points can be retrieved and edited directly using the M421 command. This is extended by the standard Marlin g-code in the following ways:

M421 <no parameters> : displays the current mesh

M421 C : clears the current mesh

M421 E : re-extrapolates the non-probeable points on the mesh using the actual probe points. It is required that you set all of these points to 0.0 manually

M421 I<X Index> J<Y Index> Z<Value> sets the mesh value at I,J to the Z value

M421 I<X Index> J<Y Index> Q<Offset> adjusts the mesh value at I,J up or down by Q offset

Editing of the mesh bed level is required to account for some of the peculiarities of this printer and non-linearities of the bed leveling switches. I strongly recommend doing a paper test at each of the probe points to verify the switch values. In some instances (especially opposite the delta towers) the variation can be as much as 0.2-0.3mm which can throw off the first layer on large prints.

M665 delta parameters now includes parameters for adjusting delta height (the distance from the Zmax home position to the bed, the Zmin position in mm), individual rod length (X,Y,Z: adjustments are added to the nominal length in mm), individual tower angles (A,B,C: adjustments to the tower angles in degrees, sum of all three should be 0)