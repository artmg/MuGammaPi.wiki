The persistent storage on Raspberry Pi is provided by the MicroSD slot. This is where the operating system, applications and most user data are stored. You can add additional storage devices via the USB ports.

Distributions such as NOOBS are loaded on to a FAT partition, but the install will convert to another partition format (type = Unknown?)

## SD speed ##

The reader on the Raspberry Pi 2 is capable of speeds up to XXXXXXXXXXXXXX   ???

Most SD cards are judged on sequential read/write speeds, like when you save or view images from a camera. However the usage profile of a PC OS disk is more random read/write, so this is what you really need to measure & score on. 
 
For notes see https://www.raspberrypi.org/forums/viewtopic.php?p=53159

A lot of tests mention the Freeware [Crystal Disk Mark](http://crystalmark.info/download/index-e.html) which is compiled for Windows but may work under Wine?

For fuller details of how to test the read and/or write speed of media see [https://github.com/artmg/lubuild/wiki/Disks-and-layout#Speed_and_Capacity_tests](https://github.com/artmg/lubuild/wiki/Disks-and-layout#Speed_and_Capacity_tests) 