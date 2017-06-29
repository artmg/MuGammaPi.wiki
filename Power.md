
## Power requirements

### Raspberry Pi 2

The [recommended output specification](https://www.raspberrypi.org/help/faqs/#power) for a power supply adapter for the Pi 2 is:

* 5 volts
* **1.8 Amps**

However you may be able to supply less depending what you connect to the Pi.


### The main board ###

A [detailed analysis of the current drawn under different processing loads](http://raspi.tv/2015/raspberry-pi2-power-and-performance-measurement) 
varies between 230mA and **350mA***, depending on the processing, 
sometimes more during startup or when devices are first plugged in.
[Other devices adds](https://www.raspberrypi.org/help/faqs/#power): GPIO devices (50mA), HDMI output (50mA) and the Camera module (250mA).
The ethernet connection draws around 50mA even when idle. 

### USB devices ###

In addition, by default there is up to **600mA** available in total 
across the four USB ports. 
You can double this to 1.2A by [changing a setting in the firmware](https://www.raspberrypi.org/help/faqs/#power).  

When using pen drives (USB flash storage devices) you can expect 
between 50 and 100mA per device attached, 
increasing to just over 150mA per device during read and write operations. 

Devices like keyboards and mice do not have their own power, 
so may draw more current from the USB ports. 
Other devices have their own independent power supply 
(such as printers or externally powered disk drives), 
and these should draw very little current from the USB ports. 
If, however, the data connection cable has any extra circuitry, 
e.g. converting USB to Serial Port, 
then this will draw current from your Pi.

#### turn USB off to save power 

If you are very limited to the total power available (e.g. running on battery), 
BabaAwesam has [suggestions for reducing the drain from the USB controller](http://babaawesam.com/2014/01/24/power-saving-tips-for-raspberry-pi/) 
and the comments supply other suggestions for ways to shut down circuitry 
(like HDMI) to reduce consumption further. 
Some people recommend sticking to the older Model A 
if you want better longevity with a battery power supply.  

### hard disk power

See some [utilities and configurations to spin down hard disks](http://www.htpcguides.com/spin-down-and-manage-hard-drive-power-on-raspberry-pi/) 
to conserve power.

### total limit ###

The micro USB power socket [limits the total draw](https://www.raspberrypi.org/forums/viewtopic.php?f=46&t=98664) 
into the Pi at 2A.

