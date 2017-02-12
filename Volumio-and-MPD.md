
Although Volumio can be used with its own built-in web interface, 
as well as sharing media sources across your network, 
it also comes with the MPD (Music Player Daemon) server built-in.
This page focuses on using your Audio Hub via an MPD client on your phone or computer.

1) Setting up RPi distro and networking
2) MPD services
3) MPD client features

see also:

* [Audio-Hub](https://github.com/artmg/MuGammaPi/wiki/Audio-Hub)
    * Other generic solutions for playing music 
* [Media Centre](https://github.com/artmg/MuGammaPi/wiki/Media-Center)
    * Full media centre solutions for Pi, rather than simple audio
* [https://github.com/artmg/lubuild/blob/master/help/use/Music-and-multimedia.md]
    * Includes MPD Clients for Remote Control of your Volumio / MPD device

For advanced configuration of other services see also:

* [https://github.com/artmg/lubuild/blob/master/help/configure/Networked-Services.md]
	* DLNA services like ReadyMedia 


## About Volumio

[https://volumio.org/]

Volumio is a dedicated distro, previously known as Raspyfi. 

It is based on Linux MPD (Music Player Daemon - see below).
It comes with a self-expanding installer ready to go onto an SD card 
and a simple browser-based interface to configure all options. 

Music can be based on an extended partition, another USB or on a NAS.


## Installer 

This is a dedicated distro, copied onto SD using dd, at which point it is ready to go

Download the installer from [https://volumio.org/], unzip it and dd it on to your micro SD card - 
see [https://github.com/artmg/MuGammaPi/wiki/Disks#distro-images] for help with this. 

### Options

If you hold music elsewhere, the minimum SD card size is 4GB (was 2GB), with 
recommended being 8GB to allow space for auto-update download & rollback 
[https://volumio.org/forum/what-the-minimum-size-micro-card-for-volumio-t5259.html]

### layout

Partition | Size  | Type | Explanation
----------| ----- |------|------------
1         | 64MB  | FAT  | boot
2         | 2.2GB | Ext4 | Initially contains Squash file (was 1.7, then 2.8)
3         | 400MB | Ext4 | Data (since Volumio 2) will expand to fill trailing space on first boot


If you want to add songs directly onto the SD card media, expand the partition as per FAQ entry: https://volumio.org/forum/faq-and-the-answers-for-t1545.html 

The alternative, to create an extra FAT32 partition on the end, would still leave you having to add an extra mount option for the partition and then create the symlink (see in FAQ https://volumio.org/forum/faq-and-the-answers-for-t1545.html ) and you still risk loosing the partition when re-flashing newer version.

Once you have done this you may copy files into /var/lib/mpd/music - if you are doing this remotely, then use the WEBRADIO share as this one is non symlinked to a mount point, but is just a folder containing .pls files

### Quick Install

* Write the disk image [https://github.com/artmg/lubuild/blob/master/help/configure/write-Distro-to-flash.md#choice--simpler---dd]
	* REMOVE .img from **unzip** command line
+ label extra partition
	* `sudo e2label    /dev/${MEDIA_DEVICE:0:3}3 $MEDIA_LABEL\_data`


### direct configuration

Volumio is designed to be easy to use, out of the box. With v2.041 it is generally far simpler to 
use a cabled ethernet connection to **http://volumio/** and change your configuration on the simple web GUI. 

Hostname, wifi ssid and key, music library location, all these and more are easy to change. 

### pre-set hostname

for details of how the squash file systems are initially set up see 
[https://volumio.org/forum/music-card-raspi3-volumio-rc1-t4185.html#p18854]

* FIRST eject and re-insert the SD card to remount with correct names

```
echo "Enter new hostname: "
read NEWHOSTNAME

MOUNT_POINT=$MEDIA_LABEL\_data
MEDIA_ROOT=/media/$USER/$MOUNT_POINT

sudo mkdir -p $MEDIA_ROOT/dyn/etc

sudo tee $MEDIA_ROOT/dyn/etc/hosts <<EOF!
127.0.0.1       localhost $NEWHOSTNAME
::1             localhost ip6-localhost ip6-loopback $NEWHOSTNAME ip6-$NEWHOSTNAME
ff02::1         ip6-allnodes
ff02::2         ip6-allrouters
EOF!

sudo tee $MEDIA_ROOT/dyn/etc/hostname <<EOF!
$NEWHOSTNAME
EOF!

# if you also want to set up your wifi then use
# credit [https://github.com/artmg/MuGammaPi/wiki/Rasbian-basics#configure-Wifi-from-command-line] but inserting $MEDIA_ROOT before file path
sudo mkdir -p $MEDIA_ROOT/dyn/etc/wpa_supplicant/
sudo tee $MEDIA_ROOT/dyn/etc/wpa_supplicant/wpa_supplicant.conf <<EOF!
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
    ssid="$WIFI_SSID"
    psk="$WIFI_PSK"
}
EOF!
```

* NB: this currently fails to change the Share Server name (etc/samba/smb.conf)
	- do this manually over ssh after completing install
* what about UPNP / Airplay ???
* 

### DAC hardware option

Many DAC drivers are also easy to configure automatically in Volumio.

* From the Web UI:
	* Volumio / Settings / Playback Options / Audio Output
	* I2S DAC = ON
	* DAC Model = (choose according to your hardware)
		* e.g. IQaudIO DAC Plus
	* Save

### Plugins

[https://volumio.github.io/docs/Plugin_System/Plugin_System_Overview.html]
[https://github.com/volumio/volumio-plugins/tree/master/plugins]


## Multi-room setup

### Configure DAC hardware

If using plain Raspbian you will need to configure the DAC manually 
according to the manufacturer's instructions. To avoid contention 
configure and test this before installing snapcast.

#### IQaudIO Pi-DAC+ Full HD Audio Card

* credit p27 [http://www.iqaudio.com/downloads/IQaudIO.pdf]
	- check the current config with `aplay -l`
		+ should show you the built-in bcm2835 devices (jack and hdmi)
	* `sudo editor /boot/config.txt`
	* comment out the line `# dtparam=audio=on`
	* add the line `dtoverlay=iqaudio-dacplus,unmute_amp`
	* sync and reboot
	- check the new config with `aplay -l`
		+ should show you 
		+ card 0: IQaudIODAC pcm512x-hifi-0 as card 0 Device 0 Subdevice 0
	* test as below

```
# Test alsa audio using commands and files built into raspbian
# play two channel voice test into device 0
speaker-test -D plughw:0 -c 2 -twav
# credit [https://polyvection.com/forums/topic/no-sound-from-my-plainamp/]
# credit [https://www.alsa-project.org/main/index.php/SoundcardTesting]
```

### Snapcast

Snapcast is specifically designed for multi-room audio, actively keeping clients playing in sync. On the master device you configure Volumio to pipe the audio out to SnapServer, then it plays through SnapClient both on the master and on any secondary devices. 

#### Install

* Don't bother with building from source, just install the packages...
	- not currently available in Debian
	* [https://github.com/badaix/snapcast#install-debian-packages]
	* Notes on package architecture
		* Raspbian is a port of Debian for `armel`
		* Pi 3 supports debian `armhf` (hard float) 

* For the Client omit the dpkg -i snapserver line
* For the Server use this all...

```
# check if you need to enter sudo password
sudo echo

# check the latest version at 
# [https://github.com/badaix/snapcast/releases/latest]
LATEST_VERSION=0.10.0

# download packages for Raspberry Pi architecture 
wget https://github.com/badaix/snapcast/releases/download/v$LATEST_VERSION/snapserver_${LATEST_VERSION}_armhf.deb
wget https://github.com/badaix/snapcast/releases/download/v$LATEST_VERSION/snapclient_${LATEST_VERSION}_armhf.deb


# OMIT THE NEXT LINE ON CLIENT
sudo dpkg -i snapserver_${LATEST_VERSION}_armhf.deb

sudo dpkg -i snapclient_${LATEST_VERSION}_armhf.deb

sudo apt-get update
sudo apt-get -f install -y
```

#### Client

For the client, that's it. There is a config file `/etc/default/snapclient` 
but it does not need tweaking

#### Volume controller

You might want to install the APK from snapcast github release folder 
onto your android device, but you would have to allow unknown sources 
in your Android security settings.

Alternatively, for a web UI see [https://github.com/atoomic/snapcast-volume-ui]


#### Server

After the server install the following is in /etc/mpd.conf
```
# Audio Output ################################################################
audio_output {
        type            "alsa"
        name            "alsa"
        device          "hw:0,0"
}

audio_output {
    type            "fifo"
    enabled         "no"
    name            "multiroom"
    path            "/tmp/snapfifo"
    format          "44100:16:2"
}

```
* `editor /etc/mpd.conf`
* Set `enabled "yes"`
	- should alsa section be commented out?
* set format to `48000:16:2`
	- this dramatically reduces dropouts by avoiding resampling
* try `mixer_type      "software"`
	- this allows you to control master volume with MPD
	- does not appear to control it with volumio web interface
* sync and reboot


For Volumio instructions see:

* [https://volumio.org/forum/multiroom-audio-output-from-volumio-with-snapcast-t3217.html]


* [https://volumio.org/forum/how-get-multi-room-sync-audio-working-t4685.html]


[Player setup](https://github.com/badaix/snapcast/blob/master/doc/player_setup.md#mpd-setup)

* 

### Other

#### icecast

Early multiroom solutions used the **icecast** radio service locally, with clients tuned to this source. [https://volumio.org/forum/multi-room-audio-system-with-raspberry-icecast-and-volumio-t2569.html] 


### Client-driven

see [Sound@Home](https://play.google.com/store/apps/details?id=com.digx.soundhome)
for other clients see [https://volumio.org/volumio-android-apps/]



## Advanced Configuration

Note that some attempts to tweak configuration files _might_ end up putting the software in 
an inconsistent state. If you do this you might need to restart from a clean disk image to 
workaround the issues you caused. 

If the option can be changed from the GUI, you are safest to change it there. If there 
is no GUI option or plugin, then this is how you can set up additional services.


### console access

```
# By default, ssh as user=root and password=volumio
ssh root@kitsnd
```

### direct changes to SD card

If you wish to access your configuration but can't connect over the network, 
for instance because you had fixed IP addresses or not yet configured wifi, 
you can whip out the SD card and modify the files there.

Volumio2 holds its linux root filesystem contents in a Squash Filesystem, 
which is on the second `volumio` partition, in `volumio_current.sqsh`

**T.B.C.** according to [https://volumio.org/forum/music-card-raspi3-volumio-rc1-t4185.html]
the contents of volumio_data/dyn are overlayed during boot, so might it be simpler to edit those?
e.g. `/media/$USER/volumio_data/dyn/etc`

```

# First back up the old filesystem
cd /media/$USER/volumio
mv volumio_current.sqsh volumio_current.backup.sqsh

# unsquash the files
mkdir -P /tmp/unsquashed
cd /tmp/unsquashed
unsquashfs /media/$USER/volumio/volumio_current.backup.sqsh

# NOW change your files in the /tmp/unsquashed folder

# resquash the modified files
mksquashfs /tmp/unsquashed/squashfs-root/ /media/$USER/volumio/volumio_current.sqsh
```


### Network 

To change force network details via config files use:

* /etc/resolv.conf
    * nameserver IP address
* /etc/hostname
    * computer name
* /etc/network/interfaces
    * fixed IP and gateway
    * wireless network settings (SSID/PSK)
        * change iface wlan0 inet `manual` to `dhcp`
        * add (indented) `wpa-ssid MySsidName` and `wpa-psk MySecret`
        * credit - [https://volumio.org/forum/configure-volumio-wifi-without-using-cabled-ethernet-t3953.html]

Note that your changes here will NOT be reflected if you go into Volumio's configuration interface.



## generic services





## DLNA test on Volumio

See also:

* advanced configuration of ReadyMedia 
	* [https://github.com/artmg/lubuild/blob/master/help/configure/Networked-Services.md]

By default MiniDLNA (now known as ReadyMedia) is installed but not configured

Is this config change the same as using web interface to click
 DLNA Library Server = ON

```
# https://volumio.org/forum/how-start-the-dlna-server-for-volumio-the-t2401.html
# uncomment out the line  media_dir=
vi /etc/minidlna.conf

service minidlna restart

### STILL TO DO 
# friendly name in minidlna.conf?
# or in /etc/upmpdcli.conf according to # credit - https://volumio.org/forum/faq-and-the-answers-for-t1545.html
# 

```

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






### Sharing local files 

e.g. to upload music to volumio local SD or USB storage via network

I want to "Upload music to Volumio over the network" which the [FAQ](https://volumio.org/forum/faq-and-the-answers-for-t1545.html) says is a breeze, but I cannot browse to the samba shares via PCManFM and they don't appear in Avahi Discovery

* local samba conf? - [https://github.com/volumio/Volumio-WebUI/blob/master/_OS_SETTINGS/etc/samba/smb.conf]
* any clues here? - [https://www.reddit.com/r/raspberry_pi/comments/3opic0/volumio_samba_shares/?ref=readnext_3]

See avahi.services file in MuGammaPi


## Music Player Daemon (MPD)

### Introduction

Linux Music Player Daemon (MPD) is a client-server architecture where MPD is controlled by Music Player Clients (MPC) - for more detail see [http://www.musicpd.org/]. the MPD wiki.

If you're not sure which MPC client to use, try starting on Android with **MPDroid** and Lubuntu perhaps with **QMpdClient**. For an exhaustive list of MPC clients see [http://mpd.wikia.com/wiki/Clients], or check out some of our choices at [https://github.com/artmg/lubuild/blob/master/help/use/Music-and-multimedia.md]. 

First we cover MPD in Volumio, then MPD in general, and the last sections are about installing MPD on its own.


### Volumio MPD specifics

#### File locations

* /var/lib/mpd - sources of music
    * music
        * add symlinks to your media files here (rather than copying the music itself, as this might not persist with upgrades or rebuild)
    * playlists
        * adding m3u files in here makes them available, but maybe symlinks to USB is more futureproof?
            * mkdir /mnt/USB/Playlists
            * ln -s /mnt/USB/Playlists /var/lib/mpd/playlists
            * MPD does not appear to enumerate subfolders so try...
                * cd /var/lib/mpd
                * ln -s /mnt/USB/Playlists playlists
        * each m3u file contains
            * line per track no quotes path to media file starting   USB/Media.COPY/ etc


* symlinks
    * NB: v1.5 and v1.55 bug - new symlinks fail to appear in the Browse tab according to [FAQ](https://volumio.org/forum/faq-and-the-answers-for-t1545.html)
        * create in a sub location for now!

### Playlists

split out the how to from the File Locations section above
```
# e.g. from ssh session on local 
cd /mnt
find "USB/Media.COPY/Music.COPY/artist folder/album folder" >>"USB/Playlists/my playlist name.m3u"
```
* see example script in [Lub Data Playlist.md]

### Web Cover Art

* sharing Cover Art easily with MPDroid [by creating a link in volumio web server](https://volumio.org/forum/web-server-for-covers-mpdroid-t456.html)
    * see also [http://www.katoemba.net/makesnosenseatall/forums/topic/mpodmpad-cover-art-and-volumio/]




