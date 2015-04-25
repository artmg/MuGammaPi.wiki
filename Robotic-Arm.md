

### Robotic arm

* is it model OWI-535 ? 

https://www.raspberrypi.org/forums/viewtopic.php?f=10&t=4088

FUZE BASIC can control the arm: http://www.fuze.co.uk/2014/03/robot-arm/

    sudo apt-get install libusb-1.0-0

and if you want to avoid needing to be SU 
echo to create 

     /etc/udev/rules.d/95-robot.rules 
     ACTION==”add”, SUBSYSTEM==”usb”, ATTR{idVendor}==”1267″ ,ATTR{idProduct}==”0000″, MODE=”0666″

However FUZE BASIC is a commercial derivitive of [RTB Return To Basic](https://projects.drogon.net/rtb/)
