
## Power requirements

### Raspberry Pi 2

The [recommended output specification](https://www.raspberrypi.org/help/faqs/#power) for a power supply adapter for the Pi 2 is:

* 5 volts
* **1.8 Amps**

However you may be able to supply less current depending what you connect to the Pi.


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


## CPU temperature

In [the Raspberry Pi FAQs](https://www.raspberrypi.org/documentation/faqs/) the working temperature range for the CPU is quoted as -40℃ to 85℃ although [some sources](https://makezine.com/2016/03/02/raspberry-pi-3-not-halt-catch-fire/) suggest it may withstand higher for short periods. The FAQs say you should only need a heatsink to dissipate heat if you overclock the CPU, presumably because the circuitry automatically throttles the CPU when temperatures go over 80℃. So if you want to [avoid throttling](https://raspberrypi.stackexchange.com/a/60251) (or want to overclock) then you might like to add one anyway, just in case.

As well as internally mounted heat sinks, you can also get aluminium cases that dissipate the heat outside the case, as long as you don't mind the case getting warm. The **[Flirc Case](https://flirc.tv/more/raspberry-pi-case)** has an extrusion that reaches down to the CPU to conduct heat out to the case, but it has a plastic bottom section that might allow wireless signals (Wifi and Bluetooth) to pass more easily. The **BIQU** and **Wicked Aluminum** cases also have an aluminium underside which touch the GPU too, to keep that cool, however they are more likely to interfere with radio signals. Don't forget that, as these cases need to match the exact position and profile of the chips on the Pi's circuit board, they may be limited to a specific model of Pi – so please check exact compatibility before you buy them.

### CPU tests

At 8:42 in [this video](https://www.youtube.com/watch?v=1AYGnw6MwFM) you can see how to stress-test your CPU cooling option. If also shows, between 9:19 and 10:20, comparative temperatures between the cooling options _they_ tried. Check out [more detail on the sysbench cpu test](https://www.geeks3d.com/20160322/tested-raspberry-pi-3-vs-raspberry-pi-2-cpu-and-gpu-benchmarks-burn-in-test/), but bear in mind that you take you own risk if you stress your device too far.

### Monitoring CPU temperature

You can use cron and syslog to periodically record the CPU temperature as follows:

```
sudo tee /etc/cron.d/cpu-temp-log <<EOF!
*/10 * * * * pi logger CPU Monitor `vcgencmd measure_temp` `vcgencmd measure_clock arm`
EOF!
```


## Troubleshooting

### Undervoltage

A simple Pi might be able to use 'any old' 5v USB power adaptor, 
sometimes even with only 500mA on older models. 
However, as you start adding more devices and connections into the 
Pi main board or USBs, you will begin to see some USB power supplies 
just can't keep up with it. 

The quickest and easiest way to diagnose these issues is by plugging 
a monitor into the HDMI. If there is a lightning bolt in the top right corner, 
you know that your Pi is not getting enough power. 

Some power supplies might not actually supply a powerful enough voltage, 
especially when you have more devices attached that want to draw 
more current. Try other more powerful or better quality adaptors. 
Also be aware that some lower quality cables may not transmit all the 
power efficiently from the supply to the Pi, so also try other cables.  
 
If better power supply does not resolve the issue, your device may simply 
not be able to drive all the devices you are trying to use. 
If the other suggestions on this page do not help, 
then consider using fewer (or more efficient) devices on any given Pi board. 


### specific issues

dmesg shows the (repeated) error during startup:

device descriptor read/64, error -71

and the USB device fails to read. However, when the device is replugged 
it works just fine

This occurred after numerous startup issues, which perhaps were related 
to the power supply being insufficient 
(only 500mA with Ethernet and 3 USB Flash drives) 
and so tried running with a 2000mA supply. 
This allowed the Pi to start up properly but still gave the above error. 

Tried adding to boot config ('firmware')

```
sudo editor /boot/config.txt 

# allow USBs to consume up to 1200mA instead of just 600mA
max_usb_current=1
# credit https://raspberrypi.stackexchange.com/q/27708
```
Did not help

Article [https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=42568] 
suggests Error -71 is apparently power related, and options include: 
adding ONE (or more) of the following to ``cmdline.txt`` 
usbcore.old_scheme_first=Y
usbcore.use_both_schemes=Y
dwc_otg.speed=1

