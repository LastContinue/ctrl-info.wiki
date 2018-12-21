## Flashing
Based on how many "I can't flash" questions there are on the official Massdrop discussion, I decided that there needed to be some help for making flashing/gathering of scripts easier.

Here's what I've come up with so far.  
**All of these remove the need to have two keyboards, because the all target mdloader 1.0.3**

### Mac
* Automate gathering of files and setting permissions. Also includes an Automator shortcut that allows you to drag and drop bin files! [Drag n Drop](https://github.com/LastContinue/ctrl-info/releases/tag/v0.2)  
**Recommended for folks who just want to load .bin files from the GUI configuator** 
* Automate loading bin onto board (via Terminal) [ctrl-ldr.sh](https://gist.github.com/LastContinue/65dc6e6dcd8181dc6c82ed351b7525ad)
* Automate building bin from QMK, then loading bin onto board (via Terminal) [ctrl-bld-ldr.sh](https://gist.github.com/LastContinue/ad5a526033e8965563e407d8f0b1b09e)

### Windows
* Automate gathering of files and setting permissions. Also includes a PowerShell shortcut that allows you to drag and drop bin files! [Drag n Drop via PowerShell](https://gist.github.com/LastContinue/1380df86954f2bd86b0692a009f7cbb6/archive/1559adf785182c77f1523286bc9cbf9b79dce58f.zip)  
* Automate loading bin onto board (via Powershell) [pwr-ldr.ps1](https://gist.github.com/LastContinue/5f8fb23b41b1611e49d4aced8a44101e)
* Sorry no idea how to compile on Windows and then load via PowerShell...yet 😅 

## Light Math
Doing key-by-key color config in QMK is confusing at first. I originally did a spreadsheet to help, but later I made a python script that I use because I ultimately found it easier.
https://github.com/LastContinue/ctrl-info/blob/master/scripts/leds.py

The arrays are the LED numbers, which can be found https://github.com/LastContinue/ctrl-info/blob/master/led_map.png or https://github.com/LastContinue/ctrl-info/blob/master/alt_led_map.png depending on which board you have. 

(If you don't know what I mean by "Light Math" that's one of my many documentation projects)