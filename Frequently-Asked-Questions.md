Because there are a great number of subtle (and not-so-subtle differences) between the behavior of the stock firmware and the Marlin4MPMD firmware, this is intended to be a compendium of potential changes/issues.  If your issue is not listed here, please add it to the [github issues](https://github.com/mcheah/Marlin4MPMD/issues) page or post on the [MPMD facebook group](https://www.facebook.com/groups/mpminideltaowners/)

***
**1. What's the story with the two firmwares, which one should I use?**

The stock power supply is underrated for the current drawn from both bed and hot end heaters.  If you attempt to heat both at the same time, it will trigger a thermal shutdown of the power supply and reboot the board.  I developed a special firmware to prevent this situation to allow use of the stock 5A power supply. If you have upgraded to a 10A power supply, use the "firmware_10ALimit.bin" file to allow faster heating and a higher max bed temperature. Otherwise, use the "firmware_5ALimit.bin" file, which should still heat the bed faster, but will respect the 5A limit of the power supply.

**2. My PID settings from before are not acting as expected, what gives?**

The the PWM for the heaters is handled differently from the stock firmware.  I changed the PWM frequency for both bed and hot end to be 7.8125Hz, which should provide better regulation than what Malyan was using.  As a result, the PID values need to be updated for use with my firmware.  My default values seem to work well for the stock hot end:

`  #define  DEFAULT_Kp 20
  #define  DEFAULT_Ki 1.60
  #define  DEFAULT_Kd 56.77`


Use [M303 S\<TEMP\> C\<CYCLES\>](https://www.reprap.org/wiki/G-code#M303:_Run_PID_tuning) to auto-tune the PID settings for the hot-end.  Be careful with the autotune, as it will overshoot your set-point.  Don't run it too high or you run the risk of burning the PTFE in your heatbrake.
Use [M303 E-1 S\<TEMP\> C\<CYCLES\>](https://www.reprap.org/wiki/G-code#M303:_Run_PID_tuning) to auto-tune the PID settings for the bed.
Use [M301](https://www.reprap.org/wiki/G-code#Marlin) to set these values for the hot end and and [M304](https://www.reprap.org/wiki/G-code#M304:_Set_PID_parameters_-_Bed) to set the appropriate values and [M500](https://www.reprap.org/wiki/G-code#M500:_Store_parameters_in_non-volatile_storage) to save them.