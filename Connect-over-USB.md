This is the ultimate "headless" solution, and includes a way to remotely use your Pi via nothing but a couple of GPIO pins!

## Requirements ##

Connect to a Raspberry Pi session without using any of the following

* the built-in wired Ethernet connection
* the built-in HDMI connector
* a wireless network adapter

## Solution overview

The three most commonly referenced solutions are:

1. SSH over Serial Connection via USB-TTL cable
2. USBnet connection via USB Host-to-Host cable or adapter
3. SSH from Android via USB cabled tethering  

footnotes: 
* this may not be an exhaustive list.
* it is probably as simple to use the Serial SSH from 1 with the USB Host-to-Host from 2.
* you could probably achieve the same effect by bending the requirements to allow using the built-in ethernet, if you had a cross-over network cable. However you would have the complication of IP addresses and subnets.

## Serial SSH over USB-TTL ##

 specialist cable, simple software

### the cable ###

This requires a specialist, but simple cable called a USB to TTL adapter. A common example is the [Adadfruit 954](http://www.adafruit.com/product/954), now with its distinctive light blue plug moulding, containing the circuitry. 

Many of the USB TTL adapters sold seem to be based on the FT232RL integrated circuit (IC), and you can get very cheap (£3 to £4) boards which break this IC out to a USB B connector, a series of pins (some expose ALL the IC's signals, and a handy voltage selector jumper. This is a great budget way to get all the TTL connectivity you need, whether its for your Pi or for hacking old wifi routers with open source software.

In case you care TTL stands for Transistor-Transistor Logic, which was the origin of us defining low voltage levels between 0-1v as OFF or FALSE, and higher levels from 2v to 5v as ON or TRUE - so now you know.

### the software ###

Because you are connecting using the humble old Serial connection standard (RS232), the mainstay of computer communications from the 1970s to the 1990s, it means the software solution is almost always _built-in_ - **telnet**.

### connecting it up

* http://elinux.org/RPi_Serial_Connection
* http://raspi.tv/2012/how-to-run-raspberry-pi-with-no-monitor-or-network

## USBnet host-to-host ##

* http://www.linux-usb.org/usbnet/

## Android tethering ##

 common cable, more software config

### the cable ###

You probably connect your android device to a USB cable most days, so you're bound to have one of these lying around.

* http://elinux.org/How_to_use_an_Android_tablet_as_a_Raspberry_Pi_console_terminal_and_internet_router
* https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=24348
* https://www.raspberrypi.org/forums/viewtopic.php?f=36&t=18916

### Configure Pi USB as network interface

Options include:

* leave default IP or hardcode
* hot swap option for late connection

