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
# Install the drivers you need to use bluetooth
sudo apt-get update
sudo apt-get install -y bluetooth bluez-utils blueman
# credit - https://www.thinkpenguin.com/gnu-linux/bluetooth-usb-adapter-setup-raspbian-raspberry-pi
```

## PS3 Controller ##

This is using a Sony DualShock 3 Controller for the PlayStation (model number CECHZC2E which was sold as an authentic device).

### Research ###

* [concise independent blog article on DualShock 3 and Pi](http://booting-rpi.blogspot.ro/2012/08/dualshock-3-and-raspberry-pi.html)
* [and another](http://www.raspians.com/Knowledgebase/ps3-dualshock-controller-install-on-the-raspberry-pi/)
* [Pi Forums article](https://www.raspberrypi.org/forums/viewtopic.php?t=16702)
* [RetroPie distro wiki on PS3 controllers](https://github.com/RetroPie/RetroPie-Setup/wiki/Setting-up-a-PS3-controller)
* [blog article on multiple controllers for RetroPie](https://dhoium3009.wordpress.com/raspberry-pi-connecting-multiple-ps3-controllers-via-bluetooth/)
* 
