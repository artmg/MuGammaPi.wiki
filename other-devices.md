see also:

* [Audio Hub] for sound-related hardware extras and alternatives


## How to outgrow the Pi hardware

What can you do when your application setup
out-consumes the Raspberry Pi performance capabilities?

What are the stages of upgrading your hardware?

### Reliability
  
* Use a rock solid PSU ('official')
* Move heavy write files out to USB

### Reliability or Performance

* Install an SSD (via USB)
	* will avoid issues writing to 'flakey' SD media, as SSD has protective firmware
	* should be a plug-in upgrade

### Performance

* Alternative arm SBCs (with SSD?)
* x86 (Intel/AMD) SBCs
* NUCs


### SSDs on Pi

Firt some general SSD notes

#### External SSD drives

External SSDs generally have USB sockets

* These only need cables, not adaptors
* Newest may have a USB-C
* Many have USB 3 Micro-B socket
	* Like USB Micro B with a mini one attached, the other side of a groove
* Older HDD drives may have USB B Micro or even USB Mini B, but not usually SSD

#### Internal SSD drives

Internal drives usually need adapters to connect to USB, like a SATA to USB adapter. Like 2.5inch HDD they should not need external power. Form Factors include:

* 2.5" - enclosed with SATA power / data connectors - using the Serial ATA protocol up to SATA III
* mSATA - mini SATA is an exposed board in a stubbier rectangle with connectors physically matching PCIe socket with a single notch 
* M.2 - exposed board with 2-notch connectors - longer and slimmer in its common 2280 form factor - the size and notch 'keying' varies (search Next Generation Form Factor - NGFF)
* NVMe - protocol for intense CPU to memory operations, usually with the same physical characteristics of M.2 devices - older motherboard firmware might not support booting over NVMe

Device/Adaptor combos can improve performance with software and protcols:

* USB Attached SCSI Protocol (UASP or sometimes UAS) will increase read and write speeds
	* `lsusb -t` to check if `Class=Mass Storage, Driver=uas` indicates the drive is using UASP
* The TRIM command (in ATA and similar) can improve write throughput by housekeeping in quiet times
	* It's not alsways so easy to enable on Pi (e.g. [this lot](https://www.jeffgeerling.com/blog/2020/enabling-trim-on-external-ssd-on-raspberry-pi))

### Connecting SSD to Pi

In many cases this should be a plug in upgrade. 
Older models may need a USB boot bit setting, 
or possibly even an empty FAT32 with the bootloader file bootcode.bin - https://www.raspberrypi.org/forums/viewtopic.php?t=225812#p1385832

Of course you may hit other performance limitations if you are on anything before a Pi 4. Lower spec devices, even the 3B+, use USB 2.0

If you have a Pi 4, and want a case with M.2 adaptor and cooling built in, 
the Argon ONE M.2 case is forty quid. 
It still uses an M.2 to USB (via an 
external loop!) but it 
makes a neat and robust footprint, 
as long as that metal doesn't dampen your wireless signal. 



## Alternative Single Board Computing (SBC) devices

These are essentially "the competition" for Raspberry Pi devices.

* Arduino
	* more advanced electronic component add-ons
* ODroid 
	* better hardware specs
* Wetek (play)
	* aimed at set-top and multimedia applications


x86 (Intel and AMD) maker boards are starting to arrive (e.g. Udoo x86). 
These are cheaper than NUC PCs, but still around £80-130. 


## Media Centre functional comparisons

* Music & Video streaming only - £40 - Fire TV Stick or Raspberry Pi - Kodi only
* Android TV streaming - £100 - Matricom G-Box Q2 + Remote Control - Kodi and any Android apps
* Full Smart TV box - £110 - Wetek Play 2 - Kodi, Android, TV tuner (& PVR if you add a hard drive)
* Mini Fanless PC (roku size) - £160 - Intel NUC various - Kodi, Browser, any PC apps you want

Current limitations with Browsing:

* OpenElec unofficial Chromium addon requires x86 (not ARM) - see Media Centre
* Raspberry Pi distro Raspbian supports Chromium browser app, but the OS is not optimised for media centre usage - might all be too much for the little Pi
* 

