## Flashing
Based on how many "I can't flash" questions there are on the official Massdrop discussion, I decided that there needed to be some help for making flashing/gathering of scripts easier.

Here's what I've come up with so far.  
**All of these remove the need to have two keyboards, because they all target mdloader 1.0.3**

### Mac
* Automate gathering of files and setting permissions. Also includes an Automator shortcut that allows you to drag and drop bin files! [Drag n Drop](https://github.com/LastContinue/ctrl-info/releases/tag/v0.3.1)  
**Recommended for folks who just want to load .bin files from the GUI configuator** 
* Automate loading bin onto board (via Terminal) [ldr.sh](https://github.com/LastContinue/ctrl-info/blob/master/scripts/bash/ldr.sh)
* Automate building bin from QMK, then loading bin onto board (via Terminal) [bld-ldr.sh](https://github.com/LastContinue/ctrl-info/blob/master/scripts/bash/bld-ldr.sh) This is what I use ⭐

### Windows
* Automate gathering of files and setting permissions. Also includes a PowerShell shortcut that allows you to drag and drop bin files! [Drag n Drop via PowerShell](https://github.com/LastContinue/ctrl-info/releases/tag/v0.3.1)  
* Automate loading bin onto board (via Powershell) [pwr-ldr.ps1](https://github.com/LastContinue/ctrl-info/blob/master/scripts/powershell/pwr-ldr.ps1)
* Sorry no idea how to compile on Windows and then load via PowerShell...yet 😅 

## Light Math
Doing key-by-key color config in QMK is confusing at first. I originally did a spreadsheet to help, but later I made a python script that I use because I ultimately found it easier.
https://github.com/LastContinue/ctrl-info/blob/master/scripts/leds.py or  
if you're running Python3: https://github.com/LastContinue/ctrl-info/blob/master/scripts/leds_python3.py 

The arrays are the LED numbers, which can be found https://github.com/LastContinue/ctrl-info/blob/master/led_map.png or https://github.com/LastContinue/ctrl-info/blob/master/alt_led_map.png depending on which board you have. 

See https://github.com/LastContinue/ctrl-info/wiki/Light-Math for a full write-up