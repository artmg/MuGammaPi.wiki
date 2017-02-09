
See also:

* how to automatically execute commands and scripts when Raspbian boots up
	- [Raspbian autostart](https://github.com/artmg/MuGammaPi/wiki/Raspbian-autostart.md)
* 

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

TTD: Check consistency of variable names with other sections

```
NEWHOSTNAME=MyRaspbianName

# take mount point from label set earlier (or set by hand)
MOUNT_POINT=$MEDIA_LABEL-disk 
MEDIA_ROOT=/media/$USER/$MOUNT_POINT

export NEWHOSTNAME
OLDHOSTNAME=raspberrypi
export OLDHOSTNAME

sudo sed -i "s/$OLDHOSTNAME/$NEWHOSTNAME/g" $MEDIA_ROOT/etc/hosts
sudo sed -i "s/$OLDHOSTNAME/$NEWHOSTNAME/g" $MEDIA_ROOT/etc/hostname

# if you also want to set up your wifi then use
WIFI_SSID=your-station-name
WIFI_PSK=Your_wifi_password
# credit [https://github.com/artmg/MuGammaPi/wiki/Rasbian-basics#configure-Wifi-from-command-line]
sudo tee -a $MEDIA_ROOT/etc/wpa_supplicant/wpa_supplicant.conf <<EOF!
network={
    ssid="$WIFI_SSID"
    psk="$WIFI_PSK"
}
EOF!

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
# [https://github.com/artmg/lubuild/blob/master/help/configure/Disks-and-layout.md#Rename]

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
```
