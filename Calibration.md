Calibrating this printer can be pretty tricky so I'll cover the basics here.  Better description of all the steps are found [here](https://www.facebook.com/groups/mpminideltaowners/permalink/2058169440865198/?hc_location=ufi) and [here](https://www.facebook.com/groups/mpminideltaowners/permalink/2186865287995612/) and [here](https://www.reddit.com/r/mpminidelta/comments/bzm1s2/updated_mpmd_calibration_guide_and_faq/). All principles are the same, with the exception to mesh leveling, and the additional delta rod lengths, delta angles, and delta height, all of which are new to this firmware.

All calibration commands are issued through a terminal program such as Octoprint, Repetier-Host, Pronterface, or a simple terminal program such as Putty or screen.  You will need to plug in a USB cable to your printer to send g-code commands.

Before starting issue `M503` to see what your current settings are.  Ideally you should have saved a copy of the settings from your stock firmware before updating to Marlin4MPMD.  You can use these settings as a starting point, with the exception of the M301 and M304 PID settings.  These are not comparable to stock firmware.  Before beginning you should zero out `M666 X0 Y0 Z0`, `M206 X0 Y0 Z0` and `M421 C`

**Note:** Some Mini Deltas come with motors with the opposite polarity to the ones this firmware was originally written for. Please be sure to run `M503` on the *stock* firmware *before* you flash Marlin4MPMD and note whether you see `Invert axis: M562 XYZE`. If so, you will most likely have to rewire your printer to swap the polarity of the motor connections. Please see [this issue](https://github.com/mcheah/Marlin4MPMD/issues/33) for more details.

**IMPORTANT CALIBRATION NOTE**<br/>
**Fixed in 1.3.3**<s>
EEPROM is not currently implemented on this firmware.  Instead using `M500/M501` writes/reads to a special script on the SD card of your printer (M_CFG.G) that is read on startup of the printer.  This means that if you do not have a correctly formatted SD card inserted when saving/loading settings, all of your hard work calibrating will be lost.  This also means that if you switch SD cards frequently, this same M_CFG.G file must be present on every SD card, and that if you swap cards between machines settings may be misconfigured or overwritten inadvertently.</s>

## Steps per mm
Check the values from the stock firmware before flashing.  You want to use the values from [this table](https://www.mpminidelta.com/howto/steps_per_unit_mm) depending on which revision of the hardware you have.

For pre-v43 printers with 8x stepper drivers, use: <br />
`M92 X57.14 Y57.14 Z57.14 E48.50` <br />
For v43+ printers with 16x stepper drives, use: <br />
`M92 X114.28 Y114.28 Z114.28 E97.00` <br />

## M665/M666 Delta parameter calibrations
All delta adjustments are done by probing various points along the print bed.  The arrangements and coordinates of the towers are like this:

```
     T1            T1:(X-43.3,Y-25)
     | IIIP
     |
     |
     C             C:(X0,Y0)
    / \
   /   \
  /     \
 /   !   \
T2  LCD   T3      
T2:(X-43.3,Y25) T3:(X0,Y50)
```
The first calibration requires probing these 3 points and adjusting the M666 Delta Endstop values.  G29 P1 no longer does this for you, so you will need to probe these points manually using the following script:
```gcode
G28 ; home
G1 Z15 F6000; go to safe distance
G30 ;probe center
G1 X-43.3 Y-25 ; go to tower one
G30 ;probe tower 1
G1 X43.3 Y-25 ; go to tower two
G30 ;probe tower 2
G1 X0 Y50 ;go to tower 3
G30 ;probe tower 3
``` 
This will produce a bunch of output to the terminal window, but the lines that are of interest of are:
```
Recv: Bed X: 0.00 Y: 0.00 Z: -0.03
Recv: Bed X: -43.30 Y: -25.50 Z: 0.19
Recv: Bed X: 43.30 Y: -25.50 Z: 0.12
Recv: Bed X: 0.00 Y: 50.00 Z: 0.24
``` 
**New in 1.3.3**
Automatic probing of the three tower points and the center point can be done using `G33 V3 D R<radius>`.  This will print the probe offsets for all 4 points without changing any settings.  This is a convenient way to tweak the `M665/M666` settings manually
### M666 Delta Endstop Calibration
We will ignore the center point for now, instead, the goal is to make the three points directly in front T1, T2, and T3 to read the same offset value.  You do this by changing the `M666 X<offset> Y<offset> Z<offset>` values in millimeters.  Applying a negative offset to a tower increases the probe value by around 85% of the offset value in mm.  You cannot apply a positive offset to lower the probed value.  This means that you should find the most positive probe value of the three towers (T3 in this case) and try to normalize the other two towers accordingly.  This will take several iterations to get right.  Getting things within 0.03mm or so is probably close enough.  In this example I tried using `M666 X-0.059 Y-0.14 Z0`

**New in 1.3.3**
Automatic calibration of `M666` endstop offsets can be done through the G33 command.  The calibration is done in a very rudimentary and iterative fashion and may require multiple runs for convergence.  It follows the logic described above.

 ``` /**
   * G33: Detailed Z probe, probes 3 towers and center point
   *      uses data to automatically set M666 values on each iteration
   *
   *	  Calibration will measure the probe distances on the three towers
   *	  and try to make them equal to compensate for bed tilt.  Calculation is
   *	  as follows:
   *	  1. Measure all three tower points
   *	  2. Calculate the error from each tower point from the highest tower point
   *	  3. Multiply this error by 1/(Adjustment factor)
   *	  4. Subtract this value from the current endstop value
   *	  5. Adjust all endstops so that the highest point has a endstop adjust of 0
   *
   * Parameters With M666 Auto tune:
   *
   *  R  Sets the radial distance from the center of the bed for the 3
   *     tower probes
   *     Example: "G33 R50"
   *
   *  C  Clears the M666 endstop settings before probing
   *
   *  A  Error adjustment factor. Errors are divided by this factor to determine
   *  	 the next endstop adjust
   *  D  DryRun.  Probes points without altering M666 settings
   *
   *
   * Global Parameters:
   *
   * 	 Prior M666 endstop values saved in endstop_adj are used for this probe
   *
   */ 
   ```

### M665 Delta Radius Calibration
After you have dialed in the three tower values to be fairly close to each other, the next step is to bring the center point in line with the three tower probe values by adjusting the `M665 R<length>` parameter.  Perform the same script as above to probe the three tower points and the center.  Take the average of the three tower values (let's assume 0.24mm for now) and then subtract that from the probe value at the center point.  If you need to bring DOWN the tower values (subtraction result is positive), then you need to increase the `M665 R` value.  If you need to bring UP the tower values (subtraction result is negative), then you need to decrease the `M665 R` value.  You should not make changes more than around 1mm at a time.  Setting too large a radius can result in the print head moving outside the platform and crashing.  You can avoid this by adjusting your points to be closer to the center of the platform.  After completing this calibration you should have all four probed points within around 0.03mm of each other.

### Mesh bed leveling basic procedure
Mesh bed leveling compared to the stock firmware follows the same principles, but is implemented slightly differently.  Stock firmware uses a 3 point triangular probe to extrapolate into a 3x3 square mesh grid.  I am not convinced this is a valid strategy as it leaves a large percentage of the bed unprobed.  The strategy used by Marlin4MPMD instead is to do a more detailed 7x7 29-point probe covering the entirety of the bed at 15mm increments.  This is much more time consuming than running even the maximum 5x5 mesh bed grid allowed on stock firmware, but because it is unlikely to change over time, it is better to fine tune and save/restore a more detailed mesh bed probe than to run on every print.<br/>
This change of strategy means that the P0-5 no longer switch between different size mesh be leveling sizes.  Rather they are split up into the following behaviors:<br/>
`G29 P0`: Runs a single point probe to adjust the delta height, but skips the mesh bed leveling and leaves the mesh bed matrix intact<br/>
`G29 P1`: Skips the single point delta height probe, and runs the full 7x7 mesh bed leveling probe, replacing all previous values in the mesh bed matrix.  This is equivalent to previous versions of Marlin4MPMD.  Because the delta height is not adjusted beforehand, any errors in delta height will instead be accounted for inside the mesh bed matrix itself<br/>
`G29 P2`(default): Runs the single point probe to adjust delta height, followed by the 7x7 mesh bed leveling probe.<br/>
`G29 P<level> Z<offset>`: Runs the G29 probe routine listed above, but applies a Z offset in mm to every point probed.  This is intended to account for the bed switch travel when pressing the probe switches.  A nominal value between 0.3-0.5 is recommended.  This is equivalent to calling `M851 Z-<offset>` (note this value is negative).  Once you have determined the correct value for your printer, it is a good idea to use M851 to adjust for switch travel rather than putting it in `G29` as this value is saved with the `M500` command.  Otherwise you would need different starting g-code for each printer (assuming you have multiple printers)<br/>
`G29 P<level> V<verbose level>`: Runs the G29 probe routine listed above, but prints the probe details to the terminal window to give a more clear idea of what values are being probed.  Very useful to help visualize the mesh bed matrix in comparison to the physical bed locations<br/>
If you are setting a printer for the first time, you should run `G29 P2 V4` to do a full probe of the delta height and the mesh bed leveling.  The V4 parameter will print each point probed to the terminal window.  This should hopefully make it clear how the mesh bed leveling matrix works.  Upon completing the full probe the terminal will print an output similar to this, labeled axes for clarity:<br/>
```
          T1 IIIP             -Y                  T2
      Recv: -0.03 -0.24 -0.37 -0.35 -0.21 -0.01  0.09
      Recv:  0.23 -0.01  0.02 -0.02  0.07  0.08  0.03
      Recv:  0.26  0.21  0.17  0.14  0.23  0.12 -0.08
-X    Recv:  0.14  0.19  0.07  0.04  0.23  0.12 -0.16
      Recv:  0.03 -0.00  0.12  0.22  0.18 -0.13 -0.22
      Recv: -0.19 -0.16  0.09  0.14  0.13 -0.22 -0.44
      Recv: -0.35 -0.09  0.03 -0.03  0.05 -0.06 -0.48
                               +Y T3               !LCD

```
If you correctly set your delta parameters above, hopefully the entire mesh should be close to 0.00, if not the shape can indicate what is going wrong with your printer.  The mesh grid represents a series of offsets spaced every 15mm in the x-y axes of your printer.  Whenever the print head moves, it will interpolate between these calibration values to change the Z height accordingly to account for small amounts of warpage, tilt or other errors in your system.  The mesh leveling matrix stays in memory until the printer is either powered off, a new `G29 P1/2` command is issued, the `M421 C` command is called to clear the matrix, or `M501/M502` is issued to restore values from EEPROM/defaults.  You can view current values at any time by issuing `M421`<br/>
Once you have generated a mesh bed leveling matrix, it is advisable to store it using `M500`.  The next time your printer is powered on, it will automatically call `M501` to restore all calibration values and the mesh bed leveling matrix.  Note that this requires the SD card to present on powerup.  If it is not present on powerup you will need to call `M501` manually.  Adjusting the bed leveling matrix manually will be covered in a later section.

### Calibrating dimensional accuracy
Calibrating some delta parameters can be done somewhat automatically using Z-probe of the printer, but printing dimensionally accurate parts can only be done by printing some test parts.  Cartesian printers typically print a 20mm calibration cube to tweak sizes.  Delta printers instead, require printing a hexagonal shape to tune dimensions.  Calibration prints like [this one](https://www.thingiverse.com/thing:1274733) can be used to adjust the delta rod length by issuing the `M665 L<Length>` command.  The general rule of thumb is that if your print is coming out too large, you should increase the rod length, and if the print is coming it too small, you should decrease the rod length.  There is interaction between delta rod length and delta radius settings, so it is likely you will need to iteratively change one or both to keep things level and the correct size.  If you notice that one side on the hexagonal calibration print is significantly longer or shorter than the others, you can adjust the individual delta rod lengths with the `M665 A<offset> B<offset> C<offset>`.  These values correspond to an offset added to the individual rod lengths of towers 1, 2, and 3 accordingly.  Changing the individual rod lengths may also require adjustment of the individual delta radii using `M665 D<offset> E<offset> F<offset>` as well.  Neither of these settings are really necessary unless something is grossly out of proportion<br/>

### Calibrating skewed prints
If you discover that your prints are coming out skewed in some way such as slightly trapezoidal instead of square, you may need to adjust the delta angle calibrations.  To do so, you will need to print a [test model like this](https://www.thingiverse.com/thing:745523) which points directly at the three towers of the printer.  To adjust the angles for the three towers issue `M665 X<angle offset> Y<angle offset> Z<angle offset>`.  The nominal value for each tower angle is 120deg plus the offset specified.  The sum of X,Y,Z offsets must equal zero.

### Manually editing mesh bed leveling matrix
It is very typical to have more negative values directly opposite from the towers even in a perfectly tuned system.  This is indicative of a mechanical defect systematic to these printers.  It also may be an artifact of the bed tilting slightly when depressing the bed switches.  Whatever the root cause, these errors seem to only be compensated for by adjusting the mesh bed grid.  Editing the mesh bed matrix is done as follows.  Start by displaying the current bed leveling matrix by issuing `M421`.  The outputs can be parsed as follows:<br/>
Each value in the matrix is output as a single floating point number representing the Z-offset at that X-Y coordinate.  Each value is equally spaced 15mm apart.  It can be somewhat difficult to visualize the X-Y axes as they don't line up with the towers.  One way to think of it is that +Y points directly to the tower to the right of the LCD screen and +X points orthogonally from +Y, bisecting the angle between the ! symbol and the tower to the left of the LCD screen.<br/>
Because the bed is circular and not a perfect square, not all locations are actually probeable.  Points that are actually probed are represented by \[brackets\] around the offset.  The other locations are extrapolated based on the numbers around them.  The individual mesh values can be adjusted by indexing using their I,J coordinates.  These are not the actual X,Y coordinates in mm, but rather the integer indexes from 0-6.  See the diagram below for more details.<br/>
```
  I Index     0      1      2      3       4      5     6
            T1 IIIP             -Y,-45mm                 T2
J Index  0  -0.03  -0.24  -0.37 [-0.35] -0.21  -0.01   0.09
         1   0.23  -0.01  [0.02][-0.02] [0.07]  0.08   0.03
         2   0.26 [ 0.21] [0.17][ 0.14] [0.23][ 0.12] -0.08
-X,-45mm 3  [0.14][ 0.19] [0.07][ 0.04] [0.23][ 0.12][-0.16] +X,45mm
         4   0.03 [-0.00] [0.12][ 0.22] [0.18][-0.13] -0.22
         5  -0.19  -0.16  [0.09][ 0.14] [0.13] -0.22  -0.44
         6  -0.35  -0.09   0.03 [-0.03] 0.05   -0.06  -0.48
                                +Y,+45mm T3              !LCD

```

Mesh bed leveling points can be retrieved and edited directly using the M421 command. This is extended by the standard Marlin g-code in the following ways:<br/>
`M421 <no parameters>` : displays the current mesh<br/>
`M421 C` : clears the current mesh<br/>
`M421 E` : re-extrapolates the non-probeable points on the mesh using the actual probe points.  This is necessary after manually editing some probeable points in the matrix
`M421 I<X Index> J<Y Index> Z<Value>` : sets the mesh value at I,J to the Z value
`M421 I<X Index> J<Y Index> Q<Offset>` : adjusts the mesh value at I,J up or down by Q offset

Editing of the mesh bed level is required to account for some of the peculiarities of this printer and non-linearities of the bed leveling switches. I strongly recommend doing a paper test at each of the probe points to verify the switch values. In some instances (especially opposite the delta towers) the variation can be as much as 0.2-0.3mm which can throw off the first layer on large prints.<br/>
In the example above, let's say you were having prints that would lift off the bed directly opposite Tower 3(0,-45).  By moving the nozzle to `G1 X0 Y0 Z0`, you can try to slide a 0.2mm paper business card underneath the nozzle.   If the bed leveling is set correctly, you should not be able to slide the card underneath.  If you then go to `G1 X0 Y0 Z0.2`, you should now be able to slide the business card underneath and have it catch the nozzle very slightly.  If it does not slide underneath, you need to adjust the mesh level at this point _up _0.2mm by issuing `M421 I3 J3 Q0.2`.  If it slides underneath too freely, you can adjust the mesh level at this point _down_ 0.2mm by issuing `M421 I3 J3 Q-0.2`.  By checking the center point first, you can establish a baseline on whether _all_ points need to be shifted by a small amount or just a portion of the mesh grid.<br/>
Now you want to start checking the problem point directly opposite Tower 3(0,-45).  you issue `G1 X0 Y-45 Z0.0`.  You try sliding the business card underneath again.  At Z=0, the card should not slide underneath at all.  If it does, you adjust the mesh grid value _down_ 0.2mm by issuing `M421 I3 J0 Q-0.2`.  You can then go point by point and verify all 29 probeable points on the mesh grid match the result of the paper test.  Once you are done, you need to issue `M421 E` to take the updated mesh values and extrapolate values outside the probeable areas.  Print a test spiral pattern [like this one](https://www.thingiverse.com/thing:1329548) to verify flatness.  If it looks good, then save the values with `M500` and you're done!  Verifying each point may take a lot of work, but hopefully only needs to be done once and will pay off in the long run.