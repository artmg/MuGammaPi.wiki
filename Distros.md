
On one hand the Pi is about mucking around to learn, 
but on the other hand it can also be a pretty cool, cheap and quick to deploy solution 
for some of those common "how could I ..." questions around the edge of IT, media, gaming, robotics, security, etc, etc

The **quick to deploy** bit hinges on the _Ready to Rock_ **Distributions** (or _'Distro'_ s) 
that kindly geeks out there have already _Rolled_ on your behalf 
(well their behalf, normally, but in a very altruistic way :)

Here is a collection of some of the interesting Distros we have come across

### Media Centres ###

Sitting in front of a screen and speakers to consume audio and video (AV) content, especially with a simple interface that works with a handful of remote buttons.

* **OSMC** (was Raspbmc)
    * [http://kodi.wiki/view/OSMC]
    * Pi-centric Kodi on Debian with no Desktop
        * might be expanding to include other hardware platforms?
    * Simple quick and automatic XBMC-style media center
    * for install procedures see [MuGammaPi Media Centre](https://github.com/artmg/MuGammaPi/wiki/Media-Centre)
* **OpenELEC**
    * [http://kodi.wiki/view/OpenELEC]
    * Barebones Kodi
    * supports very wide range of h/w platforms
    * minimal install, based on JeOS for maximum efficiency
    * extended through "plugins" - traditional OS packages are not available.
    * for install procedures see [MuGammaPi Media Centre](https://github.com/artmg/MuGammaPi/wiki/Media-Centre)
* XBian
    * Debian super Kodi with options coming out of your ears
* RasPlex
    * Plex front end for Plex server (old forked from XBMC)
    * see [http://www.makeuseof.com/tag/easiest-raspberry-pi-media-centre-rasplex/]
* Kodibuntu
    * best of both worlds - full browser included (and ANY other software too)
    * what is it's value over Lub + Kodi on top ???


### Audio Hubs ###

Throwing sound to where it is wanted - see [MuGammaPi Audi Hub](https://github.com/artmg/MuGammaPi/wiki/Audio-Hub) for full details, but here are a couple of examples:

* **Volumio** (was RaspyFi) - Quick and simple audio server - MPD sends sound out of the headphone jack, and media is served over the Network via Samba and other protocols. 
* PiMusicBox is also audio, more focused on social and streaming music - see Audio-Hub article

### Networking and Security ###

* OpenWRT - http://wiki.openwrt.org/toh/raspberry_pi - or see [step by step OpenWRT on Pi](http://computers.tutsplus.com/articles/installing-openwrt-on-a-raspberry-pi-as-a-new-home-firewall--mac-55984)
* IPFire - dedicated firewall with Stateful Packet Inspection (SPI) and numerious other features including Content Filtering, VPN. There is also Dialup modem support, but that would rely on a USB ADSL modem with compatible drivers. Unfortunately IPFire [state](http://wiki.ipfire.org/en/hardware/arm/start) that they are not strong on ARM architecture, and currently support only the Pi 1 B, with no plans to support the Pi2.
* pfSense ?
* _(or ZeroShell? or NST? or PacketFence?)_

Some of these might be better if you added a [second Ethernet](http://elinux.org/RPi_USB_Ethernet_adapters) - check out some [different performance measures via Wifi vs. Fast Ethernet vs. Gigabit Ethernet](http://www.midwesternmac.com/blogs/jeff-geerling/getting-gigabit-networking). 

### Games ###

* **RetroPie** - play old fashioned games using a variety of proper game controllers (including PlayStation and XBox) (see [MuGammaPi RetroPie](https://github.com/artmg/MuGammaPi/wiki/RetroPie))
* **Minecraft Pi** is a great, fun and visually engaging introduction to coding using Python. It is built onto the 'default' NOOBS distro, but you can also find it on the slimmed down [Kano](http://www.kano.me/downloads) distro along with Chromium browser.

### minimalist ###

Keeping things light and quick, with only the minimum required - these are good for building on to make dedicated devices for a specific project.

* **Raspbian Lite** is a cut down image, but with the full library of Raspbian applications available if you need - a great balance for many purposes - see [https://github.com/artmg/MuGammaPi/wiki/Raspbian-basics]
* **Minibian** - starting from a command line terminal with only the bare essentials, you can add in your own choice of components from the rich variety of packages in the Raspbian universe (backed by Debian).

Other candidates to be reviewed for this section include:

    Yocto, Tiny Core Linux (using a more 'embedded' style of running in memory), DietPi, Arch

Also rans include:
* SliTaz tries to be lightweight but still cram in as many mini server tools as it can, and a smattering of clients too. 

### and more ###

The Embedded Linux project has an extensive list of distributions that have been customised or adapted for the Raspberry Pi:

* http://elinux.org/RPi_Distributions

## Installing ##

Although different Distros have their own specific installation instructions, most of them are based on the following process:

* download the distro image
* write the image to an SD card
* insert the SD card into your Pi
* (optionally expand partitions where required)
* continue with the distro-specific installation instructions

For help with writing your distro image to the SD card please see:

* [https://github.com/artmg/Lubuild/master/help/configure/write-Distro-to-flash.md]
* [https://github.com/artmg/MuGammaPi/wiki/Disks#distro-images]

For instruction on writing images from Windows PCs see 
[https://www.raspberrypi.org/documentation/installation/installing-images/windows.md] 
