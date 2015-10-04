

# Robotic arm #

## Background ##

### Product ###

The [OWI 535 Edge robotic arm](http://www.owirobots.com/cart/html/owi-535pc-robotic-arm-kit-with-usb-pc-interface-assembled.html) 
is sold in the UK by [Maplin in kit form](http://www.maplin.co.uk/p/usb-controlled-robotic-arm-kit-a37jn).

### Hardware control ###

Note that the device is controlled by motors not servos, so the **precise positioning** at the end of movements is **not guaranteed**. At least one [project](http://eprints.fri.uni-lj.si/2971/) attempts to use inverse kinematics to calculate the actual position.

### Hardware Addons ###

* [EMGRobotics booster board](http://buildsmartrobots.ning.com/profiles/blogs/hacking-the-owi535-robot-arm-using-robotsee-the-ti-launchpad-and-)
* 

### Protocol ###

The [OWI Robotic Arm Edge USB Protocol](http://notbrainsurgery.livejournal.com/38622.html)  
sends 3-byte movement commands which then need to be stopped.

## Software and Drivers ##

### Windows ###

The product ships with a CDROM containing unsigned Windows drivers and a Windows GUI interface to control the motors, with option to record and replay sequences of movement.  

### Linux ###

#### kernel drivers ####

Maxin B. John has developed an [alpha linux kernel driver](https://github.com/maxinbjohn/robotic_arm_driver)
but the linux community [recommended](http://article.gmane.org/gmane.linux.kernel/1379933) using a userspace control via libusb as the preferred way forward.

#### libusb ####

    sudo apt-get install libusb-1.0-0

and if you want to avoid needing to be SU 
echo to create 

     /etc/udev/rules.d/95-robot.rules 
     ACTION==”add”, SUBSYSTEM==”usb”, ATTR{idVendor}==”1267″ ,ATTR{idProduct}==”0000″, MODE=”0666″

##### Fuse Basic #####

FUZE BASIC can control the arm: http://www.fuze.co.uk/2014/03/robot-arm/

However FUZE BASIC is a commercial derivitive of [RTB Return To Basic](https://projects.drogon.net/rtb/)


### Raspberry Pi ###

* The Maplin online store refers to the a [WikiHow article on using the arm with the Pi](http://www.wikihow.com/Use-a-USB-Robotic-Arm-with-a-Raspberry-Pi-%28Maplin%29) 
    * See also the [Pi forum article](https://www.raspberrypi.org/forums/viewtopic.php?f=37&t=4088)
    * [or](https://www.raspberrypi.org/forums/viewtopic.php?f=10&t=4088)
* Liz Quilty's [article on hacking the arm](http://www.slideshare.net/LizQuilty/hacking-the-owi-robotic-arm-presentation-liz-quilty-26037816)
* [Poly's Python for control](http://python-poly.blogspot.co.uk/search?updated-min=2011-01-01T00:00:00Z&updated-max=2012-01-01T00:00:00Z&max-results=17) - look in reverse order for the best understanding
* [Matt Dyson's Python arm control project](http://mattdyson.org/projects/robotarm/) that also demonstrates integration with an XBOX controller


### Robot Operating System (ROS) ###

The ROS wiki has an [article on the OWI 535](http://answers.ros.org/question/10541/owi-535usb-robotic-arm/)

### Arduino ###

This [article](http://www.instructables.com/id/Intro-and-what-youll-need/) shows how to skip the internal USB controller and drive the motors directly
