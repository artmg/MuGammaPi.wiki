Note: Raspberry Pi Foundation has now renamed their OS from Raspbian to Raspberry Pi OS, or "RaspiOS" for short. I won't be renaming this page just yet, as Raspios Armhf basics just doesn't have the same ring.

See also:

* how to automatically execute commands and scripts when Raspbian boots up
	- [Raspbian autostart](https://github.com/artmg/MuGammaPi/wiki/Raspbian-autostart.md)
* how to upgrade firmware  
	* https://github.com/artmg/MuGammaPi/wiki/linux-operating-system-generic.md
* all about power consumption and CPU cooling
	* https://github.com/artmg/MuGammaPi/wiki/Power.md
* How to outgrow the Pi hardware
    * https://github.com/artmg/MuGammaPi/wiki/other-devices#how-to-outgrow-the-pi-hardware


## Prepare install media

### download

[Raspbian.org](https://www.raspbian.org/RaspbianImages) recommends 
the [Raspberry Pi Foundation images](https://www.raspberrypi.org/downloads) 
as the most widely supported images for Raspbian. 

Editions (see [details](https://www.raspberrypi.org/downloads/raspbian/)):

Filename | Edition | Use case
--- | --- | ---
raspios\_full\_armhf\_latest | Full | User desktop with apps
raspios\_armhf\_latest | Desktop | Kiosk / basic desktop
raspios\_lite\_armhf\_latest | Lite | Server / headless

```
wget https://downloads.raspberrypi.org/raspios_lite_armhf_latest --trust-server-names -P ~/Downloads
```

Use `sha256sum filename` if you wish to validate the checksum.


### write image

First set up environment variables to control 
the process and answer certain questions:

```
MEDIA_DEVICE=
MEDIA_LABEL=
IMAGE_FILENAME=
NEWHOSTNAME=
# Options...
WIFI_SSID=      (or omitted if no wireless)
WIFI_PSK=
ENABLE_SSH=true (or false or omitted)
HEADLESS=true (or false or omitted)
```

Then use these [commands to write the Distro to Flash](https://github.com/artmg/lubuild/blob/master/help/configure/write-Distro-to-flash.md#flash-two-partitions) **EXCEPT** the last section to Power it Down. 


### expand partition

Raspbian images are full disk images, 
with an MBR (Master Boot Record, aka 'msdos'),
and a small boot partition followed by 
a main second partition truncated to the size required. 
Here are some example sizes. 

Partition | Jesse Lite Feb'16 | Buster Desktop Jul'19 | Notes
--- | --- | --- | ---
Initial gap | 4.2 MB | 4.2 MB | sectors skipped before 8192
FAT 'boot' | 60 MB | 256 MB | LBA, no bootable flag
Main Linux | 1.3 GB | 3.3 GB |

Naturally you are likely to want to use the space on your microSD for programs and data, 
so you are likely to want to expand that partition 
to fill the free space otherwise left on the disk.


```
# credit - http://elinux.org/RPi_Resize_Flash_Partitions
# the article also explains why as well as various options for how

MEDIA_DEVICE=sdX9


# to manipulate partitions they should not be mounted 
udisksctl unmount --block-device /dev/${MEDIA_DEVICE:0:3}1
udisksctl unmount --block-device /dev/${MEDIA_DEVICE:0:3}2

# sudo parted /dev/$MEDIA_DEVICE resize 
# help

# WIP #################
# note that neither command line option (parted not fdisk delete and recreate) 
# has a simple option to automatically expand to fill all available space
# 
echo "================================================
  for now use fdisk
   - Print to see current start
   - Delete partition (2)
   - create New and accepting most defaults 
   - First Sector: type value from table printed
   - do NOT remove the partition 2 signature
   - write the new table and exit
================================================"

sudo fdisk /dev/${MEDIA_DEVICE:0:3}

# do a consistency check and resize the inner volume 
sudo e2fsck -fy /dev/${MEDIA_DEVICE:0:3}2
sudo resize2fs /dev/${MEDIA_DEVICE:0:3}2
```

For more information about expanding partitions, 
and how other tools and distros do it, 
see: 

* https://github.com/artmg/lubuild/blob/master/help/configure/write-Distro-to-flash.md#raspberry-pi


### set hostname before initial boot

TTD: Check consistency of variable names with other sections

Note: this automation in the rest of this page 
is similar to that used in the pages below, 
so perhaps they could be merged at some point?

* [Buildroot](https://github.com/artmg/MuGammaPi/wiki/buildroot)
* [ArchLinuxArm install](https://github.com/artmg/MuGammaPi/wiki/arch-linux-install)
* [write Distro to flash](https://github.com/artmg/lubuild/blob/master/help/configure/write-Distro-to-flash.md) 
* [disks - rename](https://github.com/artmg/lubuild/blob/master/help/configure/disks.md#rename)


```
NEWHOSTNAME=MyRaspbianName
# if you also want to set up your wifi then use
WIFI_SSID=your-station-name
WIFI_PSK=Your_wifi_password
# country should be capitals (no quotes)
WIFI_COUNTRY=GB

OLDHOSTNAME=raspberrypi

# remount at a consistent point
# this assumes a first FAT boot partitions
# followed by a second main OS partition (root)
MOUNT_BOOT=/media/$USER/osboot
MOUNT_ROOT=/media/$USER/osroot

sudo umount /dev/${MEDIA_DEVICE:0:3}1
sudo umount /dev/${MEDIA_DEVICE:0:3}2
sudo partprobe

sudo mkdir -p $MOUNT_BOOT
sudo mkdir -p $MOUNT_ROOT
sudo chmod 777 $MOUNT_BOOT
sudo chmod 777 $MOUNT_ROOT
sudo mount /dev/${MEDIA_DEVICE:0:3}1 $MOUNT_BOOT
sudo mount /dev/${MEDIA_DEVICE:0:3}2 $MOUNT_ROOT

sudo sed -i "s/$OLDHOSTNAME/$NEWHOSTNAME/g" $MOUNT_ROOT/etc/hosts
sudo sed -i "s/$OLDHOSTNAME/$NEWHOSTNAME/g" $MOUNT_ROOT/etc/hostname

# if you also want to set up your WIFI then use
# credit [https://github.com/artmg/MuGammaPi/wiki/Rasbian-basics#configure-Wifi-from-command-line]
if [[ $WIFI_SSID ]] ; then
sudo tee -a $MOUNT_ROOT/etc/wpa_supplicant/wpa_supplicant.conf <<EOF!
country=$WIFI_COUNTRY
network={
    ssid="$WIFI_SSID"
    psk="$WIFI_PSK"
}
EOF!
fi

# Recent updates to WPA components mean that the country code a) must be specified b) must be in CAPITALS c) should probably be without quotes.
# Also, recent versions of RaspiOS may require this following file to be place in /boot instead
# to avoid rfkill from blocking wifi

sudo cp $MOUNT_ROOT/etc/wpa_supplicant/wpa_supplicant.conf $MOUNT_BOOT

#
```


### enable ssh

As of November 2016, ssh is disabled by default. 
To enable it we create an empty file called `ssh` in the boot folder. 
See [https://www.raspberrypi.org/blog/a-security-update-for-raspbian-pixel/]

* if you enable ssh you **MUST** change the password on first boot
	* malware targets devices with default passwords
	* exploits already exist for raspbian default credentials

```
### enable ssh

if [[ "$ENABLE_SSH" = true ]] ; then
  sudo touch $MOUNT_BOOT/ssh
fi

```

### headless

If intend to run the device as headless, 
in other words with no screen attached, 
then you should not need as much 'GPU memory'.
Some other directly-connected devices, 
like the camera, may use graphics memory, 
(see the [Camera](https://github.com/artmg/MuGammaPi/wiki/Camera) article) 
but if this is mainly a server then you can 
free up memory for the CPU processor to use:

```
if [[ "$HEADLESS" = true ]] ; then
sudo tee -a $MOUNT_BOOT/config.txt <<EOF!

# allocate less graphics memory for headless system
gpu_mem=16
EOF!
fi

```

NB: because you are limiting the graphical memory, 
certain features may be disabled, and you may see 
warnings or errors in the system log. For instance 
`vchi` may give errors at startup if the
VideoCore (Broadcom's on SoC GPU) Host Interface 
cannot access that memory. For more detail see 
https://www.raspberrypi.org/documentation/configuration/config-txt/memory.md


### Cleanup

```
### cleanup
sync
sudo umount /dev/${MEDIA_DEVICE}1
sudo umount /dev/${MEDIA_DEVICE}2
sudo rmdir $MOUNT_BOOT
sudo rmdir $MOUNT_ROOT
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


# NB: NO need to set a Root Password
# Raspbian (like Debian) leaves 
# the root password disabled by default. 
# This is to block actors who try to use
# the root account as an attack vector
```

### Updates

```
# elevate to get password if required
sudo echo

# look for latest contents of repos
sudo apt update
# upgrade all, as you have no config yet to break
sudo apt -y dist-upgrade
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
# https://github.com/artmg/lubuild/blob/master/help/configure/disks.md#rename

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

#### Disconnecting ethernet makes wireless drop

Note that you may percieve issues if you 
plug in to set up wireless, 
then disconnect the wired connection – 
it may seem that you get no response to pings 
on the wireless either!

This is simply because the routing table is built to prefer the ethernet connection 
(check with `route -n`, credit https://raspberrypi.stackexchange.com/a/50665 ), 
and might not adjust immediately when you 
remove that ethernet, so the ping-return can't get back. 

When you restart the device with no ethernet, 
the wifi should come up just fine.


#### disable wireless

If you have a Pi 3 or 4, but wish to only use Ethernet
then you can simply prevent the wifi stack from loading 
at boot time. 
credit - https://raspberrypi.stackexchange.com/a/108553
help - https://github.com/raspberrypi/firmware/blob/master/boot/overlays/README

```
sudo tee -a /boot/config.txt <<EOF!

# disable the onboard wireless network
dtoverlay=disable-wifi
EOF!
```


### Network discovery

Basic local network discovery services, 
including name resolution and service advertisement, 
are provided over broadcast by mDNS 
(a.k.a. Bonjour, ZeroConf or Avahi). 
Most services provide their own advertisement files 
but some may need manual configs. 

For more see https://github.com/artmg/lubuild/blob/master/help/configure/Networked-Services.md

NB Raspbian (even Lite) may already include mDNS packages

```
sudo echo


if [[ $"SERVICE_DISCOVERY"=true ]] ; then
  sudo apt update
  sudo apt install -y libnss-mdns
  # credit - https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=18207

  # debug
  # http://askubuntu.com/questions/460371/trouble-using-ssh-and-avahi
fi
```

### Remote logging

If the server is defined in environment variables, 
this will install the rsyslog client (comes with Raspbian Lite)
and point the logs towards the nominated server

```
sudo echo

if [[ $SYSLOG_SERVER ]] ; then
  # connect SysLog client to nominated server
  # set your syslog server ip with...
  #*.* @x.x.x.x
  sudo apt install -y rsyslog
  sudo tee -a /etc/rsyslog.conf <<EOF!
*.* @$SYSLOG_SERVER
# SYSLOGD_ARGS=-n -R $SYSLOG_SERVER
EOF!

  sudo service rsyslog restart
fi
```

### SSH certificates

If you intend to continue managing this device via SSH, 
best practice is to use certificates instead of passwords. 
This also makes it quicker and easier to safely access your devices. 

For instructions see 
https://github.com/artmg/lubuild/blob/master/help/configure/Networked-Services.md#generate-and-install-ssh-certificate
You can define your configuration parameters in a simple block such as:

```
REMOTE_HOST=myserver
REMOTE_DOMAIN=.lan.local
REMOTE_USER=pi
ADMIN_GROUP=mypiservices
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

```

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
