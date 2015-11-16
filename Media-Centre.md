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

#### Kodi = eX-BMC project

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
  
## OSMC

### install options 

* direct install from OSMC site (used below)
* Install via NOOBS now fully supported

### prepare SD card

OSMC site's linux installer loads specialist SD creator, which then asks for root. This creates a 255MB FAT32 partition to expand on SD

See [Disks # Distro Images](https://github.com/artmg/MuGammaPi/wiki/Disks#distro-images) for more information.


### initial boot 

10 minutes of unattended install
Choose Country
Accept license
done

### Settings

Check DST on clock

### skin

The style of the interface can be changed by using different skins. OSMC uses ????? whereas RaspBMC uses Confluence.

### addons 

Add-ons are additional software to allow Kodi to do more. 

* Iplayer ( + settings / enable subtitles)
* You Tube

Lists of "current top 10 addons" often crop up, like http://www.htpcbeginner.com/best-kodi-addons-2015-for-cordcutters/ 

Addons are either scripts or plugins, written in Python - http://kodi.wiki/view/Python_development

#### addon repos

The default repository for OSMC addons is ... ????

There are additional addon repos, such as the list in http://kodi.wiki/view/3rd_party_add-on_repositories and there are also agregator repos like https://superrepo.org/ 

#### manual addon installation 

If you don't want to fully trust an entire repo, but just wish to install a single addon

http://kodi.wiki/view/HOW-TO:Install_add-ons_from_zip_files

Settings - Addons - .. - install from zip file 

Of course you will not get the updates, as you would with a repo, but you do retain full control.

If you wish to push the file from another computer you can use SCP

    scp Downloads/plugin.video.pluginname.1.1.1.zip osmc@192.168.1.2:.

#### Iplayer

Using BBC Iplayer assumes you have a UK-based ISP. Some people claim to use proxy-type internet services to circumvent this, but this is of course against their terms of service.

BBC have recently modified their feed service from _Dynamite_ to _Nitro_ www.bbc.co.uk/blogs/internet/entries/bc82562e-ea9d-4655-982d-e6219b2c877b which has broken the most common iplayer plugin (written by https://github.com/joolswills JoolsWills).

The **get_iplayer** linux command line download https://squarepenguin.co.uk/guides/tv-download-guide/ is apparently still working, but not exactly a _ten-foot-interface_ way of watching TV. The official BBC iplayer website does work, but a browser is not something that Kodi currently offers, and the web interface is more touch oriented than TV remote controllable. 

There is an alternative to the broken iplayer plugin, mentioned at http://forum.kodi.tv/showthread.php?tid=221699&pid=2023859#pid2023859 which you can install using [manual addon installation](#manual-addon-installation)

### other notes

#### other software 

RPi Foundation sell codecs for h/w decoding HD MPEG2 and VC1
https://osmc.tv/help/wiki/pi2-codec
The purchased key is bound to the device serial #

#### devices 

##### keyboard

If you have issues with keyboard mappings,
first consider standard keyboard shortcuts
http://www.htpcbeginner.com/15-xbmc-keyboard-shortcuts/

will obkey fix specific issues? http://forum.kodi.tv/showthread.php?tid=210939

apparently, where the OS has shortcuts defined, Kodi will not see OnKey events
See how to resolve this for Ubuntu - http://forum.kodi.tv/showthread.php?tid=215696

##### media remote

##### drives

USB ports can perform faster RW than SD card, 
so consider booting from SD to s/w installed on USB drive
Also despite Pi only has USB 2.0, a USB 3.0 media drive may throughput more  
https://osmc.tv/help/wiki/pi-usb


## OLD NOTES to file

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

