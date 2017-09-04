

# Robotic arm #

## Background ##

### Product ###

The [OWI 535 Edge robotic arm](http://www.owirobots.com/cart/html/owi-535pc-robotic-arm-kit-with-usb-pc-interface-assembled.html) 
is sold in the UK by [Maplin in kit form](http://www.maplin.co.uk/p/usb-controlled-robotic-arm-kit-a37jn).
It is also marketed as the Velleman KSR10

### Hardware control ###

Note that the device is controlled by motors not servos, 
so the **precise positioning** at the end of movements is **not guaranteed**. 
At least one [project](http://eprints.fri.uni-lj.si/2971/) attempts 
to use inverse kinematics to calculate the actual position.

### Hardware Addons ###

* [EMGRobotics booster board](http://buildsmartrobots.ning.com/profiles/blogs/hacking-the-owi535-robot-arm-using-robotsee-the-ti-launchpad-and-)
* 

### Protocol ###

The [OWI Robotic Arm Edge USB Protocol](http://notbrainsurgery.livejournal.com/38622.html) 
requires 3-byte movement commands to be sent via usb, with each bit 
relating to a specific action. 
The movement will continue until you send byte codes telling it to stop.

## Software and Drivers ##

### Linux ###

#### libusb ####

```
sudo apt-get install libusb-1.0-0
# add udev rule so you can send commands without being SU
echo ACTION==\"add\", SUBSYSTEM==\"usb\", ATTR{idVendor}==\"1267\" ,ATTR{idProduct}==\"0000\", MODE=\"0666\" \
| sudo tee -a /etc/udev/rules.d/95-robot.rules 
```
Once you have installed libusb you can use:

* PyUSB ctrl_transfer command
* C libusb_control_transfer command

I have yet to find a way to send USB Control Transfer messages directly from the command shell. 

### Python 

the Roboarm project by Vladimir Iakovlev exposes controls very simply

* Project page [https://pypi.python.org/pypi/roboarm/]
* docs [https://github.com/nvbn/roboarm/blob/master/docs/api.rst]
* credit [http://devinhenkel.com/what-the/control-owi-robotic-arm-from-scratch/]

#### with PS3 controller

To control the arm with a PS3 controller, you can use the libraries 
pygame and roboarm.

On Raspbian:

* install:  python3-pygame joystick libusb libusb-dev
* pip install roboarm
* for help configuring and pairing the controller 
	* see [https://github.com/artmg/MuGammaPi/wiki/CamJam-Robotics-Kit#using-pygame]


### Raspberry Pi ###

* The Maplin online store refers to the a [WikiHow article on using the arm with the Pi](http://www.wikihow.com/Use-a-USB-Robotic-Arm-with-a-Raspberry-Pi-%28Maplin%29) 
    * See also the [Pi forum article](https://www.raspberrypi.org/forums/viewtopic.php?f=37&t=4088)
    * [or](https://www.raspberrypi.org/forums/viewtopic.php?f=10&t=4088)
* Liz Quilty's [article on hacking the arm](http://www.slideshare.net/LizQuilty/hacking-the-owi-robotic-arm-presentation-liz-quilty-26037816) 
* [Liz Quilty's Web-based Python control](https://github.com/lizquilty/roboticarm/)
    * download code needs tweaking

```
# install apache2
sudo apt-get install -y apache2 git-core
# create folder and downloading lisquilty's python code
sudo git clone https://github.com/lizquilty/roboticarm.git /var/www/robot
# add the suggested httpd config Directory section using /var/www/robot
sudo nano /etc/apache2/sites-available/default
# restart apache to pick up new config
sudo service apache2 restart

# Now try browsing to 
#    http://pi-ip-addr/robot/armtrol.py

# Troubleshooting
# check apache error log
less /var/log/apache2/error.log
```

* [Peter Lavelle's Python control 'psuedo languange'](https://github.com/peterlavelle/maplinarm)
* [Poly's Python for control](http://python-poly.blogspot.co.uk/search?updated-min=2011-01-01T00:00:00Z&updated-max=2012-01-01T00:00:00Z&max-results=17) - look in reverse order for the best understanding
* Use XBox controller with [Matt Dyson's Python arm control project](http://mattdyson.org/projects/robotarm/) 
* Using a wii-mote instructable [http://www.instructables.com/id/Raspberry-Pi-and-Wiimote-controlled-Robot-Arm/]


#### kernel drivers ####

Maxin B. John has developed an 
[alpha linux kernel driver](https://github.com/maxinbjohn/robotic_arm_driver)
but the linux community 
[recommended](http://article.gmane.org/gmane.linux.kernel/1379933) 
using a userspace control via libusb as the preferred way forward.


##### Fuse Basic #####

FUZE BASIC can control the arm: http://www.fuze.co.uk/2014/03/robot-arm/

However FUZE BASIC is a commercial derivitive of [RTB Return To Basic](https://projects.drogon.net/rtb/)


### Robot Operating System (ROS) ###

The ROS wiki has an [article on the OWI 535](http://answers.ros.org/question/10541/owi-535usb-robotic-arm/)

### Arduino ###

This [article](http://www.instructables.com/id/Intro-and-what-youll-need/) 
shows how to skip the internal USB controller and drive the motors directly

### Windows ###

The product ships with a CDROM containing unsigned Windows drivers and a 
Windows GUI interface to control the motors, 
with option to record and replay sequences of movement.  

There is a win32 version of libusb available, 
which some say works fine with python on Windows. 
Search for libusb-win32 and the function usb_control_msg() 
(apparently timeout value must be set, and not be 0).

The simplest way to set up the USB driver with libusb-win32 is using Zadig

* Install Python3 for Windows from python.org
* Right click on shortcut to Open File Location for Start Menu / Programs / Python
* Right-click to create shortcut to CMD - save it as it is
* Right click on CMD shortcut to Edit properties
	* Start In - copy the value from one of the Python shortcuts
	* rename Command for Python
* use Command for Python to execute:
```
python -m pip install -U roboarm
```
* Use Zadig from [http://zadig.akeo.ie/] to install USB drivers
* For Device ID 1267 : 0000
	* Edit the name to "OWI535 Robotic Arm"
	* Choose libusb-win32
	* Install Driver

