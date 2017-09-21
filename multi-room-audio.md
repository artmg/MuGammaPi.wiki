

## Intro

Although there are some projects with capabilities for sharing or sending playlists 
between players based in different rooms, or zones, of your house (or office, etc) 
the problem is usually that some play with a very slight delay, 
which is off-putting to the human ear. 


## Snapcast

This uses a project called SyNchronous Audio Player, 
which transmits chunks of your music across your home network 
and ensures they are all played simultaneously. 

Snapcast is specifically designed for multi-room audio, actively keeping clients playing  in sync. On the master device you configure your player to pipe the audio out to  SnapServer, then it plays through SnapClient both on the master and on any secondary  devices. 

This makes it a self-managing networked Audio Repeater. 
See `Volume Controller`below for how to balance volume levels between nodes. 

### Install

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
LATEST_VERSION=0.10.0
# set this to false if you don't want to...
SNAPCAST_INCLUDE_SERVER=TRUE

### Download

# download packages for Raspberry Pi architecture 
if [[ $SNAPCAST_INCLUDE_SERVER -eq TRUE ]] ; then ( 
  wget https://github.com/badaix/snapcast/releases/download/v$LATEST_VERSION/snapserver_$) ; fi
{LATEST_VERSION}_armhf.deb
wget https://github.com/badaix/snapcast/releases/download/v$LATEST_VERSION/snapclient_${LATEST_VERSION}_armhf.deb

### Install packages and dependencies

if [[ $SNAPCAST_INCLUDE_SERVER -eq TRUE ]] ; then ( 
  sudo dpkg -i snapserver_${LATEST_VERSION}_armhf.deb
) ; fi
sudo dpkg -i snapclient_${LATEST_VERSION}_armhf.deb

sudo apt-get update
sudo apt-get -f install -y
```

### Client

For the client, that's it. There is a config file `/etc/default/snapclient` 
but it should not need tweaking. It normally finds the host using bonjour, 
but if you have multiple hosts you can point specify which in there. 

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
disable the service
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

'''
# find the current sink inputs
pactl list sink-inputs
# see which client is snap
pactl list short clients
# see full details
pactl list clients
```


### Server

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


### Diagnostics

If you get no audio on clients, check server status quickly via Android app

Log onto server and check with `sudo service snapserver status`


### Volume controller

You might want to install the APK from snapcast github release folder 
onto your android device, but you would have to allow unknown sources 
in your Android security settings, at least for the time you install it. 


#### snapcast-volumio-ui

Project URL: [https://github.com/atoomic/snapcast-volume-ui]

Stack: Dancer2 application, written in perl, deployed onto plack web engine.

These instructions were tested on a headless Raspberry Pi 2 model B, 
using Raspbian Jesse Lite (2017-02-16), which is a reasonably minimal base image, 
so they should hopefully include all the dependencies you need. 

Advanced configurations could involve:

* web server that is more streamlined or scalable than plack, 
* a perl-and-cpan driven build, such as perlbrew and cpanm, though it might take for longer to install fresh

However here we focus on getting the software functioning in the minimum time with a minimum of effort

You could use one of your snapcast client devices, as it might be reasonably idle, 
but these instructions do not depend on any local snapcast installation or configuration. 

```
### INSTALL FROM REPOS

# install dependency packages - translated from requires list in 
# [https://github.com/atoomic/snapcast-volume-ui/blob/master/cpanfile]
# time hires is in perl core included in raspbian lite
sudo apt-get install -y libdancer2-perl libplack-perl libclass-accessor-class-perl \ 
  libtest-harness-perl libnet-telnet-perl libtemplate-perl libjson-xs-perl \ 
  libfile-fcntllock-perl

# now let's copy the code from the git repo
# v.11 not ready yet
# SNAPVOL_VERSION=0.11 
SNAPVOL_VERSION=0.10.0
SNAPVOL_BRANCH=snapcast/v$SNAPVOL_VERSION
# create the destination folder
mkdir -p ~/snapvol-$SNAPVOL_VERSION/
# download the branch, following redirects and showing errors
curl -SL https://github.com/atoomic/snapcast-volume-ui/tarball/$SNAPVOL_BRANCH \ 
  | tar -xzC ~/snapvol-$SNAPVOL_VERSION/ --strip-components=1

# Workaround because I couldn't find a Simple Accessor package in the repos
sudo mkdir -p /usr/share/perl5/Simple
cd /usr/share/perl5/Simple
sudo curl -O https://raw.githubusercontent.com/atoomic/Simple-Accessor/master/lib/Simple/Accessor.pm
cd ~/snapvol-$SNAPVOL_VERSION/


### Check your network details

# get the IP for my server and mac addresses for my clients
# please change these to your own hostnames
ping -c 1 mysnapserver
ping -c 1 mysnapclient1
ping -c 1 mysnapclient2
arp

### Configure

cd ~/snapvol-$SNAPVOL_VERSION/
cp config.yml.example config.yml
# set your own snapcast server IP & colors (view Configuration section)
# server host must be IP address
editor config.yml


### TEST

plackup -E development -p 8080 ./bin/app.psgi

# now browse to http://thishostname:8080/ to make sure it works, 
# observing the console output in case of issues


### INSTALL AS A SERVICE

cd systemctl
cp snapcast-ui.service.example snapcast-ui.service
editor snapcast-ui.service
```
You must change the Execstart line to be (manually replacing $SNAPVOL_VERSION with the version number)

```
ExecStart=/usr/bin/plackup -E production -p 8080  /home/pi/snapvol-$SNAPVOL_VERSION/bin/app.psgi
```
now carry on with

```
editor Makefile
```
Unfortunately the current version of the Makefile does not account for the debian systemd path convention 
`/lib/systemd/system/` and so you will have to remove the `/usr` from the beginning of it to leave

```
	install snapcast-ui.service /lib/systemd/system/
```
And finish with 

```
sudo make all
# it should show as active, but is not yet 'enabled' for autostart so
sudo systemctl enable snapcast-ui.service
```

reboot and test again.



### Integrations

#### Home Automation 

* Home Assistant [https://home-assistant.io/blog/2016/02/18/multi-room-audio-with-snapcast/]
* FHEM [https://fhem.de/commandref.html#Snapcast]
* 

#### Other players

##### Volumio

For Volumio instructions see:

* [https://volumio.org/forum/multiroom-audio-output-from-volumio-with-snapcast-t3217.html]
* [https://volumio.org/forum/how-get-multi-room-sync-audio-working-t4685.html]

##### Kodi

* although the logical requests have been made
	* e.g. [https://discourse.osmc.tv/t/multiroom-audio-via-snapcast/16836]
+ the limitation on Snapcast with Kodi is that it's linux only
	* [http://forum.kodi.tv/archive/index.php?thread-285516.html]
