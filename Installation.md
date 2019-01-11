**How to load the Firmware on a stock printer?**

The binary of the Marlin4MPMD firmware is found under [firmware binaries](https://github.com/mcheah/Marlin4MPMD/tree/master/firmware%20binaries)\firmware.bin. Also in this folder is the two stock firmwares as provided by [mpminidelta.com](http://mpminidelta.com), these can be re-loaded at any time by the following instructions. To load the binary onto your printer:

**Several people have had trouble formatting their SD cards using MacOS in a way that the printer can load the firmware.  I have provided more detail on how to correctly format your cards under [[SD Cards]]**

[[images/format_fat32.png]]


***

1. Rename the appropriate firmware to firmware.bin, copy onto the SD card that came with your printer (or any appropriate FAT32 formatted microSD card, see [[SD Cards]] for more info).
2. Also copy the fcupdate.flg file as well
3. Eject the SD card safely from your computer.
4. Power off your Monoprice Mini Delta Printer
5. Insert the SD card into your printer and apply power
6. The multi-function LED should blink white a number of times while it is flashing the new firmware. Then the LED should turn off, and your printer should appear in device manager in Windows as a STMicroelectronics Virtual COM Port (See [windows drivers](https://github.com/mcheah/Marlin4MPMD/tree/master/windows%20drivers) for more information) and as something like /dev/ttyACM0 in Linux.
7. Eject the SD card to prevent re-flashing the firmware everytime your printer powers up. Power cycle your printer.
8. If the light starts blinking white again after some time then the firmware did not flash properly and you will likely need to re-format your SD card and try again. Start with one of the stock firmwares first to confirm that the SD card is formatted properly

**Alternate install method
Some people have reported success with selecting the .bin file through the LCD menu and selecting the file to reflash the application.  I have not tested this method, but it may provide an opportunity to upgrade if other means are not successful for you.