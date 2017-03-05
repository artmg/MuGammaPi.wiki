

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

### Client

For the client, that's it. There is a config file `/etc/default/snapclient` 
but it does not need tweaking

### Volume controller

You might want to install the APK from snapcast github release folder 
onto your android device, but you would have to allow unknown sources 
in your Android security settings.

Alternatively, for a web UI see [https://github.com/atoomic/snapcast-volume-ui]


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

For Volumio instructions see:

* [https://volumio.org/forum/multiroom-audio-output-from-volumio-with-snapcast-t3217.html]
* [https://volumio.org/forum/how-get-multi-room-sync-audio-working-t4685.html]

