**Current known Limitations:**
***
There are a number of stock features that have not been implemented. They all should be possible, I just haven't bothered implementing them as this was more of a proof of concept than anything.

* **Fixed in 1.3.3** <s>EEPROM support is implemented by saving to M_CFG.G on the SD card, this implies that the SD card is present when executing M500 or M501. Since M501 effectively just executes a G-code script, this means that it cannot be executed inside of another g-code file. Therefore you will need to trigger M501 on connection through octoprint or manually run it every time you power on.</s>

* Only one G29 calibration pattern of a 7x7 mesh is supported at the moment. This version allows direct editing and saving of the mesh grid, but it's currently hard-coded to a 7x7 grid as it's likely that you will not actually want to run this before every print. As a result, it is not able to adjust for changes in delta height without re-running a full mesh calibration, so if you need to finetune the delta height, use the `M665 H` parameter.

* LCD GUI browsing of SD card folders isn't supported, all g-code must be stored in the root directory
* **Fixed in 1.3.3** <s>LCD GUI browsing of SD card only supports short file names (8+3 characters) and no more than 48 files</s>
* SOME wifi functionality may be available given that you have already set up the IP address previously, but loading g-code or running arbitrary functions over WIFI are not supported. If you're reading this, I'm going to guess that you're already using something like octoprint already

* Bed PID values are not currently saved to EEPROM, so in the event that you've changed the bed heater or want to tune the values for some reason (The default bed PID values should work great for most people), you will need to include the values in your start Gcode.  See: [#53](https://github.com/mcheah/Marlin4MPMD/issues/53)