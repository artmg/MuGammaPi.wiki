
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


see also:
* [Audio Hub](https://github.com/artmg/MuGammaPi/wiki/Audio-Hub)
    * Simpler solutions for rendering audio files and web radio streams
* [https://github.com/artmg/lubuild/blob/master/help/use/Music-and-multimedia.md]
    * For more details on software including clients and especially regarding remote control


## Software

Note this is primarily about the installing the server software. 
See other options above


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
 * Pi and Cubox -specific
 * based on debian
 * has various options pre-installed and allows extensive customisation
 * includes SuperRepo
 * volume is btrfs so allows snapshots
 * fits on 2GB
* GeeXboX
 * seemingly less active and less popular

#### Plex

* RasPlex - Plex front end for Plex server (it forked way back from XBMC and split front and back ends)
  * front end is light, leaving the backend to do the grunt work
  * only needs 2GB card
  * remote via LIRC or using Plex App on Android/iOS
  * see http://www.makeuseof.com/tag/easiest-raspberry-pi-media-centre-rasplex/

#### other

* Volumio (was RaspyFi) is more audio-oriented
    * for details see [Audio Hub](https://github.com/artmg/MuGammaPi/wiki/Audio-Hub)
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


## OpenELEC / LibreELEC

OpenELEC turns a generic piece of hardware into a dedicated Kodi appliance. 
Rather than using an existing distro with Kodi pre-installed, it is a custom built Linux Embedded OS. 
There are generic 64/32-bit builds for most common graphics chipsets, as well as a Raspberry Pi build. 

There is also a recent fork called LibreELEC, created during a hiatus in OpenELEC development. 
Consider looking at both when investigating issues or features. 

See [http://wiki.openelec.tv/index.php/Main_Page] 
also Read me on Source pages [https://github.com/OpenELEC/OpenELEC.tv]

### Partitions ###

For information about installing OpenELEC 
as Triple Boot on top of Windows and Ubuntu, 
see [https://github.com/artmg/lubuild/blob/master/help/configure/Disks-and-layout.md]


### Installation ###

* credit - [http://wiki.openelec.tv/index.php/Dual_Boot]
* see also [http://wiki.openelec.tv/index.php/Manual_Installation]

* Copy Files
* add to grub
* ensure the partition was set as BOOTable

#### download OpenELEC

<http://openelec.tv/get-openelec>

circa 150MB

Open the archive and copy the files to the SYS partition

#### add to GRUB

see Dual Boot article


#### install Browser

Opera -
<http://mymediaexperience.com/how-to-install-xbmc-linux-in-15-minutes-with-openelec/>


```
#!/bin/sh
#
# /etc/grub.d/40_custom
# credit - http://wiki.openelec.tv/index.php/Dual_Boot
#
exec tail -n +3 $0
# This file provides an easy way to add custom menu entries.  Simply type the
# menu entries you want to add after this comment.  Be careful not to change
# the 'exec tail' line above.
#
menuentry "OpenELEC" {
   search --set=root --label OE_SYSTEM --hint hd0,msdos9
   linux /KERNEL boot=LABEL=OE_SYSTEM disk=LABEL=OE_DATA quiet
}
menuentry "OpenELEC debugging" {
   search --set=root --label OE_SYSTEM --hint hd0,msdos9
   linux /KERNEL boot=LABEL=OE_SYSTEM disk=LABEL=OE_DATA debugging
}

```

#### hardware compatibility ####

DMI: Acer Aspire Revo R3600/MCP7A, BIOS P01-A02 04/30/2009

```
 A start job is running for Xorg Server

 Started Xorg Server / Fluxbox / Started Kodi Media Center
 Reached target Kodi Mediacenter interface
 
 failed to start xorg.
 is your GPU supported?
```

* lspci output
    * most components NVIDIA Corporation MCP79 xxxxxxx
    * except wifi is Qualcomm Atheros AR242x / AR542x Wireless Network Adapter
    * VGA Compatible controller [0300]: NVIDIA Corporation ION VGA [10de:087d] (revb1)
* Specs (from a review in 2009)
    * Uses NVidia ION GPU (rather than integrated Intel GPU) for improved HD playback rendering
    * 1.6GHz Atom 230 + NVidia GeForce 9400M graphics
        * Graphic RAM: 256MB ?
    * does it have HDMI out as well as VGA?
    * 2GB RAM ?
    * 160GB HDD

In version 6, need to use the **OpenELEC Nvidia_Legacy Builds** for older devices including ION. 
From version 7 these merge with the Generic Builds. 


### OpenELEC Upgrades

If you want to perform an offline upgrade:

* download the Update .tar file for your hardware and version from [http://openelec.tv/get-openelec/]
* check you can ssh to the OpenELEC box (see below)
* use SCP to copy the file to the folder `/storage/.update/`
* see [http://wiki.openelec.tv/index.php/Updating_OpenELEC#Using_SCP_or_SSH] for more details

For the moment OpenELEC and LibreELEC upgrades are inter-changeable, allowing flexible movement. 
This may change as the forks diverge. 


### Services

#### UPnP / DLNA

* Settings / Services / UPnP / Allow control of XBMC via UPnP: CHECK
* (also Services / General / Device Name)
* help - [http://kodi.wiki/view/UPnP/Client]
* Issues:
    * UPnP/DLNA Service does not appear
        * SSDP cannot see server
        * tried also enabling AirPlay - no change
        * what does **kodi.log** show?
        * try exiting and restarting Kodi
            * option to start Kodi only after the network is available (OpenElec)
            * [http://openelec.tv/forum/134-usage/75765#157229]
        * others having similar? [http://forum.kodi.tv/showthread.php?tid=214187]
        * try workaround in [https://discourse.osmc.tv/t/upnp-dlna-not-working/8020]


#### ssh

Probably enabled by default. This is the simplest way to gain command line access to OpenElec. 
```
# default password is openelec
ssh root@MyDeviceName
```

#### tethering

##### Tethering Issues

In v6.0 and 6.0.3 the tethering seems to fail on authentication from the client. 
Tried a workaround to dhd config op_mode options - no difference. Seems to also need static IP

v7 Beta 3 (6.95.3) seems to still have issue (although some report it now works [http://openelec.tv/news/22-releases/176-beta-openelec-7-0-beta-1-released]). Now trying 7.0.0 [http://openelec.tv/news/22-releases/181-stable-openelec-7-0-released]

It _may_ be an issue with a specific wifi card, but dmesg on client shows ONLY authentication issues.
How to diagnose on openelec?


see also:
* static IP seems to help [http://openelec.tv/forum/69-network/81238-raspberry-pi-3-wifi-tethering-query#165938]
* Not much help - [http://openelec.tv/forum/88-wlan/82845-wifi-tethering-constant-connection-failures#167104]
* OSMC dev wants to stick to conman [https://discourse.osmc.tv/t/tethering-wired-to-wireless-fails-with-invalid-password/18867]
* 


###### Tethering implementation


```
# Source: OpenELEC.tv/packages/network/connman/package.mk
#/etc/connman/main.conf
# copied from ../src/main.conf
# updated by sed to include...
TetheringTechnologies = wifi
PersistentTetheringMode = true
NetworkInterfaceBlacklist = vmnet,vboxnet,virbr,ifb,docker,veth
```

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

