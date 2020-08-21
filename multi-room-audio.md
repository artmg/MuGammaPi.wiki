

## Intro

Although there are some projects with capabilities for sharing or sending playlists 
between players based in different rooms, or zones, of your house (or office, etc) 
the problem is usually that some play with a very slight delay, 
which is off-putting to the human ear. 

This article looks at technologies for local streaming 
of audio from one room to another, especially where 
the timing can be syncronised

see also:

* [Volumio and MPD](https://github.com/artmg/MuGammaPi/wiki/Volumio-and-MPD)
    * Dedicated headless music player distro based on MPD - see intro below
    * snapcast volume web ui
* [Media Centre](https://github.com/artmg/MuGammaPi/wiki/Media-Center)
    * Full media centre solutions for Pi, rather than simple audio
* [Audio Hub](https://github.com/artmg/MuGammaPi/wiki/Audio-hub)
	* looks at software for playing audio files, especially music
* https://github.com/artmg/lubuild/blob/master/help/use/Music-and-multimedia.md
    * Common clients for audio server software
    * options for remote control
    * architecture of DLNA / UPnP
    * how to create and manage playlist files
    * lots of other useful info
* [Audio & Video diagnostics](https://github.com/artmg/lubuild/blob/master/help/diagnose/audio-video.md)
	* troubleshooting devices and configuration for Audio and Video input and output


**Note:** the last 30% of this article is focussed on A2DP audio sinks (Bluetooth audio receivers) 
and should be moved **OUT**.



## Snapcast

This uses a project called SyNchronous Audio Player, 
which transmits chunks of your music across your home network 
and ensures they are all played simultaneously. 

Snapcast is specifically designed for multi-room audio, actively keeping clients playing  in sync. On the master device you configure your player to pipe the audio out to  SnapServer, then it plays through SnapClient both on the master and on any secondary  devices. 

This makes it a self-managing networked Audio Repeater. 
See `Volume Controller` below for how to balance volume levels between nodes. 

### Install

#### Raspbian install

These are command line instructions for setting up both the client and the server 
on Raspbian Lite (tested with Jesse build Nov 2016). 

* Don't bother with building from source, just install the packages...
	- not currently available in Debian
	* [https://github.com/badaix/snapcast#install-debian-packages]
	* Notes on package architecture
		* Raspbian is a port of Debian for `armel`
		* Pi 3 supports debian `armhf` (hard float) 

* Set True or false whether you want the server as well 

```
### Prepare
# check if you need to enter sudo password
sudo echo

# check the latest version at 
# [https://github.com/badaix/snapcast/releases/latest]
SNAPCAST_VERSION=0.17.0
# only set this next one if the DEB has a -1 suffix on the version number
SNAPCAST_DEB_SUFFIX=${SNAPCAST_VERSION}-1
# set this to false if you don't want to...
SNAPCAST_INCLUDE_SERVER=TRUE

### Download

# download packages for Raspberry Pi architecture 
if [[ $SNAPCAST_INCLUDE_SERVER = TRUE ]] ; then ( 
  wget https://github.com/badaix/snapcast/releases/download/v$SNAPCAST_VERSION/snapserver_${SNAPCAST_DEB_SUFFIX:-$SNAPCAST_VERSION}_armhf.deb
) ; 
fi
wget https://github.com/badaix/snapcast/releases/download/v$SNAPCAST_VERSION/snapclient_${SNAPCAST_DEB_SUFFIX:-$SNAPCAST_VERSION}_armhf.deb

### Install packages and dependencies

if [[ $SNAPCAST_INCLUDE_SERVER = TRUE ]] ; then ( 
  sudo dpkg -i snapserver_${SNAPCAST_DEB_SUFFIX:-$SNAPCAST_VERSION}_armhf.deb
) ; fi
sudo dpkg -i snapclient_${SNAPCAST_DEB_SUFFIX:-$SNAPCAST_VERSION}_armhf.deb

# add any missing dependencies
sudo apt update
sudo apt -f install -y


cat <<EOF! | sudo tee /etc/default/snapclient 
# defaults from installed /etc/default/snapclient file
START_SNAPCLIENT=true
USER_OPTS="--user snapclient:audio"

# run sudo snapclient --help to see options available
# and sudo snapclient --list to see PCM devices for soundcard option

SNAPCLIENT_OPTS="--soundcard 1 --host localhost"
EOF!

```

#### Arch Linux

For regular ArchLinux the package is also available from AUR at https://aur.archlinux.org/packages/snapcast/ (see https://wiki.archlinux.org/index.php/Arch_User_Repository#Installing_packages) but that would likely not work on ArchinuxArm.

```
# Build snapcast from source
# credit - https://github.com/badaix/snapcast/blob/master/doc/build.md

sudo pacman -S git

git clone https://github.com/badaix/snapcast.git
cd snapcast/externals
git submodule update --init --recursive

cd ..

sudo pacman -S base-devel
sudo pacman -S alsa-lib avahi libvorbis flac alsa-utils

# either build and install both

make

sudo make installserver
sudo make installclient

# or just make and install client

cd client
make

sudo make install
cd ..

```

#### SnapOS

This is a BuildRoot-based embedded OS 
created by the SnapCast author. 
Buildroot allows you to created a custom 
embedded OS image from a linux PC.

For instructions see:

https://github.com/artmg/MuGammaPi/wiki/buildroot#snapos


### Client

For the client, that's it. There is a config file `/etc/default/snapclient` 
but it should not need tweaking. It normally finds the host using bonjour, 
but if you have multiple hosts you can specify which in there. 

#### Lubuntu manual control

If you have installed on Ubuntu derivatives using the instructions above, 
this will create a service to run automatically as the snapclient user, 
but that might not give you the control you want.

If you want to change the user context
```
sudo editor /etc/default/snapclient
sudo systemctl restart snapclient.service 
```

However that still doesn't make it easy to start, stop and change audio 
settings (volume and output) on the fly, so you can create a shortcut for 
a manual start in your own context:

```
#disable the service
sudo systemctl disable snapclient.service 

# create the icon
cat <<EOF > .local/share/applications/snapclient.desktop
[Desktop Entry]
Encoding=UTF-8
Type=Application
Name=SnapCast client
Exec=lxterminal --title="SnapCast client" --command="snapclient"
Terminal=false
Categories=AudioVideo;Player;Audio;Mixer
Comment=Start the SnapCast client
GenericName=Synchronised Audio Player
Icon=sound
Keywords=Player;snapclient;snapcast
EOF
```


#### Lubuntu Pulse

If you have issues with audio volume, first check the log or command output to see
```
ServerSettings - buffer: 1000, latency: 0, volume: 100, muted: 0
```
which should not be muted - if in doubt also check the any multiroom 
volume control app you may have set up.

Otherwise try diagnosing using the `pavucontrol` GUI audio settings app, 
or using `pactl` on the command line. 

```
# find the current sink inputs
pactl list sink-inputs
# see which client is snap
pactl list short clients
# see full details
pactl list clients
```


#### macOS Snapclient build

```
### Install Prerequisites

# credit https://github.com/badaix/snapcast/blob/master/doc/build.md#macos-native

# 1. command line to for xcode tools

$ xcode-select --install

# accept when prompted to Install around 130 MB of command line dev tools

# 2. installed homebrew from http://brew.sh/

# 3. required libraries
$ brew install flac libsoxr libvorbis boost opus

### Obtain Source

# 4. load the source version you want

$ git clone https://github.com/badaix/snapcast/

# no longer using...
# git submodule update --init --recursive

$ cd snapcast/
$ git checkout develop
$ git branch -v


### Build Snapclient

$ cd client
$ make TARGET=MACOS

# this gave only one warning (macos support is experimental) and created: 
# snapclient  browseZeroConf  player  decoder
# and  controller.o  time_provider.o  client_connection.o  stream.o  snapclient.o

$ sudo make install TARGET=MACOS

# echo macOS
# macOS
# install -s -g wheel -o root snapclient /usr/local/bin/snapclient
# install -g wheel -o root snapclient.1 /usr/local/share/man/man1/snapclient.1
# install -g wheel -o root etc/snapclient.plist /Library/LaunchAgents/de.badaix.snapcast.snapclient.plist
# launchctl load /Library/LaunchAgents/de.badaix.snapcast.snapclient.plist
```

Note that this installs the program as a launchd 'service'
so you would control it using the following commands:

```
# suspend the service
launchctl unload /Library/LaunchAgents/de.badaix.snapcast.snapclient.plist

# rei
launchctl unload /Library/LaunchAgents/de.badaix.snapcast.snapclient.plist
```

##### macOS Snapclient diagnostics

```
which snapclient
snapclient --version
snapclient --help

sudo launchctl unload /Library/LaunchAgents/de.badaix.snapcast.snapclient.plist
snapclient

snapclient --logfilter *:debug
```

if that doesn't stop the service use

```
ps -a | grep snap
sudo launchctl list | grep snap
sudo launchctl remove de.badaix.snapcast.snapclient
```

Now you will be able to see the detailed Info logs on the console

```
# this DOESN'T show much
log show --style syslog  --predicate 'senderImagePath contains[cd] "snap"' --info --last 48h
```


### Server

Snapcast server reads PCM chunks from the named pipe /tmp/snapfifo, so can transmit any PCM audio you can send to this file.

The Snapcast transmissions use TCP port 1704, 
previously registered to IANA as bcs-broker, 
from knoware.nl. 
The developer still hopes to publish details of the 
Snapcast binary streaming protocol.

The Snapcast Control protocol uses TCP port 1705, 
previously registered to IANA as Slingshot, 
a financial market data feed protocol from the nineties. 
The developer has published the API details at 
https://github.com/badaix/snapcast/blob/master/doc/json_rpc_api/v2_0_0.md

#### mpd source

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

For more help see 

* [Snapcast player setup](https://github.com/badaix/snapcast/blob/master/doc/player_setup.md#mpd-setup)

#### other sources

The config above demonstrates using mpd as a source, 
but librespot (https://github.com/badaix/snapcast/issues/208) and mopidy are also valid sources.

According to https://github.com/badaix/snapcast/blob/master/doc/player_setup.md#alsa the suggested input pipelines to snapserver's snapfifo pipe are:

* Alsa: alsa file plugin, configured in asound.conf using pcm.writeFile
* Pulse: pulseAudio pipe sink, configured by command pacmd load-module module-pipe-sink 

You are at liberty to configure multiple pipe files, e.g. `/tmp/snapMPDfifo` for MPD and `/tmp/snapBluefifo` for Bluetooth. 

##### Multiple sources - auto install

There is a very handy collection of install scripts 
for various different audio sources:
bluetooth, airplay, spotify, upnp, etc

https://github.com/nicokaiser/rpi-audio-receiver

This installs most items as a service, 
however we want *Bluetooth* and *Spotify* to be 
executed directly by Snapcast so that it grabs 
the audio from those sources via `stdout`.

However we are currently using our **own fork**, 
whilst waiting for upstream PR to be accepted, 
to allow Shairport variables before reverting to upstream. 

**Update** PR now accepted, use upstream instead

###### Clone

```
sudo apt install -y git

git clone https://github.com/artmg/rpi-audio-receiver.git
cd rpi-audio-receiver
```

###### Shairport prep

```
# for latest release see https://github.com/mikebrady/shairport-sync/releases
export SHAIRPORT_VERSION=3.3.5 
# make sure Shairport install will run with alternative settings
export SHAIRPORT_CONFIGURE="--with-stdout --with-metadata --with-avahi --with-ssl=openssl --with-soxr"
```

###### Begin installation

`./install.sh`

###### Bluetooth

* Say yes to run bluetooth script
* configure `asound.conf` following https://github.com/badaix/snapcast/blob/master/doc/player_setup.md#alsa

NB: If you later wish to alter the 'pretty name' that Bluetooth announces, then see 
https://github.com/artmg/lubuild/blob/master/help/diagnose/hardware.md#bluetooth-devices

###### Shairport install

* say yes to install

###### Spotify

* say No to install script
	* do **not** use rpi-audio-receiver version
	* that installs *spotifyd* as a service
	* we want to run **librespot** from snapserver
* For now we use https://github.com/dtcooper/raspotify/
	* we might consider using the cargo package

```
wget https://dtcooper.github.io/raspotify/raspotify-latest.deb

sudo dpkg -i raspotify-latest.deb
sudo apt-get -f install

sudo systemctl disable --now raspotify # disable the service as snapcast runs the process itself

```

* configure options via `/etc/default/raspotify`
	* including any command line options for librespot
	* https://github.com/dtcooper/raspotify#configuration
* other help:
	* config snippets and how to log librespot events 
		* https://digitmind.net/en/build-your-own-multiroom-audio-system-with-raspberry-pi/
	* stream syntax https://github.com/badaix/snapcast/blob/master/doc/player_setup.md#spotify
	* snapcast issue resolution https://github.com/badaix/snapcast/issues/425
	* other use https://github.com/djmaze/librespot-snapserver

###### Shairport after

```
sudo systemctl disable --now shairport-sync # disable the service as snapcast runs the process itself
```

###### example snapserver config

```
sudo tee -a /etc/snapserver.conf <<EOF!
# help - https://github.com/badaix/snapcast/blob/master/doc/player_setup.md

# Name is what will appear when choosing the stream using snapcast API

[stream]
stream = pipe:///tmp/snapfifo?name=Bluetooth
stream = pipe:///tmp/snapMPDfifo?name=MPD
stream = airplay:///shairport-sync?name=Airplay&devicename=Kitchen%20sink%20airplay&port=5050
stream = spotify:///librespot?name=Spotify&username=userIdNotEmail&password=NotSureHowToEncodeSpecialChars&devicename=MyAudioIn&bitrate=320
EOF!
```



##### old notes on Bluetooth sources

For Bluetooth sources:

* Bluetooth as snapserver source via pulse /tmp/fifobt
	* https://github.com/badaix/snapcast/issues/108#issuecomment-248936293
* User context issues with bluealsa 
	* https://github.com/badaix/snapcast/issues/379
* for general advice on using the Bluetooth Audio Sink profile to receive audio, including pairing and connecting, see https://docs.google.com/document/d/12cK4heNd7kY3jYZI_sW1AD407dn_ds-9zZdX4qs-TJg/edit

See more below (_link_ to other article once moved OUT) for using Bluetooth A2DP as a source.

###### Auto switching

Although these solutions can provide snapserver with 
a bluetooth A2DP source as an input, 
would it be feasible to automatically switch sources? 

How could we satisfy the following use case: 

* play an MPD-controlled source by default
* accept incoming bluetooth A2DP connections
* automatically switch snapserver over to the BT when connected
* automatically revert to the MPD source when disconnected
* could MPD player status be used in the logic (e.g. do not switch to BT Sink when MPD is playing)


### Diagnostics

If you get no audio on clients, check server status quickly via Android app

Log onto server and check with `sudo service snapserver status`


### Volume controller

Snapcast has an API for balancing the volume 
between different 'rooms' playing snap streams. 

#### Android APK

There is a simple and quick Android client. 
Thanks to the efforts of other developers, 
badaix has integrated their APK generation 
upstream to create the Play Store app:

https://play.google.com/store/apps/details?id=de.badaix.snapcast

As well as for tweaking volume and listening, 
this can be a useful tool for diagnosing 
the status of Snapcast deployment on your network. 

Note that you also appear to be able to create 
groups and add members with this app. 
Not sure where else this can be done. 


#### Home Assistant plugin

See https://github.com/artmg/MuGammaPi/wiki/home-automation

This easy to use plug in 
scans as startup to find all snapclients in your network 
and for each one it allows you to control 
volume, mute and source. 

It also finds any defined groups, and allows you to 
control them in the same way, 
although I have not yet found if it can also 
manage group memberships. 


#### snapcast-volumio-ui

For this Dancer2 application, written in perl, ready to be deployed onto volumio's plack web engine, see [Volumio and MPD](https://github.com/artmg/MuGammaPi/wiki/Volumio-and-MPD)

### Integrations

#### Other players

As well as the sound sources above, including Spotify, 
here are some integrations with other audio players. 

##### Volumio

For Volumio instructions see:

* [https://volumio.org/forum/multiroom-audio-output-from-volumio-with-snapcast-t3217.html]
* [https://volumio.org/forum/how-get-multi-room-sync-audio-working-t4685.html]

##### Kodi

* although the logical requests have been made
	* e.g. [https://discourse.osmc.tv/t/multiroom-audio-via-snapcast/16836]
+ the limitation on Snapcast with Kodi is that it's linux only
	* [http://forum.kodi.tv/archive/index.php?thread-285516.html]




## Example builds

### Arch Linux Arm

This is a build with MPD and snapcast

```

#### Base OS install

MEDIA_DEVICE=sdbX
MEDIA_LABEL=mySDcard
IMAGE_FILENAME=/path/to/ArchLinuxARM-rpi-2-latest.tar.gz
NEWHOSTNAME=myHostname
USER_NAME=mpd
USER_GROUP=mpd
USER_DESC="Music Player Daemon"
USER_PWD=secret
ROOT_PWD=stronger

# NB: Wired Ethernet for now!

# follow instructions in [https://github.com/artmg/MuGammaPi/wiki/arch-linux-install]

#### Audio hardware

sudo pacman -S alsa-utils
# for changes to /boot/config.txt see
# [https://archlinuxarm.org/wiki/Raspberry_Pi]
sudo tee -a /boot/config.txt <<EOF!
dtparam=audio=on
## If you experience distortion using the 3.5mm analogue output:
#audio_pwm_mode=2
EOF!

# if you have a DAC you may need further changes, see
# [https://github.com/artmg/MuGammaPi/wiki/Audio-Hub#dac-drivers]
# NB DACs use I2S (streaming, fire and forget) NOT I2C (Command)


#### Install Music software

##### MPD, ympd - not currently adding upmpdcli

sudo pacman -S mpd 
sudo pacman -S ympd 
sudo pacman -S nfs-utils

PACKAGE_NAME=snapcast
# see [https://github.com/artmg/MuGammaPi/wiki/arch-linux-install#aur-packages]

sudo systemctl enable mpd
sudo systemctl enable ympd
sudo systemctl enable snapserver
sudo systemctl enable snapclient


#### configure

##### nfs

# NB instead of using FQDN either
# a) work out why DHCP client does not pick up suffix
# b) add suffix e.g. via /etc/dhcpcd.conf with `option domain-name "domain1.com";`

# nfs variables
NFS_SERVER=MyNAS.fqdn
NFS_EXPORT=Music
LOCAL_MOUNT=NasMus
# credit [https://github.com/artmg/lubuild/blob/master/help/configure/Networked-Services.md#nfs]
sudo mkdir -p /mnt/nfs/$LOCAL_MOUNT
cat <<EOF | sudo tee -a /etc/fstab
$NFS_SERVER:/srv/exports/$NFS_EXPORT /mnt/nfs/$LOCAL_MOUNT nfs  defaults,timeo=14,soft   0   0
EOF
# arch alternative - no export root and additional options
# $NFS_SERVER:/$NFS_EXPORT   /mnt/nfs/$LOCAL_MOUNT   nfs   rsize=8192,wsize=8192,timeo=14,_netdev	0 0

NFS_SERVER=MyNAS.fqdn
NFS_EXPORT=PlayRw
LOCAL_MOUNT=NasPlayRw


### snapcast

cat <<EOF! | sudo tee /etc/default/snapclient 
# defaults from installed /etc/default/snapclient file
START_SNAPCLIENT=true
USER_OPTS="--user snapclient:audio"

# run sudo snapclient --help to see options available
# and sudo snapclient --list to see PCM devices for soundcard option

SNAPCLIENT_OPTS="--soundcard 1 --host $NEWHOSTNAME"
EOF!

##### mpd

sudo mkdir -p /var/lib/mpd/

# to use user mpd...
sudo touch /var/log/mpd.log
sudo chown mpd.mpd /var/log/mpd.log 
sudo gpasswd -a mpd audio

cat <<EOF! | sudo tee /etc/mpd.conf
# /etc/mpd.conf uses spaces NOT tabs
user        "mpd"

# defaults from installed /etc/mpd.conf
pid_file    "/run/mpd/mpd.pid"
db_file     "/var/lib/mpd/mpd.db"
state_file  "/var/lib/mpd/mpdstate"

# ready for debugging
#log_file           "/var/log/mpd.log"

# local locations
music_directory     "/mnt/nfs/NasMus/Music/"
playlist_directory  "/mnt/nfs/NasPlayRw/Playlists/"

# snapcast server integration
audio_output {
    type            "fifo"
    enabled         "yes"
    name            "my multiroom (snapcast)"
    path            "/tmp/snapfifo" 
    format          "48000:16:2"
    mixer_type      "software"
}

## test direct to alsa in case of issues
#audio_output {
#    type            "alsa"
#    name            "Default Audio Device"
##    device          "bcm2835"
#    mixer_type      "software"
#}

playlist_plugin {
    name "m3u"
    enabled "true"
}
EOF!



## later if required ...
sudo pacman -S upmpdcli
sudo systemctl enable upmpdcli
```

See also:

* tips and tricks from Archphile [http://archphile.org/howto/mpd-configuration]
* list of roll your own software & config [http://krazedkrish.com/blog/2017/01/04/diy-music-server-with-archlinux-raspbery-pi-or-anywhere/]
* Arch wiki on MPD [https://wiki.archlinux.org/index.php/Music_Player_Daemon]

## Issues

### audio problems

```
#### mpd errors

# check card name & device
sudo aplay --list-pcms

#### snapclient issues

# check devices
sudo snapclient --list

sudo snapclient -s 1 -h myHostname

#### silence

# devices muted by default
sudo amixer sset PCM unmute

# set output device
sudo amixer cset numid=3 1 
# 0 for Auto
# 1 for Analog out
# 2 for HDMI
# set volume level high
sudo amixer cset numid=2 1
# -10000 = MIN, 400 = MAX, 0 = MUTE

# test with pink noise output
sudo speaker-test -c 2

# check current settings
sudo amixer contents
# set manually
sudo alsamixer
```

## A2DP sink

The bulk of this section should be moved OUT to:

* https://github.com/artmg/lubuild/blob/master/help/diagnose/audio-video.md
* with a mention of basic radio hardware operations in https://github.com/artmg/lubuild/blob/master/help/diagnose/hardware.md#bluetooth-devices

The Bluetooth profile Advanced Audio Distribution Profile (A2DP) 
is sometimes also called Bluetooth Audio Streaming. 
Some devices also implement the Audio/Video Remote Control Profile (AVRCP) for volume and other controls. 

### Radio issues

Note that several sources mention contention issues 
when both Bluetooth and Wifi radios are connected, 
which impact the performance, and therefore are 
very disruptive to audio quality. 

Suggested solutions include:

* not connecting via both at the same time
* using an external (USB) radio device for one

### About linux sound stack

See [Lubuild's about Sound software in Ubuntu](https://github.com/artmg/lubuild/blob/master/help/understand/about-Sound-software-in-Ubuntu.mediawiki) to understand more about the difference between the linux ALSA sound driver and Pulse sound mixer (or 'sound server').

### Linux Bluetooth

BlueZ is the 'official' Linux bluetooth stack, 
and is the one most commonly shipped by distros 
(other than Android). The code was originally 
created and maintained by Qualcomm, chip manufacturer. 

Up until version 4, you could connect directly 
between Alsa and Bluetooth streams. 
Since version 5, however you must go via PulseAudio. 
Although this gives practical flexibility for most common scenarios, 
adding a separate sound mixer layer into the stack 
might not be ideal for all applications. 

#### bluealsa

For applications that are highly sensitive to latency 
(e.g. high quality audio) on low-powered hardware (e.g. RaspberryPi), there is an alternative. 
The bluealsa project, formerly known as bluez-alsa, 
skips the PaulseAudio layer. 
It will register the audio profiles with BlueZ 
so that, via an alsa plugin, apps can simply access 
the ALSA PCM device called bluealsa.

https://github.com/Arkq/bluez-alsa

The core depends on only:

* alsa-lib
* bluez >= 5.0
* glib with GIO support
* sbc

Optional components also add support for (with package):

* AAC (fdk-aac)
* apt-X, apple's HQ audio codec (openaptx)
* rfcomm for serial port modem (readline)
* hcitop diagnostics utility (libbsd, ncurses)

For details, like user context being member of **audio** group see also https://wiki.archlinux.org/index.php/Bluetooth_headset#Headset_via_Bluez5.2Fbluez-alsa

### example Stacks

#### Raspbian Stretch, bluez-alsa

It uses: 

* python-dbus, unknown depends 
* bluetoothctl, manage devices
* a2dp-agent, pair & auth, what source? bt-agent-a2dp.service
* 

example: see https://gist.github.com/mill1000/74c7473ee3b4a5b13f6325e9994ff84c

According to this 
https://wiki.debian.org/Bluetooth/Alsa
BlueZ5 no longer supports alsa

#### bt-speaker daemon

https://github.com/lukasjapan/bt-speaker

git bluez python python-gobject python-cffi python-dbus python-alsaaudio python-configparser sound-theme-freedesktop vorbis-tools

* BT-Speaker daemon written in Python
* uses Bluez5, via Bluez DBUS interface
* BT-Speaker registers itself as A2DP capable, 
* then route the received audio fully decoded to ALSAs aplay command

Although it might be a slightly heavyweight implementation, there is some good detail in the 
docs that might help other design ideas


#### Rasbian Wheezy bluez and pulse

bluez pulseaudio-module-bluetooth python-gobject python-gobject-2 bluez-tools

* Uses udev 99-input.rules to launch script on BT connection
* shell script runs pactl to set loopback between BT source and local audio sink
* source is bluez_source device

https://www.instructables.com/id/Turn-your-Raspberry-Pi-into-a-Portable-Bluetooth-A/

##### Alternative with less script:

alsa-utils bluez bluez-tools pulseaudio-module-bluetooth python-gobject python-gobject-2

https://gist.github.com/oleq/24e09112b07464acbda1

##### Alternative

https://www.raspberrypi.org/forums/viewtopic.php?t=161944

Uses `hacktooth` script


### Config ideas

Note: not checked that these are all needed or even work!

```
# Set Bluetooth Class of Device (for clients scanning)
hciconfig hci0 up
# Loudspeaker class
hciconfig hci0 class 0x240414
# could add Networking Service Class bit 0x260414

tee -a /etc/bluetooth/audio.conf << EOF!
[General]
Enable=Source
EOF!

# example code from python dbus
# detect connection
bus.add_signal_receiver(property_changed, bus_name="org.bluez", signal_name = "PropertyChanged", path_keyword="path", interface_keyword="interface")
# set up pulse loopback
pactl load-module module-loopback source=bluez_source.%s sink=alsa_output.pci-0000_00_1b.0.analog-stereo" % bt_addr


```

Buildroot components required

* rpi-bt-firmware
* bluez-tools bluez5-utils
* modules: bluetooth, bnep, btbcm, hci_uart
* 

### some techie background

A single paired connection may set up multiple A2DP services in each direction. Each separate service is a uni-directional transfer 
of an audio stream in up to 2 channel stereo. 
The profile relies on AVDTP and GAVDP. 

It includes mandatory support for the low-complexity SBC codec 
(not to be confused with Bluetooth's voice-signal codecs such as CVSDM)
and supports optionally MPEG-1 Part 3/MPEG-2 Part 3 (MP2 and MP3), MPEG-2 Part 7/MPEG-4 Part 3 (AAC and HE-AAC), and ATRAC, and is extensible to support manufacturer-defined codecs

If a Bluetooth stack enforces the SCMS-T digital rights management (DRM) scheme, it may limit the transfer of high quality audio.

~~~
The A2DP standard operates in stereo and supports most of the standard audio compression codecs. The recommended sub-band coding (SBC) codec supports up to 345 kilobits per second at 48 kilohertz. That’s approximately one third the quality of standard CD audio—roughly the equivalent of a high-quality MP3 recording. Due to high “lossy” compression in the SBC codec, the reality of the audio quality is considerably lower, somewhere in the range of 256kbit/s.

The system also supports other popular methods of encoding and compressing audio, like MP3 itself. If the audio source is already compressed in a format like MP3, AAC, or ATRAC, then it doesn’t need to be re-encoded in SBC in order to be broadcast from the source device. With A2DP’s maximum audio bandwidth of 728kbit/s, it’s at least possible to start approaching what we’d call “high-quality audio” with the basic standard alone. (CD quality audio, uncompressed, is approximately 1400kbit/s.)

Unfortunately, very few hardware makers seem to be actually using this capability, and most A2DP-only devices are re-encoding audio to SBC and de-encoding on the receiver end. This makes the whole process more complicated, resulting in poorer audio quality.
—— <cite>[HowToGeek][1]</cite>

[1]:https://www.howtogeek.com/338750/whats-the-difference-between-bluetooth-a2dp-and-aptx/
~~~

