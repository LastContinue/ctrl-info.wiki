Based on how many "I can't flash" questions there are on the official Massdrop discussion, I decided that there needed to be some help for making flashing/gathering of scripts easier.

Here's what I've come up with so far.  
**All of these remove the need to have two keyboards.**

### UPDATE:
There's a new release of the Mdloader that completely removes the need for two keyboards and renders one aspect of these scripts obsolete https://github.com/Massdrop/mdloader/releases/tag/1.0.3 

However, I still feel there is value in having a drag-n-drop system, but now that there's and official release that, in my opinion, is actually production ready (and by that I mean "no weird stuff to trip up people"), I feel I have the luxury of time and I'm going to really evaluate "do I want to update these? What would the _perfect_ version of these look like" before going forward. 

That being said, all of these are still completely functional and still reduce the amount of typing you need to do even with the newer 1.0.3 release.

### Mac
* Automate gathering of files and setting permissions. Also includes an Automator shortcut that allows you to drag and drop bin files! [Drag n Drop](https://github.com/LastContinue/ctrl-info/releases/tag/v0.2)  
**Recommended for folks who just want to load .bin files from the GUI configuator** 
* Automate loading bin onto board (via Terminal) [ctrl-ldr.sh](https://gist.github.com/LastContinue/65dc6e6dcd8181dc6c82ed351b7525ad)
* Automate building bin from QMK, then loading bin onto board (via Terminal) [ctrl-bld-ldr.sh](https://gist.github.com/LastContinue/ad5a526033e8965563e407d8f0b1b09e)

### Windows
* Automate gathering of files and setting permissions. Also includes a PowerShell shortcut that allows you to drag and drop bin files! [Drag n Drop via PowerShell](https://gist.github.com/LastContinue/1380df86954f2bd86b0692a009f7cbb6/archive/1559adf785182c77f1523286bc9cbf9b79dce58f.zip)  
* Automate loading bin onto board (via Powershell) [pwr-ldr.ps1](https://gist.github.com/LastContinue/5f8fb23b41b1611e49d4aced8a44101e)
* Sorry no idea how to compile on Windows and then load via PowerShell...yet 😅 

