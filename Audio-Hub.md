
## Requirement

* Software to play audio files and online streams
* headless Raspberry Pi hardware (no screen or keyboard)
* remote control from android app

see also:
* [Volumio and MPD](https://github.com/artmg/MuGammaPi/wiki/Volumio-and-MPD)
    * Dedicated headless music player distro based on MPD - see intro below
* [Media Centre](https://github.com/artmg/MuGammaPi/wiki/Media-Center)
    * Full media centre solutions for Pi, rather than simple audio
* [https://github.com/artmg/lubuild/blob/master/help/use/Music-and-multimedia.md]
    * For more details on software including clients and especially regarding remote control


## Software

### Kodi (overkill?)

The requirements CAN be met by using Kodi software, however this ten-foot-interface media centre 
actually offers a much wider range of features and may therefore also take longer to configure. 
Also it is designed to be used and configured with a video display, and perhaps not all 
features can be remote controlled as effectively.

For more on Kodi please see [Media Centre](https://github.com/artmg/MuGammaPi/wiki/Media-Centre)


### Volumio

https://volumio.org/

Volumio is a dedicated distro, previously known as Raspyfi. 

It is based on Linux MPD (Music Player Daemon - see below).
It comes with a self-expanding installer ready to go onto an SD card (2GB or more)
and a simple browser-based interface to configure all options. 

Music can be based on an extended partition, another USB or on a NAS.

For full details see [Volumio and MPD](https://github.com/artmg/MuGammaPi/wiki/Volumio-and-MPD)


### Other Dedicated Distros

These are aimed at RPi hardware and, like Volumio, they use MPD as (part of) their music system:
* Archphile - http://archphile.org/
* PiMusicBox - http://pimusicbox.com/
    * Uses Mopidy as music server with MPD + HTTP
* Voyage
* 

others may include:
* PiCorePlayer
    * Squeezebox player using Triodes Squeezelite on Microcore Linux 
    * [https://sites.google.com/site/picoreplayer/home]



### Music Player Daemon (MPD)

Linux Music Player Daemon (MPD) is a client-server architecture where MPD is controlled by Music Player Clients (MPC) - for more detail see [http://www.musicpd.org/]. the MPD wiki.

The Pi has dedicated distros based around MPD, such as mpdpup, or Volumio (see above). Or you can simply install MPD yourself (e.g. [http://www.instructables.com/id/Linux-music-server-controlled-by-an-Android-device/])

If you're not sure which MPC client to use, try starting on Android with **MPDroid** and Lubuntu perhaps with **QMpdClient**. For an exhaustive list of MPC clients see [http://mpd.wikia.com/wiki/Clients], or check out some of our choices at [https://github.com/artmg/lubuild/blob/master/help/use/Music-and-multimedia.md].


## Research notes

### headless pi music articles

* some software and a couple of hardware suggestions: https://www.raspberrypi.org/forums/viewtopic.php?f=35&t=83616
* more about hardware and sound subsystems than player software: https://www.raspberrypi.org/forums/viewtopic.php?f=35&t=27304 
* some common players and explanations around: https://www.raspberrypi.org/forums/viewtopic.php?f=35&t=88088
* Older but detailed on MPD and also UpnP: http://lesbonscomptes.com/pages/raspmpd.html

### other candidate software
#### Server s/w:

* Squeezebox - e.g. http://www.computerweekly.com/blogs/it-fud-blog/2011/06/weekend-project-linux-squeezeb.html

#### Remote S/w:
* XBMC Remote
* Unified Remote (URC ?)

For squeezebox also see Logitech Squeezebox Touch hardware

see also [Media Centre](https://github.com/artmg/MuGammaPi/wiki/Media-Center)

### hardware extras

As an alternative to the on-board audio chipset, use an external sound card or USB DAC 
(Digital to Analogue Convertor). Some of these are available as HAT expansion boards
for the Pi. Even cheap devices may give an improved sound quality. 

* IQaudio Pi-DAC+ Full HD Audio Card
* Behringer UCA202
* hifiberry


Network Sync
------------

WinAMP syncs with Windows boxes - what about SMB?





### Appliance alternative

Before settling on Raspberry Pi as a hardware platform, we considered using a dedicated audio appliance.

#### search terms

* "network audio player"
* "audio streamer"
* "network music player"
* "network stereo receiver"
* "music streaming system"

####With Amp
* Cocktail Audio X30 £600 incl CD + HDD
* Onkyo CRN755 £250
* Monitor Audio A100 £300
* Sonos Connect:Amp
* Simple Audio "Roomplayer+ with Amp" (only iOS or PC) £500
* Linn Sneaky 
* Squeezebox Touch

#### Without Amp
* QED uPlay stream - £70

* Pioneer N50K £500
- Cambridge Audio Stream Magic 6 v2 £700
- Cyrus Xa £1,250
- Naim NDS/NDX £3,000-£6,000

Other makes to check: Raumfeld, Logitec, Lenbrook, Majik ?

