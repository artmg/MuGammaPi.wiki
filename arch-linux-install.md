
## Arch Linux Arm basics

This assumes you are creating an installed Arch OS on a microSD card 
for use in a RaspberryPi 2 or 3 from a PC running 
Lubuntu or other Ubuntu derivative (rather than from Arch or Raspbian)

For now AArch64 is not fully supported for Pi 3, so we use the 
same OS build for both Pi 2 and 3.

see also:

* example build of mpd/snapcast on alarm 
	* [https://github.com/artmg/MuGammaPi/wiki/multi-room-audio#arch-linux-arm]


### Links

* ALarm tweaks for Pi hardware
	* [https://archlinuxarm.org/wiki/Raspberry_Pi]
* Arch tweaks for Pi hardware
	* [https://wiki.archlinux.org/index.php/Raspberry_Pi]
* Pragmatic installation guide
	* [http://elinux.org/ArchLinux_Install_Guide]
* 


## Install to SD

Credit:

* [http://elinux.org/ArchLinux_Install_Guide]
	* main steps
* [https://github.com/artmg/MuGammaPi/wiki/Raspbian-basics]
	* personalisation via variables

Browsing in pcmanfm in the folder containing the ISO image, press F4 for a terminal

NB: although the variables below include a new user name 
this is not yet implemented to the user password will be set for 
the **alarm** user.

```
#### Set your variables

# Media Device as Drive (e.g. sdb) rather than partition (e.g. sdb1)
MEDIA_DEVICE=
MEDIA_LABEL=
IMAGE_FILENAME=
NEWHOSTNAME=
USER_NAME=
USER_GROUP=
USER_DESC=
USER_PWD=
ROOT_PWD=
WIFI_SSID=
WIFI_PSK=

#### Prepare

# enter your password for su
sudo echo

# udisks2 is probably installed by default on ubuntu
sudo apt-get install -y udisks2 mtools
# avoid the error "not a multiple of sectors"
echo mtools_skip_check=1 > ~/.mtoolsrc
# also get mkpasswd
sudo apt-get install -y whois

#### Partition

sudo fdisk /dev/$MEDIA_DEVICE
```

* Type o
	* This will clear out any partitions on the drive.
* Type p 
	* to list partitions. There should be no partitions left.
* Type n, then p for primary, 1 for the first partition on the drive
	* press ENTER to accept the default first sector, 
	* OR should it be larger (e.g. 8192) for some flash media?
	* then type +100M for the last sector.
	* Y to remove vfat signature
* Type t, then c to set the first partition to type W95 FAT32 (LBA).
* type p, 
	* to check the end sector of that first partition
* Type n, then p for primary, 2 for the second partition on the drive, 
	* and then press ENTER twice to accept the default first and last sector.
* Type w, to Write the partition table and exit

```
# review partitions
sudo fdisk -l /dev/$MEDIA_DEVICE

# Create the filesystems
mkfs.vfat /dev/${MEDIA_DEVICE}1
mkfs.ext4 /dev/${MEDIA_DEVICE}2

# Setting name on both partitions so Ext4 shows up on booted Pi and FAT shows up when inserted on other system
# Rename 1 FAT and 2 Ext4 
SHORT_LABEL=${MEDIA_LABEL:0:8}
mlabel  -i /dev/${MEDIA_DEVICE}1 ::${SHORT_LABEL^^}\_OS
e2label    /dev/${MEDIA_DEVICE}2 $MEDIA_LABEL\_disk

# display labels
mlabel  -i /dev/${MEDIA_DEVICE}1 -s ::
e2label    /dev/${MEDIA_DEVICE}2 

sudo mkdir -p /media/$USER/archboot
sudo mkdir -p /media/$USER/archroot
# maybe not needed now as we had to sudo the extract and move below
sudo chmod 777 /media/$USER/archboot
sudo chmod 777 /media/$USER/archroot
sudo mount /dev/${MEDIA_DEVICE}1 /media/$USER/archboot
sudo mount /dev/${MEDIA_DEVICE}2 /media/$USER/archroot

#### unpack the files from the image

# extract but avoid messages about Ignoring unknown extended header keyword from Mac-built tarballs
sudo tar xvzf $IMAGE_FILENAME -C /media/$USER/archroot --warning=no-unknown-keyword 

# finish the writes
sync

# move the boot files to the fat partition
sudo mv /media/$USER/archroot/boot/* /media/$USER/archboot


#### configure the OS

# set the hostname
sudo sed -i "s/alarmpi/$NEWHOSTNAME/g"    /media/$USER/archroot/etc/hostname
sudo sed -i "s/localhost/$NEWHOSTNAME/g"  /media/$USER/archroot/etc/hosts

if [[ $WIFI_SSID ]] ; then
sudo tee -a /media/$USER/archroot/etc/wpa_supplicant/wpa_supplicant.conf <<EOF!
network={
    ssid="$WIFI_SSID"
    psk="$WIFI_PSK"
}
EOF!
fi



# best practice not to use root but create new user
# also set a strong root password
## credit https://wiki.archlinux.org/index.php/reset_root_password
#passwd --root /media/$USER/archroot root
#echo "root:${ROOT_PWD}" | sudo chpasswd --root /media/$USER/archroot  --crypt-method SHA512
### or see the manual bash commands if you could not use --root
### https://gist.github.com/jriguera/f97925ca7534a75eedfa
PASS="$(mkpasswd --method=sha-512 '${ROOT_PWD}')"
sudo sed -i "s|^\(root\):\([^:]*\):\(.*\)\$|\1:${PASS}:\3|g" /media/$USER/archroot/etc/shadow
# also set default alarm user
PASS="$(mkpasswd --method=sha-512 '${USER_PWD}')"
sudo sed -i "s|^\(alarm\):\([^:]*\):\(.*\)\$|\1:${PASS}:\3|g" /media/$USER/archroot/etc/shadow


## add new user as sudoer in own group
#groupadd --root /media/$USER/archroot $USER_GROUP
#useradd  --root /media/$USER/archroot $USER_NAME --gid $USER_GROUP --comment "${USER_DESC}" --create-home
#echo "$USER_NAME:${ROOT_PWD}" | chpasswd --root /media/$USER/archroot 
## useradd  --root /media/$USER/archroot $USER_NAME --gid $USER_GROUP --comment "${USER_DESC}" --create-home --password "$(mkpasswd --method=sha-512 '${USER_PWD}')"
# #### $USER_PWD
## according to /etc/login.defs in image default hash on arch is SHA512
## hope the --root takes this into consideration
## if not need to use chpasswd --crypt-method SHA512

# Unmount the two partitions:
sudo umount /media/$USER/archboot /media/$USER/archroot
# remove the mount points
sudo rmdir /media/$USER/archboot 
sudo rmdir /media/$USER/archroot

```

## what you get

In the armv7l release with linux kernel 4.9.36-1-ARCH (Fri 7 Jul 2017) 
you get 144 packages installed including the following notables:

* cryptsetup, dhcpcd, inetutils, iptables, openssh, perl
* sqlite, systemd (incl. systemd-timesyncd), wpa_supplicant

Most things you will want, however, you'll likely have to install yourself!



## post boot manual steps

* install + configure
	* check wifi
		* [https://wiki.archlinux.org/index.php/WPA_supplicant#At_boot_.28systemd.29]
	* initramfs ? [https://gist.github.com/rasschaert/0bb7ebc506e26daee585]
* 

### basic security

```
# ssh as user
ssh alarm@myhostname

# set passwd if you haven't
passwd

# then su to root
su

# set passwd if you haven't
passwd

# Update all packages
pacman -Syu --noconfirm
# Install sudo
pacman -S sudo --noconfirm

# add privilege for alarm via wheel group without password
# uncomment   %wheel ALL=(ALL) NOPASSWD: ALL
# with x then :w save :x exit
visudo

# check
cat /etc/sudoers

# back to alarm
exit

### Locale / region

SET_LANG=en_GB.UTF-8
SET_ENC=UTF-8
SET_TIMECITY=Europe/London

echo "$SET_LANG $SET_ENC" > /etc/locale.gen
locale-gen
export LANG=$SET_LANG
echo "LANG=$SET_LANG" >> /etc/locale.conf
timedatectl set-timezone $SET_TIMECITY
#ln -s /usr/share/zoneinfo/$SET_TIMECITY /etc/localtime

```


## services

### nfs

* Variations to Ubuntu / Raspbian [https://github.com/artmg/lubuild/blob/master/help/configure/Networked-Services.md#nfs]
```
#install
sudo pacman -S nfs-utils
# fstab entry
$NFS_SERVER:/$NFS_EXPORT   /mnt/nfs/$LOCAL_MOUNT   nfs   rsize=8192,wsize=8192,timeo=14,_netdev	0 0
# or even using automount options
$NFS_SERVER:/$NFS_EXPORT   /mnt/nfs/$LOCAL_MOUNT   nfs   auto,x-systemd.automount,x-systemd.device-timeout=10,timeo=14,x-systemd.idle-timeout=1min	0 0
# credit [https://wiki.archlinux.org/index.php/NFS#Mount_using_.2Fetc.2Ffstab_with_systemd]
```

## AUR packages

### on arm

#### the 'hard' way

```
# credits - based on [https://wiki.archlinux.org/index.php/AUR#Installing_packages]
# [https://raspberrypi.stackexchange.com/a/511] from 2010 mentions additional packages and has git command
# [http://web.archive.org/web/20130809225135/http://archlinuxarm.org/developers/building-packages] says just base-devel

sudo pacman -Syu base-devel git

PACKAGE_NAME=package

git clone http://aur.archlinux.org/$PACKAGE_NAME.git
cd $PACKAGE_NAME
makepkg -Acs
# or if needed ...   makepkg --asroot -Acs
sudo pacman -Uy PACKAGE_NAME-*.pkg.tar.xz
```

#### the 'easy' way

* according to [https://github.com/archlinuxarm/PKGBUILDs] the ALArm repos include:
	* cower
	* packer

