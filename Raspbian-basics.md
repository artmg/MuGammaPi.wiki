
See also:

* how to automatically execute commands and scripts when Raspbian boots up
	- [Raspbian autostart](https://github.com/artmg/MuGammaPi/wiki/Raspbian-autostart.md)
* see also https://github.com/artmg/MuGammaPi/wiki/linux-operating-system-generic.md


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


```
MEDIA_DEVICE=
MEDIA_LABEL=
IMAGE_FILENAME=
NEWHOSTNAME=
WIFI_SSID=
WIFI_PSK=
```

* Write the disk image [https://github.com/artmg/lubuild/blob/master/help/configure/write-Distro-to-flash.md#choice--simpler---dd]
	- EXCEPT last line to power off
* expand 2nd partition [https://github.com/artmg/lubuild/blob/master/help/configure/write-Distro-to-flash.md#expand-the-second-partition]
	- then remount the volume
* set hostname AND wifi and enable ssh [https://github.com/artmg/MuGammaPi/wiki/Raspbian-basics#set-hostname-before-initial-boot]
* insert, boot, shh and set the passwd

### expand partition ?

FYI Jesse Lite 1602 produced an MBR device with the following partitions:

* 4.2MB free (skip sectors before 8192)
* 60MB FAT 'boot' (LBA, no bootable flag)
* 1.3GB Linux

See https://github.com/artmg/lubuild/blob/master/help/configure/write-Distro-to-flash.md 
to understand how to expand this latter partition to fill the free space


### set hostname before initial boot

TTD: Check consistency of variable names with other sections

```
NEWHOSTNAME=MyRaspbianName
# if you also want to set up your wifi then use
WIFI_SSID=your-station-name
WIFI_PSK=Your_wifi_password


# take mount point from label set earlier (or set by hand)
MOUNT_POINT=$MEDIA_LABEL\_disk 
MEDIA_ROOT=/media/$USER/$MOUNT_POINT

export NEWHOSTNAME
OLDHOSTNAME=raspberrypi
export OLDHOSTNAME

sudo sed -i "s/$OLDHOSTNAME/$NEWHOSTNAME/g" $MEDIA_ROOT/etc/hosts
sudo sed -i "s/$OLDHOSTNAME/$NEWHOSTNAME/g" $MEDIA_ROOT/etc/hostname

# if you also want to set up your WIFI then use
# credit [https://github.com/artmg/MuGammaPi/wiki/Rasbian-basics#configure-Wifi-from-command-line]
if [[ $WIFI_SSID ]] ; then
sudo tee -a $MEDIA_ROOT/etc/wpa_supplicant/wpa_supplicant.conf <<EOF!
network={
    ssid="$WIFI_SSID"
    psk="$WIFI_PSK"
}
EOF!
fi
```

### enable ssh

As of November 2016, ssh is disabled by default. 
To enable it we create an empty file called `ssh` in the boot folder. 
See [https://www.raspberrypi.org/blog/a-security-update-for-raspbian-pixel/]

```
# Boot vol is FAT therefore label is uppercase
MOUNT_POINT=${MEDIA_LABEL^^}\_OS
MEDIA_BOOT=/media/$USER/$MOUNT_POINT

sudo touch $MEDIA_BOOT/ssh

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
# but as per [https://www.raspberrypi.org/blog/a-security-update-for-raspbian-pixel/]
# we recommend you CHANGE your password from the default on first boot using
# passwd
```

### disk layout

The two partitions will be presented to the running OS as:

size     | device         | mountpoint
---------|----------------|------------
60M      | /dev/mmcblk0p1 | /boot
the rest | /dev/root      | /

Before updates the Boot partition is only about 34% utilised

#### Automount

If you have additional disks (drives, pendrives, etc) permanently plugged in 
then you will probably want to automatically mount them at boot time. 
```

# simple steps - credit [http://www.raspberrypi-spy.co.uk/2014/05/how-to-mount-a-usb-flash-disk-on-the-raspberry-pi/]
# more detail - credit [http://www.htpcguides.com/properly-mount-usb-storage-raspberry-pi/]
ls -l /dev/disk/by-uuid/

MEDIA_UUID= # copy from above
MEDIA_FSTYPE=vfat # or ext3 or ntfs-3g
MEDIA_DEVICE=sdxY
MOUNT_POINT=/mnt/MyMountName
# leave blank if Ext filesystem
MOUNT_OPTS=
# vfat - allow all other users RO access
# MOUNT_OPTS=,uid=pi,gid=pi,umask=0002
# vfat - allow all other users RW access 
# MOUNT_OPTS=,uid=pi,gid=pi,umask=0000

# format if required
sudo mkfs.$MEDIA_FSTYPE /dev/$MEDIA_DEVICE
# see also partition naming code from section Partitions / Rename in
# [https://github.com/artmg/lubuild/blob/master/help/configure/Disks-and-layout.md#rename]

# NB: Linux FHS definition is ambiguous whether persistently mounted drives in fstab belong in /mnt or /media 
# for now we follow the 'majority' of interpretations, which seem to use /mnt 
sudo mkdir -p $MOUNT_POINT
sudo chown -R pi:pi $MOUNT_POINT

cat <<EOF | sudo tee --append /etc/fstab
UUID=$MEDIA_UUID $MOUNT_POINT $MEDIA_FSTYPE auto,nofail,noatime,users,rw$MOUNT_OPTS 0 0
EOF

```


## other config

### set hostname AFTER boot if not done previously

as an alternative to `sudo raspi-config`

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

### configure Wifi from command line


```
sudo editor /etc/wpa_supplicant/wpa_supplicant.conf

# add the following at the end of the file (including quotes but without hashes):
#network={
#    ssid="you-station-name"
#    psk="Your_wifi_password"
#}

# Sometimes it will autodetect the file change, or you can restart services, 
# ... or you can simply reboot :)
# help - [https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md] 
```

### Bonjour / ZeroConf (name resolution)

```
sudo apt-get update
sudo apt-get install -y libnss-mdns
# credit - https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=18207

# debug
# http://askubuntu.com/questions/460371/trouble-using-ssh-and-avahi
```

### Inside raspi-config

There are lots of configuration options that you can tweak using `raspi-config`. 
Most people tell you to use the interactive interface (which works in Terminal) 
but you can script any of the options. For clues see the _Command Strings_ in 
[https://github.com/raspberrypi-ui/rc_gui/blob/master/src/rc_gui.c]

If you want to see what they do under the covers, for whatever reason, check out 
`raspi-config` itself, which is just a shell script :) 
[https://raw.githubusercontent.com/RPi-Distro/raspi-config/master/raspi-config]



## Tests / Troubleshooting

### Detect OS and version

```
# show OS release variables
cat /etc/*-release

# show kernel details
uname -a

# detect if using raspbian
. /etc/*-release
if [[ "${ID}" == "raspbian" ]] ; then echo This is using Raspbian ; fi ;
```

### Detect Raspberry hardware revision

```
cat /proc/cpuinfo | grep 'Revision' | awk '{print $3}' | sed 's/^1000//'
# now see table in 
# http://elinux.org/RPi_HardwareHistory#Which_Pi_have_I_got.3F

# to see serial number and other info simply
cat /proc/cpuinfo
```

### Detect MAC addresses

```
# show the MAC address for all available network adapters
ifconfig | grep HWaddr
```

### Startup issues

If you are not even beginning the boot sequence then you 
should check the initial diagnostics, starting with the 
two little LEDs on the end by GPIO pin 1 (back of SD slot) 

See [http://elinux.org/R-Pi_Troubleshooting]

If you are getting stuck during the boot sequence, 
you can note where it goes wrong using an HDMI display. 
If you get no display you can use the `hmdi_safe=1` 
option in `config.txt`, or simply jumper GPIO pins 5 & 6. 

In either case you are likely to find the easiest ways 
to diagnose are:

* if network comes up - via ssh 
* else by powering off and inserting SD card into another PC

### Rescue mode

If you don't even get far enough to see any dmesg or logs 
on the SD card, then you will have to use Rescue Mode 

* insert the SD card to another PC
* browse to the OS / Boot partition
* edit the file cmdline.txt
* go right to the very end, after `rootwait`
* add space then the digit 1 (or `single`)
* save, reinsert card and reboot
* credit [http://raspberrypi.stackexchange.com/a/61515]

#### example

Supposing my Pi stops during boot on `Starting NTP server`. 
The most likely candidate is the NEXT service after that 
so using rescue mode I check the services for runlevel 2: 

```
ls /etc/rc2.d -1
# shows me that samba was next after ntp
systemctl disable smbd

````

unfortunately order is not used as Debian does concurrent startup. 
To disable concurrent booting add `CONCURRENCY=none` to `/etc/default/rcS` 
credit [http://serverfault.com/a/245342]


Alternatively use `sudo raspi-config nonint do_boot_wait 1` 
which turns off "Wait for Network at boot"
by creating `/etc/systemd/system/dhcpcd.service.d/wait.conf` with -w option


### systemd.debug-shell

credit [https://www.raspberrypi.org/forums/viewtopic.php?t=104314]

By adding the following to your cmdline.txt `systemd.debug-shell` 
you will be able to have a command prompt available on Ctrl-Alt-F9 
for debugging systemd. 

#### alternatively revert to SysV init

try using `init=/lib/sysvinit/init` in /boot/cmdline.txt instead of `init=/bin/systemd`


#### more

see also:

* [https://wiki.debian.org/systemd#Debugging]
* 
