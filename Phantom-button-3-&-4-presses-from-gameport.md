## Problem

There is an issue with phantom presses of button 3 & 4 on the gameport.

> This is, unfortunately, expected. Buttons 3 and 4 are not physically connected the 15pin GamePort. The Crystal chip shares these pins with the S/PDIF and External FM module. The "button presses" you're seeing are essentially ghost signals from those peripherals. This appears to be happening due to a discrepancy in the Cirrus Logic documentation for the Crystal Chip. There is no known fix at this time. 

## Workaround

* In Windows 98 disable the Crystal PnP Audio System Joystick device in Device Manager
* In DOS a similar result can be achieved by mismatching the joystick port configuration:
  * BIOS: set joystick port to x208h
  * In DOS with the `BLASTER` environment variable, set the `Jxxx` variable to something that doesn't match the BIOS, eg `SET BLASTER=... J200`

**NOTE**: this disables the joystick port completely. If you want to use the joystick and not have this happen there currently isn't a solution