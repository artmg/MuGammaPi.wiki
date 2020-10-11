The persistent storage on Raspberry Pi is provided by the MicroSD slot. This is where the operating system, applications and most user data are stored. You can add additional storage devices via the USB ports.

Distributions such as NOOBS are loaded on to a FAT partition, but the install will convert to another partition format (type = Unknown?)

## SD speed ##

The reader on the Raspberry Pi 2 is capable of speeds up to XXXXXXXXXXXXXX   ???

Most SD cards are judged on sequential read/write speeds, like when you save or view images from a camera. However the usage profile of a PC OS disk is more random read/write, so this is what you really need to measure & score on. 
 
For notes see https://www.raspberrypi.org/forums/viewtopic.php?p=53159

A lot of tests mention the Freeware [Crystal Disk Mark](http://crystalmark.info/download/index-e.html) which is compiled for Windows but may work under Wine?

For fuller details of how to test the read and/or write speed of media see [https://github.com/artmg/lubuild/wiki/Disks-and-layout#Speed_and_Capacity_tests](https://github.com/artmg/lubuild/wiki/Disks-and-layout#Speed_and_Capacity_tests) 

## Distro images ##

Most Distributions (distros) you are likely to install on your Raspberry Pi will come as a downloadable image file, which you can copy onto an SD card ready to set up and use.

These instructions assume you are on a debian-like linux operating system, such as Ubuntu, or even Raspbian on a Pi. If you use Windows or a Mac then please see (_link TBC_).

**Beware**: if you specify the **wrong** destination with the _dd_ command you risk loosing data.
```
# find the device id of your SD card reader 
sudo fdisk -l

# supposing your SD card is mmcblk0 then use pne of the following...

# for an img.gz or img.zip file use 
gunzip -c path/to/imagefile.img.gz | sudo dd of=/dev/mmcblk0_CHECK_AND_REMOVE_ME

# or for a tar.gz file use
tar xzOf path/to/imagefile.tar.gz | sudo dd bs=1M of=/dev/mmcblk0_CHECK_AND_REMOVE_ME

# to check progress run this in another terminal
watch -n15 'sudo kill -USR1 $(pgrep ^dd)'
```

As you can see, you cannot just paste these in without **checking the destination drive is correct** and removing from that underscore to the end of the line. Remember if you _dd of=_ to the wrong place **you WILL loose your precious data**. 

### mkusb, a safer alternative ###

The mkusb package is a handy wrapper to `dd` so you avoid toasting your data. It's readily available on ubuntu repos ([see lubuild article](https://github.com/artmg/lubuild/blob/master/help/configure/write-Distro-to-flash.md#choice--safer---mkusb)) but is a little harder to get onto RaspberryPiOS.

```
# help https://help.ubuntu.com/community/mkusb/gui/tarball
wget https://github.com/sudodus/tarballs/raw/master/dus-plus.tar.xz
tar -xvf dus-plus.tar.xz
cd dus-tplus
sudo ./dus-installer i
# or whatever dependencies it asks for
sudo apt install -y pv xterm dialog zenity grub2-common

# then run it and follow the prompts
sudo -H dus ubuntu-XX.XX.iso
```

The grub2-common package was added in the hope of 
creating persistent (casper) volumes on the live USB, 
but that might not be working yet, so on Raspberry Pi 
maybe just stick to regular 'live-only' installers.  

### Expanding the filesystem ###

Most distributions come as a partition image which is sized just large enough for the files needed for the base installation. This does not leave room for any data, additional programs, or even the temporary files you will inevitably need when actually using the distro. You generally have two options:

#### Expand to the full SD card size ####

If you do nothing special yourself, this is what will happen by default. The distro installer's Expand Filesystem option will make the main filesystem take over all the space on the SD card.

#### Create a secondary data partition ####

You may optionally wish to create a separate data partition to use up some of the SD card. The advantage to this approach is that your data will remain in place if ever you repeat the _Copy Distro Image to SD card_ process, for example if you later do a fresh installation of a new upgraded version.

Use your Disk Partition management program (e.g. **gnome-disk**) to create a new parititon to occupy the _rest_ of the SD card, from wherever you want the main filesystem to end (say half way through the SD card) all the way to the last sector.

Note that _some_ distros come with multiple partitions, and therefore expect to be written to the disk (e.g. _/dev/sdc_) rather than to an individual parititon (e.g. _/dev/sdc**1**_). In these cases the upgrade procedure would make you loose your secondary data partiton and all its data. Still, as long as you have kept a copy of this data somewhere, you can always recreate the secondary data partition before re-doing the expand filesystem. 

### Alternative disk configurations ###

<Could do with some comparative facts about USB speed vs SD speed of the Pi here>

As an alternative to storing the main OS on the SD card, you can use USB-connected devices. 
These might be USB thumb (flash) drives, USB Hard disk drives (USB HDD) or USB Solid State Drives (USB SSD).

Your options for alternate boot paths include:
* ReadOnly distro with Write files on USB
* BootOnly from SD with main Root on USB
 
For more info see:
* step-by-step for BootOnly towards USB: [https://samhobbs.co.uk/2013/10/speed-up-your-pi-by-booting-to-a-usb-flash-drive]
* the Pi's Boot Process explained: [https://thekandyancode.wordpress.com/2013/09/21/how-the-raspberry-pi-boots-up/]
* automatically mounting external drives in Raspbian: [https://github.com/artmg/MuGammaPi/wiki/Rasbian-basics#Automount]

### Headless setup ###

It may be that you can't (or don't want) to connect a screen, keyboard and mouse to your Pi when you set it up - this is known as a _headless_ configuration. You will find some useful resources explaining the process in the following links:

* [Tristan Collins' succinct commands](http://www.tristancollins.me/computing/headless-raspbian-installation/) to prepare and install headless
* [Peter Legierski's wider list of commands](http://blog.self.li/post/63281257339/raspberry-pi-part-1-basic-setup-without-cables) showing you how to prep most of the things you're likely to want
* [Robert A. Woods' reassuring rambling how-to](http://www.robertawood.com/blog/raspberry-pi/raspberry-pi-initial-setup-headless-no-monitor-or-keyboard-needed.html) with plenty of background for people who are unsure, and would like a better explanation of what they're actually doing at each step.
* [Foundation Forum on Headless NOOBS](https://www.raspberrypi.org/forums/viewtopic.php?f=63&t=52992) explaining how to remove other images if you insist on using the 'default' distro rather than picking the specific one you want to download

The most important command I use to prep the SD image, as we are a multi-Pi-household is:

    # choose a different computer name to help you identify your NEW headless Pi 
    sudo nano /path/to/sd/card/etc/hostname

I'm fortunate that my home router will resolve host names into the newly assigned DHCP addresses, as long as I add the **.lan** suffix: e.g.

    ssh pi@MyNewPiHostname.lan

