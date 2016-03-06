
## Requirement

* Software to play audio files and online streams
* headless Raspberry Pi hardware (no screen or keyboard)
* remote control from android app

## Software

### Kodi (overkill?)

The requirements CAN be met by using Kodi software, 
but this actually offers a much wider range of features 
and may therefore also take longer to configure. 
For more on Kodi please see [Media Centre](https://github.com/artmg/MuGammaPi/wiki/Media-Center)

### Dedicated Distros

These are aimed at RPi hardware and use MPD as (part of) their music system:
* volumio (previous Raspyfi) - https://volumio.org/
* Archphile - http://archphile.org/

others may include:
* PiMusicBox - http://pimusicbox.com/
* Voyage

'personal' projects include:
* http://www.woutervanwijk.nl/pimusicbox/



### Music Player Daemon (MPD)

Linux Music Player Daemon (MPD) is a client-server architecture where MPD is controlled by Music Player Clients (MPC). It is available for the Pi with dedicated distros, such as mpdpup

see http://www.musicpd.org/ the MPD wiki

For an exhaustive list of MPC clients see http://mpd.wikia.com/wiki/Clients but to get started on Android consider MPDroid and Lubuntu perhaps QMpdClient

Simple way to use MPD with android client: http://www.instructables.com/id/Linux-music-server-controlled-by-an-Android-device/

### setup

    # mkdir /media/Music
    # chmod -R 777 /media/Music
    # credit - http://www.raspyfi.com/ho-to-install-mpd-on-an-existing-debian-installation-on-raspberry-pi/

    # credit - http://www.instructables.com/id/Linux-music-server-controlled-by-an-Android-device/
    sudo apt-get update && sudo apt-get install -y mpd
    
    sudo nano /etc/mpd.conf
    # ? bind_to_address "any"
    
    sudo /etc/init.d/mpd restart

    # other packages required?

    # does this sort perms issues? - http://www.reddit.com/r/raspberry_pi/comments/1w8ia0/raspberry_pi_mpd_server/

    # alternative using archlinux (quicker boot if you don't need HDMI)
    # http://hempeldesigngroup.com/embedded/stories/raspberry-pi-setup-as-mpd-sever/
    
    # troubleshooting - http://mpd.wikia.com/wiki/Music_Player_Daemon_HOWTO_Troubleshoot
    # ArchLinux page on setup - https://wiki.archlinux.org/index.php/Music_Player_Daemon
    # ArchLinux page on troubleshooting https://wiki.archlinux.org/index.php/Music_Player_Daemon/Troubleshooting
    # or consider whether mopidy might be simpler https://docs.mopidy.com/en/latest/installation/raspberrypi/


## Volumio

This is a dedicated distro, copied onto SD using dd, at which point it is ready to go

https://volumio.org/

download the installer, unzip it and dd it on

This creates a small 79MB FAT boot partition and a main EXT3 parition (currently 1.7G). 

If you want to add songs directly onto the SD card media, expand the partition as per FAQ entry: https://volumio.org/forum/faq-and-the-answers-for-t1545.html 

The alternative, to create an extra FAT32 partition on the end, would still leave you having to add an extra mount option for the partition and then create the symlink (see in FAQ https://volumio.org/forum/faq-and-the-answers-for-t1545.html ) and you still risk loosing the partition when re-flashing newer version.

See [Disks # Distro Images](https://github.com/artmg/MuGammaPi/wiki/Disks#distro-images) for more information.

Once you have done this you may copy files into /var/lib/mpd/music - if you are doing this remotely, then use the WEBRADIO share as this one is non symlinked to a mount point, but is just a folder containing .pls files



#### console access

By default, ssh as user=root and password=volumio

#### reconfigure

If you modify your network configuration and can't connect over the network because you had fixed IP addresses, you can whip out the SD card and modify the files:

* /etc/network/interfaces
    * fixed IP and gateway
* /etc/resolve.conf
    * nameserver IP address
* /etc/hostname
    * computer name

Note that your changes here will NOT be reflected if you go into Volumio's configuration interface.

#### announce the shares

Any local music files are shared automatically as part of the default configuration. 
To improve your ability to see these shares on the network you could ensure that Avahi announces them. 

```
# Manually add a generic Samba entry into the local list of services to advertise 
cat > /etc/avahi/services/smb.service <<EOF!
<?xml version="1.0" standalone='no'?>
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">
<service-group>
 <name replace-wildcards="yes">%h</name>
 <service>
   <type>_smb._tcp</type>
   <port>445</port>
 </service>
</service-group>
EOF!

# restart the Avahi service
service avahi-daemon restart
```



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

As an alternative to the on-board audio chipset, use an external sound card or USB DAC. 
Even cheap devices may give an improved sound quality:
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

