## Can I do this via QMK...
List of questions I've seen asked about "Can I do this via QMK" and some examples where I have done them/know other people have done them

**"Can I change default brightness?"**  
Yes, see [FAQ Lights](https://github.com/LastContinue/ctrl-info/wiki/FAQ-Lights)

**"Can I do Macros?"**  
Yes! In older versions of the firmware, `SEND_STRING` (your most basic macro command) didn't work as described in the main QMK docs. That seems to be fixed, and as such you can check out https://docs.qmk.fm/#/feature_macros?id=macros or  https://beta.docs.qmk.fm/features/feature_macros (I've only done a few basic things myself on this) 

**"Can I turn NKRO on by default?"**  
Yes, see https://github.com/LastContinue/qmk_firmware/blob/master/keyboards/massdrop/ctrl/config.h#L61 . Just un-comment that line. This will turn it on for _all_ keymaps (and also slightly increases your risk of merge conflicts). I haven't been able to figure out how to do it on a keymap-by-keymap basis.  

Also be advised **turning this on MAY cause your keyboard to be "not filevault compatible" when trying to login to a Mac after reboot** . If you turn this on by default, and your keyboard lights up, but is unresponsive, try toggling NKRO (default is `fn+n`) and seeing if the OS will now allow you to type in your password. If you don't use Filevault, or Mac then YMMV. I've only seen this on my machine (late 2014 iMac) so I'm not sure the breath or depth of this issue. May take my keyboard to a programmers meetup to find some guinea pigs. 

**"Can I set light-by-light led map?"**  
Yes you can. It's worth it's own page. I will work on that. You're going to need math. 

**"Hitting the reset button is annoying. Can't I use a key-combination?**  
Indeed you can! It was merged shortly after the SEND_STRING fix into QMK master! Look for `MD_BOOT` in the key maps. 