Because there are a great number of subtle (and not-so-subtle differences) between the behavior of the stock firmware and the Marlin4MPMD firmware, this is intended to be a compendium of potential changes/issues.  If your issue is not listed here, please add it to the [github issues](https://github.com/mcheah/Marlin4MPMD/issues) page or post on the [MPMD facebook group](https://www.facebook.com/groups/mpminideltaowners/)

***
**1. What's the story with the two firmwares, which one should I use?**

The stock power supply is underrated for the current drawn from both bed and hot end heaters.  If you attempt to heat both at the same time, it will trigger a thermal shutdown of the power supply and reboot the board.  I developed a special firmware to prevent this situation to allow use of the stock 5A power supply. If you have upgraded to a 10A power supply, use the "firmware_10ALimit.bin" file to allow faster heating and a higher max bed temperature. Otherwise, use the "firmware_5ALimit.bin" file, which should still heat the bed faster, but will respect the 5A limit of the power supply.

**Added 1.2.2** Users with a stock firmware version greater than v43 should use the _v43+ binaries, as these update the default `M92` steps per mm values.  Although the printer should now detect and re-configure if it detects misconfigured `M92` values
**Added 1.3.3** There's a special fastSPI.bin file that provides support for 16x SPI clock speeds which can provide faster transfer speeds to SD card.  This requires resoldering a connection on your mainboard and will not work on stock printers.  Message me on gitter if you want more details

**2. My PID settings from before are not acting as expected, what gives?**

The the PWM for the heaters is handled differently from the stock firmware.  I changed the PWM frequency for both bed and hot end to be 7.8125Hz, which should provide better regulation than what Malyan was using.  As a result, the PID values need to be updated for use with my firmware.  My default values seem to work well for the stock hot end:

`  #define  DEFAULT_Kp 20
  #define  DEFAULT_Ki 1.60
  #define  DEFAULT_Kd 56.77`


Use [M303 S\<TEMP\> C\<CYCLES\>](https://www.reprap.org/wiki/G-code#M303:_Run_PID_tuning) to auto-tune the PID settings for the hot-end.  Be careful with the autotune, as it will overshoot your set-point.  Don't set the temperature too high or you run the risk of burning the PTFE in your heatbrake.
Use [M303 E-1 S\<TEMP\> C\<CYCLES\>](https://www.reprap.org/wiki/G-code#M303:_Run_PID_tuning) to auto-tune the PID settings for the bed.
Use [M301](https://www.reprap.org/wiki/G-code#Marlin) to set these values for the hot end and and [M304](https://www.reprap.org/wiki/G-code#M304:_Set_PID_parameters_-_Bed) to set the appropriate values and [M500](https://www.reprap.org/wiki/G-code#M500:_Store_parameters_in_non-volatile_storage) to save them.

You can automatically apply PID values post auto tune by adding the `U1` parameter to the end of your `M303` command.

**Fixed as of 1.2.2**


<s>**3. The LED turns red on startup, does this mean the bed switch is stuck on?**
The printer has an RGB LED on the board that can be controlled by software.  The bed switches do not turn red when activated anymore.

* <s>Red : normal operation, this is set when the printer starts up</s>
* Red : normal operation, this is set when the bed switches are depressedp</s>
* White flashing : this indicates the bootloader is re-flashing the firmware.  To prevent this from happening, delete firmware.bin from the SD card manually, or issue `M30 firmware.bin`
* green flashing irregularly : this is a status indicator to show that printer has data to send to the PC
* green solid : the printer is waiting for a PC connection.  Start a connection with octoprint, pronterface, cura, etc to clear this LED.  Alternatively you can unplug the USB connection and this will get cleared.  On startup, if the USB is plugged in but the application has not connected, the printer can get hung up with this LED and the LCD GUI will be unavailable.  Disconnect the USB cable on powerup to prevent this
* very fast flashing pink/yellow/white/ or red : A hard fault has occurred that will require power cycling the printer.  The heaters are disabled, but the hot end may still be hot.  It is advised to remove the USB cable and power cycle the machine when this happens.  Please submit an [issue](https://github.com/mcheah/Marlin4MPMD/issues) if this happens to describe what you were doing at the time of failure
* **new as of 1.3.3** fast pink blinking : binary data transfer is in progress

**Fixed as of 1.3.3**

**4. I got an error when reading/writing from the EEPROM.  <s>Also the print screen turns on when the M501 command is run.</s>  What's going on here?**
<s>
The MPMD does not have a physical EEPROM on the board.  I suspect that the stock firmware programmed the internal flash ROM to store EEPROM settings.  Rather than implement this functionality directly I instead used `M500/M501` to write/read a file on the SD card called `M_CFG.G`.  This is stored in the root directory. All settings and the mesh grid are implemented by standard G-codes that are effectly read from a script when `M501` is run, I suggest you open the file on the SD card to understand the format of what's being run.  This implementation results in the following behaviors:
<s>* `M501` is not run on powerup automatically.  This is because the SD card may not be present initially so the user is required to run it manually.  I recommend putting `M501` and `M73 P100` into your "Before print job starts" or "After connection to printer is established" GCode scripts of octoprint to automatically run M501.  In a future version I will automate this behavior.</s>
* `M501` cannot be run from inside of another g-code script.  Because it is implemented as running a script, running M501 will effectively change the script name and run that instead.  As noted above, I recommend manually calling M501 on powerup or placing it in the octoprint GCode scripts
* `M501/M500` requires the SD card to be inserted and properly initialized.  If you get an error, typically this can be fixed by inserting the SD card and running `M22` to deinitialize the card followed by `M21` to reinitialize the card.  Then `M501/M500` should work correctly.  If you still have issues, make sure your SD card is one of the supported <2GB cards formatted with FAT32 with a 512 byte allocation size. See [[SD Cards]] for more info</s>

**5. The LCD screen keeps switching to the build status screen when I'm running g-code from the terminal, how do I get out without hitting cancel?**
The LCD is programmed to switch to the build status screen when `M109`, `M190`, or `M24` are run from the terminal.  This is done because the LCD GUI will issue a timeout command after about 25 minutes to turn off the hot end and stepper motors when it is not on the build status screen.  Normally this screen is only present during a print from the SD card since it uses the bytes printed / file size to determine the progress perecentage, but that information is not available when printing from USB.  I've added support for the `M73 P\<%>` command to allow you to set the percentage manually in the g-code file.  You can use a plugin like [m73progress](https://plugins.octoprint.org/plugins/m73progress/) to octoprint to synchronize the build status screen.

Additionally if you issue `M73 P0` it will manually trigger the build status screen and issuing `M73 P100` will trigger the build complete screen.  Issue `M73 P100` to get out of the build screen manually.  If you have trouble with the LCD being out of sync with the print from pronterface or cura, you can put `M73 P0` to your start g-code and `M73 P100` to your end g-code.

**6. All the filenames listed on the SD card look garbled, what's going on?**

**fixed in 1.3.3**<s>
I used a different library for the SD than the standard arduino one.  Most functionality should work the same, you should be able to upload to SD from pronterface/octoprint/cura, but there are a few limitations:
- Long file names are not supported, they will be truncated with ~1,~2, etc to 8 characters for the name 3 characters for the extension
- only .g and .gco file extensions are supported.  Unfortunately .gcode files won't show up on the lcd
- Browsing folders by the LCD GUI is not supported.  Place all your files in the root folder
- No more than 48 files in the root folder are supported.
- Automatic card detection is not enabled.  You must manually issue an `M22` command when removing the card and then `M21` when inserting a new card.  To test whether the card has been properly initialized, insert the card issue `M22`, `M21`, then `M20` to list all the files available on the card.  If nothing shows up then you may need to reformat the card to FAT32 with 512 byte allocation size.  This effects `M500/M501` as well, see above
</s>
**7. Is the built-in wifi supported?**
Kind of.  If you've already set the IP address up, you can continue to access the page there to view status, change temperatures, but SD card upload, as well as telnet are not supported.  The wifi stuff never really worked great from the stock firmware to begin with so I didn't think it was worth it to spend a lot of effort here.  You will likely get a better experience running from Octoprint anyway

**Hopefully fixed with 1.2.2**



**<s>8. The thermistor numbers don't match the stock firmware, how do I fix this?</s>**
<s>I tried my best to extract the original thermistor curve from the original software by manually applying voltages and reading the temperature setting, but there's clearly some offset.  I'm not 100% it was ever right to begin with, but as far as I can tell it's about a 10 degree offset from the stock firmware across the entire range.  This will not effect the safety of the printer in anyway, but you will likely need to increase your print temperatures by about 10C.  I will correct this in a future firmware once I have a method to verify the actual temps.</s>

**9. My prints are freezing halfway through the print!  How do I fix this?**
These issues are typically caused by printing over USB and mostly can be solved by switching to printing from the SD card.  Some software works better than others, I have had good experiences with both pronterface and octoprint on windows/raspberry pi.  Cura specifically has caused me some problems even on the stock firmware due to the way they queue up messages, therefore I cannot recommend it for streaming g-code.  Additionally, if the Cura USBPrinting.py plugin is enabled it will try to steal the COM connection from pronterface or any other software, so I recommend disabling it through the Toolbox->Browse Packages menu.  I have heard of issues with repetier host as well, but I have never used it so cannot confirm.  Additionally, your USB cable can come loose and this will screw up the message queue, so make sure your cables are good and secure.  If you get freezes halfway through your prints and the LED's are blinking quickly, please submit an an [issue](https://github.com/mcheah/Marlin4MPMD/issues) to describe what you were doing at the time of failure.

**10.  My print dimensions are all out of whack and the printhead immediately crashes into the bed or the towers!  When I run G29, I get values around -120mm or less.  What the heck is going on?**
Monoprice issued a later hardware revision that changed the stepper driver chip to 1/16x microstepping.  If your original firmware was V43 or later (the value is displayed on powerup) your machine uses 1/16 microstepping.
Check that your steps per mm values are set correctly.  See [this page](https://www.mpminidelta.com/howto/steps_per_unit_mm) for more info.
You will need to issue:
```
M92 X114.28 Y114.28 Z114.28 E97
M500
```
**After 1.2.2, there are separate _v43+ binaries that will change the default steps per mm setting**
to save the values to "EEPROM."  This requires a compatible SD card, see #4 and [[SD Cards]] for more information.

**11. I'm getting a bunch of weird messages like {S:I} and -{TT:000}, what's going on?**
Try upgrading to 1.2.1 or newer.  These are debug status messages to show the communication between the printer and the LCD screen.  I enabled these previously to troubleshoot a problem where the LCD screen would screw up prints half-way through.  These messages can be disabled by issuing `M111 S0`.  To turn them on issue `M111 S16`.  If you want to send arbitrary messages to the LCD, you can issue `M117 \{Command Text\}`.  See [here](https://mpselectmini.com/communications) or [here](https://www.companje.nl/malyan.html) for more details on the command protocol.

**Fixed in 1.2.2**


**<s>12. The LCD screen is unresponsive on startup!  Temperatures are showing 0.</s>**
<s>This can happen if the USB cable is plugged in on powerup, but octoprint/pronterface has not opened the serial port.  You can fix this by connecting via octoprint/pronterface or by unplugging the usb cable when power cycling.  This is a known bug and will be fixed in the future.</s>

**13. How come the printer homes automatically sometimes when I power up?**
I added a safety feature to automatically home the hot end and turn the fan on full blast if the temperature detected is greater than 170C.  This is incase there is a power surge or the power supply over heats.  Otherwise the hot end will sit on top of your print while it's still hot.

**14. The I get a heat failure: bed error that kills the connection at the beginning of my prints sometimes?  What's going on?**

**This is hopefully fixed in 1.3.3**

Because thermal runway protection is enabled, if the printer detects that the temperature being commanded differs too greatly from the set temp for an extended period of time the printer considers this a fault and shuts down.  This can happen while slewing the hot end after setting the bed temperature (especially to high temps).  In the 5A firmware, the printer cannot deliver power to both the hot end and the bed at the same time so it limits the bed PWM duty cycle to 100% - <hot end duty %>.  When slewing the hot end from room temp, it will effectively cut off the bed heater for some time, which causes the bed temp to drop.  Typically this is not a problem at PLA temps (200/50C) as the bed recovers fast enough to not trigger thermal runaway.  This is being looked into and will be fixed in a future release but for now you can try the following:
- Upgrade to a 10A power supply and use the firmware_10ALimit.bin to allow heating both at the same time
- Heat the hotend first before heating the bed temperature
- Pre-heat both hot end and bed temperatures before starting your print

**15. Running G29 now probes too many points, this takes too long on every print.  G29 P0 doesn't work anymore.**
I've changed the way mesh bed leveling is done compared to the stock firmware.  I don't think it makes sense to extrapolate 3 points to the full bed to fix leveling issues.  See [[Calibration]] for more details.

**New in 1.2.2**

`G29 P0` will do a single point probe of the delta height, this is the preferred method to tune your printer on every new print since it will keep your saved mesh grid intact.

**16. Do I still need the Malyan Connection Fix plugin for Octoprint?**
No, although it doesn't seem to hurt anything.  I use a different USB serial driver that does not have the same issues with python connection issues.

**17. I want to revert to the stock firmware, how do I do that?**
To revert to the stock firmware, you will need to rename [stock V37 firmware.bin](
https://github.com/mcheah/Marlin4MPMD/raw/master/firmware%20binaries/stock%20v37%20firmware.bin) or [stock V41 firmware.bin](https://github.com/mcheah/Marlin4MPMD/raw/master/firmware%20binaries/stock%20v37%20firmware.bin) to "firmware.bin" and copy to the SD card using the [[Installation]] instructions.  <s>I do not have access to the V43 and V45 firmwares that are floating in the wild, but the V41 firmwares should be forward-compatible _if_ you update the correct steps per mm values by running:
```
M92 X114.28 Y114.28 Z114.28 E97
M500
```
</s>

[stock V43 firmware.bin](https://github.com/mcheah/Marlin4MPMD/raw/master/firmware%20binaries/stock%20v43%20firmware.bin) is available now.  Do not use this on pre-v43 printers as it changes the default steps per mm setting.

**18. Homing the printer now causes the print head to move down slightly immediately afterwards, my printer didn't use to do this before**
This is normal.
Stock marlin has a feature for deltas that causes the printhead to move to a "safe clipping distance" after homing.  Delta kinematics prevent the printhead from moving safely in the X-Y direction at maximum height since doing so will cause the tower carriages to bind when executing `G1 X0 Y50 Z125` for example.  This means the max height at full X-Y dimensions is about 107mm.  You may still print an object taller than this, provided that the top of the print volume is confined in a cone near the center of the build plate, but be aware <s>that issuing a `G28` command after completion likely collide with your print since it automatically lowers to the safe clipping location, so you should remove this from your ending G-code for tall prints.</s>**Fixed in 1.2.2**
This behavior can be disabled by issuing `G28 S0`.  This skips the safe homing drop after G28 until the printer is reset

**19. My prints are still freezing halfway through the print!  I'm printing from SD and it keeps happening**
Check the g-code file written to your SD card.  If it has a bunch of garbage UUUUUU/ JJJJJJ characters at the end of the file then the SD card is corrupting you writes when copying data to it.  Make sure you properly eject the card when removing it from your computer, or try switching to a different card than the one Monoprice provides with the printer.  Not all cards are compatible see [[SD Cards]] for more information.

**20. The extruder menu doesn't seem to work right.**

**Fixed in 1.3.3**
This is a known bug, initially when enabling the LCD, the extruder menu would get triggered accidentally which switches the printer to relative mode.  This wreaks havoc if it occurs during the middle of a print, so I disabled it.  If it becomes a big enough issue, I'll re-enable it at some point after devising a way to prevent it from happening accidentally in the middle of a print.

**21. I copied all of my settings over from the stock firmware and now I'm getting a lot of temperature instability and my prints stutter when printing**
Not all settings correlate 1:1 with the stock firmware and may cause some weirdness.  In particular the `M301` and `M304` PID settings are not comparable because the time scale does not match the stock printer.  See note #2 above for more details, but try copying the default values after running `M502` or tune with M303 to autotune PID.

The second setting you should NOT copy over is the `M665 S` parameter.  Marlin4MPMD does not support delta segments more than 200 segments per second, reducing to 120mm/sec may further reduce stuttering and increase print speed in certain scenarios.

**22. The print head slams into the base of the printer when I home!  WTF! what gives?  When I reflash the printer it doesn't fix this!**
See [this issue](https://github.com/mcheah/Marlin4MPMD/issues/33) for more details.  The gist is that Monoprice is now shipping printers with inverted motor lines and issue `M562 XYZE` from the factory.  This setting is retained in EEPROM however, and is not retained when re-flashing the printer.  Currently Marlin4MPMD has no equivalent command.  The current fix is to swap the motor polarity either in the wires or mainboard connectors.  This is a known issue and will be fixed in a future release when I get around to it.

**23. G2/G3 doesn't work!  Why can't I print arcs?
I had to cut some features to get the program to fit.  You can try re-compiling with ARC_SUPPORT on, but it's untested.

## Donations
I work on and support this project in my free time for fun.  I enjoy answering questions and helping people make the best out of this little printer, but the process of adding new features and bugfixes is time consuming and challenging to troubleshoot different conditions and hardware.  This is truly free software to do with as you please, but if you have found this project to be useful or would like to see a custom feature or build added, 

[Feel free to buy me a coffee](https://paypal.me/MCheah?locale.x=en_US).  

Any and all support by the community is greatly appreciated!