```
# This page uses Raspbian Wheezy on a Raspberry Pi 2
sudo apt-get install -y lsb-release

lsb_release -d
# Description:	Debian GNU/Linux 7.8 (wheezy)

cat /proc/cpuinfo|grep Revision
# Revision	: a21041       indicates Raspberry Pi 2
# help - http://elinux.org/RPi_HardwareHistory
```

## Bluetooth ##

See the [ELinux list of USB Bluetooth Adapters](http://elinux.org/RPi_USB_Bluetooth_adapters) for guidance on compatible hardware.

If you want to be sure what hardware your adapter is, run **lsusb** before and after inserting the dongle, to check which line appears.

### bluetooth stack ###
```
# Install the drivers you need to use bluetooth (including the GUI tools)
sudo apt-get update
sudo apt-get install -y bluetooth bluez-utils blueman
# credit - https://www.thinkpenguin.com/gnu-linux/bluetooth-usb-adapter-setup-raspbian-raspberry-pi

# check it's working
hciconfig -a | grep UP
# 	UP RUNNING PSCAN 

# check the bluetooth group is present
cat /etc/group |grep blu
# and permit the pi user to change settings
sudo usermod -aG bluetooth pi
groups pi
```

## PS3 Controller ##

This is using a Sony DualShock 3 Controller for the PlayStation (model number CECHZC2E which was sold as an authentic device).

To keep things simple, leave your PlayStation console's power cable unplugged so it can't interfere with the pairing and connection process.

### SixAxis ###

At the time of writing QtSixA was still not available in the [list of Packages in the Raspbian archive](http://archive.raspbian.org/raspbian/dists/wheezy/main/binary-armhf/Packages) (and using Debian / Ubuntu PPAs is _hit and miss_) so it's gonna have to be a compile from source...

* [concise independent blog article on DualShock 3 and Pi](http://booting-rpi.blogspot.ro/2012/08/dualshock-3-and-raspberry-pi.html) using sixpair and QtSixA (Sixaxis Joystick Manager)
* [and another](http://www.raspians.com/Knowledgebase/ps3-dualshock-controller-install-on-the-raspberry-pi/) almost the same but mentions a PPA that no longer works
* [Pi Forums article](https://www.raspberrypi.org/forums/viewtopic.php?t=16702) refers to sixpair and QtSixA but identifies possible issues (and solves some)
* [RetroPie distro wiki on PS3 controllers](https://github.com/RetroPie/RetroPie-Setup/wiki/Setting-up-a-PS3-controller) explains how RetroPie 3.0+ has everything you need build in (and then repeats the same instructions for older versions)  
* [blog article on multiple controllers for RetroPie](https://dhoium3009.wordpress.com/raspberry-pi-connecting-multiple-ps3-controllers-via-bluetooth/) gives detailed config details to tell QtSixA's sixad utilities how to distinguish between controllers 

