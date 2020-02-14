OpenRA supports WAV and AUD formats for audio files.

Follow these steps to add a new audio file to a mod:

1. You need to convert your audio files to 16-bit 22050 Hz WAV with a program of your choice:
    * http://kwave.sourceforge.net/
    * http://audacityteam.org/

    For the conversion of WAV to AUD(not obligatory) you can use:
    * http://www.winamp.com/plugin/xcc-aud-writer/24475
    * http://xhp.xwis.net/utilities/XCC_Mixer.html
    * http://vladan.bato.net/cnc/
    * http://d2kplus.com/audioconverter.php

    Listen to AUD files to test them:
    * http://www.videolan.org/vlc/
    * http://xhp.xwis.net/utilities/XCC_Mixer.html
2. Place the converted files to `<OpenRA root>/mods/<mod>/bits/` directory. On GNU/Linux and OS X the OpenRA root directory can be found with ``cat `which openra` | head -n2 | tail -n1 | awk '{print $2}' -``.
3. Add entries for the files in _music.yaml_, _notifications.yaml_ or _voices.yaml_.
Definitions can be found in _music.yaml_, _notifications.yaml_ and _voices.yaml_ as well as scattered around in other files like _weapons.yaml_ (`REPORT:` with .aud extension) and various traits in the `rules` folder.
***

Another beginner friendly method of getting new sounds for your mods are as follows

1. Acquire your sound file and convert it to a .WAV (Preferably 16-bit 22050 Hz also) using any working online converter.
2. Open XCC Mixer and get the folder that contains your .WAV on the left menu and where you want it to be delivered after conversion on middle menu
    * http://xhp.xwis.net/utilities/XCC_Mixer.html
3. Right-click the .WAV on the left you want convert and select `Copy as AUD`
4. The converted file should now have been created in whatever folder you had selected in the middle menu.