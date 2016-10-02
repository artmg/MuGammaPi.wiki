
## Prepare install media

### download

[Raspbian.org](https://www.raspbian.org/RaspbianImages) recommends 
the [Raspberry Pi Foundation images](https://www.raspberrypi.org/downloads) 
as the most widely supported images for Raspbian. 

If you want to run a 'headless' server then 
choose the [Rasbpian Lite](https://www.raspberrypi.org/forums/viewtopic.php?f=63&t=127060) image 
otherwise for a full desktop choose the regular Raspbian. 

### write

* Simple
    * dd
* Safe
    * mksub

See [https://github.com/artmg/lubuild/blob/master/help/configure/write-Distro-to-flash.md]
for safe **mkusb** image writing procedures or for links to the simple dd method.

### expand partition ?

FYI Jesse Lite 1602 produced an MBR device with the following partitions:

* 4.2MB free (skip sectors before 8192)
* 60MB FAT 'boot' (LBA, no bootable flag)
* 1.3GB Linux

See https://github.com/artmg/lubuild/blob/master/help/configure/write-Distro-to-flash.md 
to understand how to expand this latter partition to fill the free space


### set hostname before initial boot

```
# take mount point from label set earlier (or set by hand)
MOUNT_POINT=$MEDIA_LABEL-disk 
MEDIA_ROOT=/media/$USER/$MOUNT_POINT
NEWHOSTNAME=MyRaspbianName

export NEWHOSTNAME
OLDHOSTNAME=raspberrypi
export OLDHOSTNAME

sudo sed -i "s/$OLDHOSTNAME/$NEWHOSTNAME/g" $MEDIA_ROOT/etc/hosts
sudo sed -i "s/$OLDHOSTNAME/$NEWHOSTNAME/g" $MEDIA_ROOT/etc/hostname
```

## first boot

### obtain MAC Address
```
# If you want to check the MAC address of the new hardware, once booted remotely:
ping -c 1 $NEWHOSTNAME
arp -a
```

### log on
```
# or use new hostname 
ssh pi@$NEWHOSTNAME
# default password is raspberry
```

### disk layout

The two partitions will be presented to the running OS as:

size     | device         | mountpoint
---------|----------------|------------
60M      | /dev/mmcblk0p1 | /boot
the rest | /dev/root      | /

Before updates the Boot partition is only about 34% utilised


## other config

NB: adding wifi (if present) is MANUAL through GUI!

### set hostname AFTER boot if not done previously

```
echo "Enter new hostname: "
read NEWHOSTNAME

OLDHOSTNAME=$(hostname)
export NEWHOSTNAME
export OLDHOSTNAME
sudo sed -i "s/$OLDHOSTNAME/$NEWHOSTNAME/g" /etc/hosts
sudo sed -i "s/$OLDHOSTNAME/$NEWHOSTNAME/g" /etc/hostname
# need to reboot before it is active
# sudo reboot
#
# credit - https://pricklytech.wordpress.com/2013/04/24/ubuntu-change-hostname-permanently-using-the-command-line/

# troubleshooting - https://wiki.debian.org/HowTo/ChangeHostname
```

### Bonjour / ZeroConf (name resolution)

```
sudo apt-get update
sudo apt-get install -y libnss-mdns
# credit - https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=18207

# debug
# http://askubuntu.com/questions/460371/trouble-using-ssh-and-avahi
```

