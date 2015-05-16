## Requirement

A Media Centre (for those who prefer the European spelling)...

* Display a variety of visual media and streams on an HDMI display
* listen to audio, both accompanying the visual media and from audio only sources
  * initially played through a stereo amplifier, but optionally later with output to a 5.1 receiver   
* navigate media using either a dedicated media remote OR a keyboard/mouse combo wirelessly connected by radio or IR  
* view the media navigation using a "ten foot display"
* access locally stored media and internet streams
* Connect a Blu Ray drive to play pre-recorded Blu Ray and DVD disks
  * optionally to burn additional discs from various sources

## Software

### Dedicated Distros

#### Kodi = Ex-BMC project

 * Intro - see http://kodi.wiki/view/Raspberry_Pi
 * Remotes - http://kodi.wiki/view/Smartphone/tablet_remotes

The Distros
* OpenElec - http://kodi.wiki/view/OpenELEC
 * aimed at wide variety of hardware
 * bare Kodi
 * extend using plugins (not packages)
 * more mature and popular
* OSMC (was Raspbmc) - http://kodi.wiki/view/OSMC
 * Pi specific
 * debian with no desktop but with Kodi
 * simple and automatic
 * easy upgrades and access to software repos
* XBian
 * based on debian
 * has various options pre-installed and allows extensive customisation
 * includes SuperRepo
 * volume is btrfs so allows snapshots
 * fits on 2GB
* GeeXboX

#### Plex

* RasPlex - Plex front end for Plex server (it forked way back from XBMC and split front and back ends)
  * front end is light, leaving the backend to do the grunt work
  * only needs 2GB card
  * remote via LIRC or using Plex App on Android/iOS
  * see http://www.makeuseof.com/tag/easiest-raspberry-pi-media-centre-rasplex/

#### other

* Volumio (was RaspyFi) is more audio-oriented? - see Audi Hub for more
* PiMusicBox is also audio, more focused on social and streaming music
  



### Popular media centers

#### XBMC

watch
-----

XBMC <https://www.youtube.com/watch?v=1TjN_j5TcLk>

links
-----

<http://www.techsupportalert.com/content/best-free-mobile-media-player.htm>
<http://lifehacker.com/tag/media-center>

Troubleshooting
---------------

are there any HDMI diagnostics e.g. display EDID, such as linux apps
read-edid (in repos) and xFree86?

XBMC
----

### Guides

<http://wiki.xbmc.org/?title=XBMC_Quick_Start_Guide#Adding_music_to_the_library>
<http://download.xtreamer.net/Drivers/Ultra/PDF/XBMC-User-Guide-Rev1.pdf>
<http://tbueter.com/?page_id=324>
<http://lifehacker.com/5900626/create-a-kickass-seamless-play-everything-media-center-the-complete-guide>

### XMBC config

<http://wiki.xbmc.org/index.php?title=Media_sources>

### XMBC addons

Hulu - free TV content

<http://www.makeuseof.com/tag/5-amazing-addons-xbmc-media-center/>

NaxiX - loads and loads of sources
<http://www.makeuseof.com/tag/navix-ultimate-internet-media-source-xbmc-boxee/>

What is Bluecop repo?

Paid but recommended Apps
-------------------------

Mizuu

Plex

