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

Notes: this may not be an exhaustive list. Also note that it is probably as simple to use the Serial SSH from 1 with the USB Host-to-Host from 2.

## Serial SSH over USB-TTL ##

* http://elinux.org/RPi_Serial_Connection
* http://raspi.tv/2012/how-to-run-raspberry-pi-with-no-monitor-or-network

## USBnet host-to-host ##

* http://www.linux-usb.org/usbnet/

## Android tethering ##

* http://elinux.org/How_to_use_an_Android_tablet_as_a_Raspberry_Pi_console_terminal_and_internet_router
* https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=24348
* https://www.raspberrypi.org/forums/viewtopic.php?f=36&t=18916

### Configure Pi USB as network interface

Options include:

* leave default IP or hardcode
* hot swap option for late connection

 