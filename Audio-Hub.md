
## Requirement

* Software to play audio files and online streams
	- preferably using generic services based on widely used open source solutions
		+ avoid specific implementations that lock you in or don't provide for expansion
* headless Raspberry Pi hardware (no screen or keyboard)
* remote control from android app
	- preferably sending just instructions to the server
		+ rather than streaming directly from the mobile
	- if possible managing playlists at the server side
		+ avoid relying on the mobile staying connected
	- allow urls to be thrown at server
		+ e.g. for YouTube videos

see also:
* [Volumio and MPD](https://github.com/artmg/MuGammaPi/wiki/Volumio-and-MPD)
    * Dedicated headless music player distro based on MPD - see intro below
* [Media Centre](https://github.com/artmg/MuGammaPi/wiki/Media-Center)
    * Full media centre solutions for Pi, rather than simple audio
* [https://github.com/artmg/lubuild/blob/master/help/use/Music-and-multimedia.md]
    * Common clients for audio server software
    * options for remote control
    * architecture of DLNA / UPnP
    * how to create and manage playlist files
    * lots of other useful info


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
* Moode
* Rune Audio
* PiMusicBox - http://pimusicbox.com/
    * Raspbian + Mopidy + Shairport
    * custom Mopidy-MusicBox-Webclient
    * support for various Pi DAC boards
* Archphile - http://archphile.org/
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


### DLNA / UPnP

DLNA is breifly mentioned in [Media Centre](https://github.com/artmg/MuGammaPi/wiki/Media-Center) 
but is a powerful audio component, either in its own right, or as an add-on to others. 

For an overview of the technical architecture, and common software for each component 
see [https://github.com/artmg/lubuild/blob/master/help/use/Music-and-multimedia.md]

See also technical implementation detail in 
[https://github.com/artmg/lubuild/blob/master/help/configure/Networked-Services.md] 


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
* LIRC
* For squeezebox also see Logitech Squeezebox Touch hardware

For more details on remote control software clients see 
[https://github.com/artmg/lubuild/blob/master/help/use/Music-and-multimedia.md]

#### Network Sync

WinAMP syncs with Windows boxes - what about SMB?



### Streaming solutions

#### Spotify

There is an official spotify client player for linux, 
but this might be a limiting interface on a headless music server

Mopidy has an extension called **Mopidy-Spotify**, that appears to be 
integrated well enough to be controllable via MPD clients. 
This DOES rely on having a Spotify Premium account, but then 
Spotify are a commercial enterprise who look to protect their revenue streams, 
so most solutions are likely to have a similar constraint. 


#### YouTube videos

These are for passing a YouTube video location from a mobile device 
to a server-based audio player. 

Youtube has an `Autoplay` feature (that can be manipulated via the url) 
to say what similar video is 'next up' and move on to automatically 
play each subsequent recommendation 

Need to clarify which methods can provide autoplay...

Also check for Kodi plugins that might already do similar

* DLNA/UPNP
	- on your music server configure the optional UPNP Renderer add-on
		* in Volumio, Moode, Runeaudio, etc
	- on your mobile install:
		+ the YouTube app
		- Control Point software such as BubbleUPnP, Allstream, etc
			+ Is BubbleUPnP free version limited on this feature?
	- In the Control Point choose your server-based Renderer
	- Use the YouTube app's Share / Send To feature
	- Choose your Control Point app and it should just start playing
	- NB: This only plays the chosen video, it does **NOT autoplay**
* mopidy-youtube plugin ? (works on PiMusicBox)
* omxplayer + youtube-dl (works on command line)
	- [https://6ftdan.com/allyourdev/2015/07/25/play-hd-youtube-from-the-raspberry-pi-command-line/]
* PiMusicBox
	- MusicBox option for DLNA and Service for YouTube
* hand-cranked on Volumio through youtube-dl [https://volumio.org/forum/play-soundtracks-youtube-videos-with-volumio-t702.html]
* `mpv` video player can interface with `youtube-dl` with a variety of command line options
	- e.g. pass a YT playlist URL and it plays them [https://github.com/mpv-player/mpv/wiki/FAQ#How_can_I_play_YouTube_playlists]
	- need something to frontend
* mpv, mplayer and vlc have 'no video' options
* see autoplay URL option [http://stackoverflow.com/a/7530624]
* see also [http://www.makeuseof.com/tag/10-youtube-url-tricks-you-should-know-about/]
	- nothing there about autoplay tho
* see also Youtube-Viewer

FYI: MPEG-DASH = Dynamic Adaptive Streaming over HTTP 

##### youtube-dl

* [https://rg3.github.io/youtube-dl/]
* the most widely used tool for manipulating (and downloading) YouTube videos
* python interpreted scripts
* download via curl, pip or use debian package `youtube-dl`
* has options to choose preferred video + audio formats
	- e.g. `-f bestvideo+bestaudio/best`
* 

##### mps-youtube

* [https://github.com/mps-youtube/mps-youtube/]
* originally created as a YouTube audio player
* python
* install from python3-pip or debian package `mps-youtube`
* defaults to using `mplayer` but can use `mpv` as alternative
* see feature request for autoplay next 'relevant' video
	- [https://github.com/mps-youtube/mps-youtube/issues/230]
* 


## Hardware 

### Amplifier

Many people would hook the Pi up to their existing audio amplifier setup. 

If you don't have one you can get an amplified speaker kit 
designed for computers, phones or portable media players. 
They plug straight into the Pi's 3.5" *stereo phone jack* socket, 
take mains power, and have the amp built into one of the speakers, 
often the bass unit if they are a _2.1_ speaker kit. 

As the stereo speakers tend to be small, they can struggle to deliver bass, 
so 2.1's extra bass unit helps give more feel to the beat. 
You can spend between £30 and £150 depending on your budget / taste - 
Logitech and Creative are common makes, but there are so many available. 


### DAC

As standard, the sound quality from the Pi is not bad, 
and is sufficient for many peoples' ears and environments. 
If you want better sound quality, as an alternative to the on-board audio chipset, use an external sound card or USB DAC 
(Digital to Analogue Convertor). Some of these are available as HAT expansion boards
for the Pi. 

Even cheap devices may give an improved sound quality, and by the time you've spent £30-40 you can really notice the difference. 

* IQaudio Pi-DAC+ Full HD Audio Card
* Behringer UCA202
* hifiberry


### DAC + AMP

If you want to do away with an extra amplifier, 
you can drive your speakers directly with a combined DAC and Amplifier. 
HATs are available for this from around £50-£60, including:

* [IQaudio Pi-DigiAMP+](http://iqaudio.co.uk/audio/9-pi-digiamp-0712411999650.html)
* JustBoom Amp HAT

As well as getting amplification at decent quality, if not pure audiophile, 
these devices add the convenience of soft AND hard control. 
By connecting a **rotary encoder**, and perhaps a press button, 
you have the option of turning the volume up / down and mute on / off 
both via physical buttons or via software / remote control, 
with no contention. 

These are best with full-range speaker units, 
which sound good from bass thru mid-range to tweeters, 
so are usually bigger and dearer. 
However some people rave about QAcoustics compact full-range speakers, 
and £200 gets you a pair of 3020 mini bookshelf or QI65s ceiling speakers.

Alternatively if you prefer a subwoofer to fill out the low-pitch sounds, 
then you'll need a 2.1 (mono subwoofer) setup (2.2 - stereo subwoofer also available). 

* Allo Piano 2.1 bundle - £150
	- one reviewer thought this just shy in quality of a £2000 setup [https://community.roonlabs.com/t/allo-reclocker-dac-amp-for-raspberry-pi/16263]
* 

### Appliance alternative

Before settling on Raspberry Pi as a hardware platform, we considered using a dedicated audio appliance. As you can see from list of prices below, 
there is very little available on a budget. 
And we doubt any of the options below would give you the flexibility 
of the Pi platform in terms of software functionality. 

#### search terms

* "network audio player"
* "audio streamer"
* "network music player"
* "network stereo receiver"
* "music streaming system"

#### With Amp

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

