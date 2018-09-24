## Can I do this via QMK...
List of questions I've seen asked about "Can I do this via QMK" and some examples where I have done them/know other people have done them

**"Can I change default brightness?"**  
Yes, see [FAQ Lights](https://github.com/LastContinue/ctrl-info/wiki/FAQ-Lights)

**"Can I do Macros? `SEND_STRING` Doesn't seem to work and throws errors"**
For Macros to work, the only thing I've found so far is 
1. Turn on NKRO 
1. instead of using `SEND_STRING` you need to use `send_string_with_delay_P`. user DarkMio's config is how I learned this. https://github.com/DarkMio/qmk_firmware/blob/master/keyboards/massdrop/ctrl/keymaps/default/keymap.c#L253 .  You'll notice you need to use functions for ANYTHING other than regular keystrokes (even capital letters)

**"Can I turn NKRO on by default?"**  
Yes, see https://github.com/LastContinue/qmk_firmware/blob/master/keyboards/massdrop/ctrl/config.h#L61 . Just un-comment that line. This will turn it on for _all_ keymaps (and also slightly increases your risk of merge conflicts). I haven't been able to figure out how to do it on a keymap-by-keymap basis.  

Also be advised **turning this on MAY cause your keyboard to be "not filevault compatible" when trying to login to a Mac after reboot** . If you turn this on by default, and your keyboard lights up, but is unresponsive, try toggling NKRO (default is `fn+n`) and seeing if the OS will now allow you to type in your password. If you don't use Filevault, or Mac then YMMV. I've only seen this on my machine (late 2014 iMac) so I'm not sure the breath or depth of this issue. May take my keyboard to a programmers meetup to find some guinea pigs. 

**"Can I set light-by-light led map?"**  
Yes you can. It's worth it's own page. I will work on that.