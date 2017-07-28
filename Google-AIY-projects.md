

## download

browse to 
[https://dl.google.com/dl/aiyprojects/voice/aiyprojects-latest.img.xz]

save image file

## write distro to flash

```
MEDIA_DEVICE=sdb2
MEDIA_LABEL=u50_SPAI
IMAGE_FILENAME=aiyprojects-2017-05-03.img.xz
NEWHOSTNAME=pi-aiy
```

* [https://github.com/artmg/MuGammaPi/wiki/Raspbian-basics]
	* include WIFI
	* expand
	* ssh
* [https://github.com/artmg/MuGammaPi/wiki/Remote-Desktop]
	- distro already had realvnc-vnc-server
	- set vnc password

### to connect to desktop session

```
ssh pi@pi-aiy -L 5901:localhost:5901
vncserver

# from different terminal session...
xtightvncviewer localhost:1
```

## start using

* [https://aiyprojects.withgoogle.com/voice/#users-guide]

### use remotely

This assumes you are using a screen connected directly to the pi. 
Actually, if you are using SSH to connect remotely, you will find:

* a local browser is much more responsive for the GCP cloud config
* you can push the JSON config files down using SCP file transfer
	* or use SFTP to transfer more
	* see [https://github.com/artmg/lubuild/blob/master/help/configure/Networked-Services.md#sftp] 

To start a "Developer Terminal" from the command line, 
rather than go via the desktop, simply execute the following:

```
~/bin/voice-recognizer-shell.sh
```
and **exit** when you've finished. 

### automatically start

```
# enable automatic startup when powering up
sudo systemctl enable voice-recognizer

# start the service now
sudo systemctl start voice-recognizer

# check the last few console messages
sudo journalctl -u voice-recognizer -n 20 --no-pager

# restart if you have changed the code of config settings
sudo systemctl restart voice-recognizer
```

### edit code remotely


### browse the main source and look through issues

To find the source code for the AIY projects see 
[https://github.com/google/aiyprojects-raspbian] 
and the Google Assistant SDK at 
[https://github.com/googlesamples/assistant-sdk-python] 


### other useful hints

* [https://www.raspberrypi.org/forums/viewtopic.php?f=114&t=182384]
	* good ideas for improving voice quality
	* and setting initial volume
* 
