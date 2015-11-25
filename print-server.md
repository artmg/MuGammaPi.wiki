## Problem Statement
Having to go to the printer and manually connect it in to their computer, especially from laptop
## Requirements

### Functional

1. Connect via network 		X
2. Connect from laptop and desktop running windows 10 and 7
3. 4 printers via USB		X
4. Printer: HP and Dell
5. View ink levels and print jobs and queue from computers

### Non functional 

1. No need to manually operate
2. No screen or keyboard	X
3. Automatic updates and reboot at night time
4. Automatic IP address X
5. Automatic discovery – others computers can easily find the print server on the network
6. Always turned on

## Solution
### Hardware Specification
* Raspberry Pi
    * 4 USB ports
    * Ethernet network port
    * HDMI and audio not needed
    * Micro USB power socket
* Ethernet cable
* Micro USB Power Adaptor (1 Amp)
Printers already have USB cables and power, and a spare ethernet port is available

### Software Specification

* minibian
    * Lieghtweight Operating System but with full range of Raspbian packages available
    * DHCP for automatic IP address
* samba
    * 
* CUPS 
    * printing system with a browser-based admin screen 
* avahi-discover
    * allows people with devices on to automatically discover printers on this print server 

## Setup

* download minibian image from http://sourceforge.net/projects/minibian/files/latest/download?source=files
* copied onto sd card - see [instructions](https://github.com/artmg/MuGammaPi/wiki/Disks#distro-images)
* edited /etc/hostname (see [here](https://github.com/artmg/MuGammaPi/wiki/Disks#headless-setup)) to **print-server**
* inserted SD Card into Pi, connected to ethernet, powered on

```
# connect to pi console
ssh root@print-server
```
* [manually expand partition](http://elinux.org/RPi_Resize_Flash_Partitions#Manually_resizing_the_SD_card_on_Raspberry_Pi)
```
# as root on minibian no need for sudo
apt-get update
apt-get install -y samba cups avahi-discover
# Add current user to printer admins group
usermod -a -G lpadmin $USER
```


* allow any remote device to access CUPS control panel


* credit
    * [http://www.linuxuser.co.uk/tutorials/wireless-raspberry-pi-print-server]
    * [http://oliverbusse.notesx.net/Privat/raspberry.nsf/id/JUND-95VRCY]
* help
    * [https://www.raspberrypi.org/forums/viewtopic.php?f=36&t=17662]
    * [https://wiki.samba.org/index.php/Setup_a_Samba_print_server]

## potential improvements

* run the services as a user which is NOT root
