## Introduction

CamJam EduKit #3 - Robotics

We used Lego to build our chassis, holding the motors in place, with space for the Pi in between. 

Other kit we added to what was supplied in the PiHut box:

* Raspberry Pi 3
	- we chose the 3 to avoid needing cables as it has built-in Wifi and Bluetooth
* 8GB micro SD card
	- This is the Raspbian recommended minimum size
	- as we went for Raspbian Jesse Lite, 4GB would proabably have done
* Pocket phone charger to power the Pi
* Short USB micro power cable
* 4 AA rechargeable batteries to put in the motor power pack
* some Contact Adhesive to glue the wheel bearing socket to a flat Lego piece
* hand-picked contents of your Lego box :)


## Installing software

We loaded Raspbian Lite onto our 8GB microSD card (see [Distros](https://github.com/artmg/MuGammaPi/wiki/Distros))

Once we turned on the Pi, we temporarily used a screen and keyboard to configure the following:

* sudo raspi-config 
	- set Hostname - to avoid confusion with other Pi devices on our network
	- Expand Filesystem to fill SD card
	- enable remote commands (SSH)
* Wifi connection details in WPA Supplicant
	- see [Raspbian basics - configure Wifi](https://github.com/artmg/MuGammaPi/wiki/Raspbian-basics#configure-wifi-from-command-line)
* reboot

Now we could connect remotely to the Pi using PuTTY [https://github.com/artmg/MuGammaPi/wiki/Remote-Desktop]


### required packages

We chose Raspbian (Jesse) Lite for a smaller download, but it comes without some of the **dependencies** (programs required) to follow instructions in the CamJam worksheets.

```
# check that package sources are up to date
sudo apt-get update
# update all software currently installed, including kernel
sudo apt-get upgrade
# now install the CamJam dependencies
sudo apt-get install python3 python3-rpi.gpio
# install other libraries we use below
```


## Place to copy the code

You cannot reliably copy the code from the CamJam worksheets, so they ask you to manually transcribe it. As much as this might be therapeutic for some, and educational for others, it can be a bind to have to re-type the lot. 

If you want to simply copy the code to paste it into your own local editor, see

[https://github.com/CamJam-EduKit/EduKit3/tree/master/Code]



## PS3 Remote Controller

With modern phones and remote control apps we are spoilt for choice, 
However the Playstation controllers just feel _right_ for commanding a small vehicle. 

NB: Two important steps with pairing your controller over Bluetooth

1. Remove all power to your PS3 console (or do this far enough away)
2. You will need to plug the PS3 controller into the Pi briefly during setup 

Most instructions were written for using USB bluetooth adaptors in the Raspberry Pi 2, so tell you to power off your Pi after installing software. If you are using a Pi 3 with Bluetooth onboard you can skip that step, as the adaptor will already be active. 


### Using pygame

This is rather a heavyweight solution, with loads of libraries being installed. 

```
# credit [https://www.piborg.org/rpi-ps3-help]

sudo apt-get -y install libusb-dev joystick python3-pygame
cd ~
wget http://www.pabr.org/sixlinux/sixpair.c
gcc -o sixpair sixpair.c -lusb
```

Once installed, the article [https://www.piborg.org/rpi-ps3-help] guides you through:

* Connecting the Controller over USB to the Pi
* using `sixpair` to make our Pi bluetooth the master of this controller
* using `bluetoothctl` to:
	- set the Bluetooth discoverable
	- identify the MAC address of the controller
	- try to connect
	- trust (pair with) the controller
	- test the inputs to see which controls you're pressing

#### Simple controller programme

Use the code at 

[https://github.com/artmg/MuGammaPi/blob/master/ps3ControlCamJamCar.py]

NB: due to limitations with pygame expecting a display, you must run this as sudo 

For possible workarounds see:

* [http://unix.stackexchange.com/questions/58961/how-do-i-let-an-sdl-app-not-running-as-root-use-the-console]
* [https://www.raspberrypi.org/forums/viewtopic.php?t=46096&p=388598]


#### Autostart

If you want this to automatically start up when the Pi boots then:

* copy the contents of the script at the link below
* open a command window via SSH
* paste in the scipt commands 

[https://github.com/artmg/MuGammaPi/blob/master/ps3ControlCamJamCar.InstallService.sh]

This should install the service and reboot to test it's running


* see also [Raspbian autostart](https://github.com/artmg/MuGammaPi/wiki/Raspbian-autostart.md)


### evdev

This is a much lighter-weight setup, but might be more work to hack.

see [https://pythonhosted.org/triangula/sixaxis.html]
or [https://www.raspberrypi.org/forums/viewtopic.php?t=130201&p=869560]
and [https://github.com/RPi-Distro/python-sense-hat/issues/9]


### other options


see also: 

* [https://docs.google.com/document/d/1z6bJ98HL0Mkx5gJ0zj70wZER22MLfqQsBr68-bxLPUg/edit]
* [https://github.com/retropie/retropie-setup/wiki/Setting-up-a-PS3-controller]
* [https://github.com/recantha/EduKit3-Bluetooth]
* [https://github.com/RetroPie/RetroPie-Setup/wiki/Setting-up-a-PS3-controller]
* [http://www.mikronauts.com/robot-zoo/hobbit/]
* [http://mattandshirl.blogspot.co.uk/2013/06/lego-car-controlled-by-raspberry-pi-and.html?m=1]
* [http://www.mikronauts.com/2016/05/29/serving-raspberry-pi-6-virtual-bumpers-robot-hotspot-wireless-joystick-remote/]
* []
