

## time lapse photography

### equipment

The basics are:

* a Raspberry Pi single board computer - we used the model 2
* a Camera Module - ours was v1 with 5 Megapixel resolution
* power supply - we used a Micro USB cable, a phone charger and a mains extension lead
* USB wifi dongle 
* USB flash drive to store the photos (see below)

Initially we plugged in a network cable to configure the our wifi router authentication. 
Then, to avoid keeping a monitor, keyboard or network cable attached, we used a 
[Remote Desktop](https://github.com/artmg/MuGammaPi/wikiRemote-Desktop) connection 
to control the Pi.

#### keeping it still

Time-lapse photography means the camera must be kept completely still for hours. 
We used an old **selfie-stick** to hold the Pi at the angle and position we wanted, 
and a quick-clamp to keep the selfie stick firmly in place. This was much easier 
considering we only had the thin USB power cable attached to the Pi. 


#### makeshift lens

If you want to focus half a metre away or less, then your may find your single focus camera unit lacking. A cheap and simple solution is strapping a lens from a cheap pair of **reading glasses** directly in front of the camera unit. The common +2.00 graduation will allow you to capture at around 20cm away. 


### preparing for your shooting


#### calculating the gap between frames

Essentially you need to work out how long you want the final movie to last, at 24 frames per second.
The when you compare this to how long the capturing will last, you can decide how much time to wait between frames. If you're not sure, take frames more regularly ... you can always throw away every other, or even 4 out of 5 if it would be boring ... at least you miss nothing like this. 

* If you want it to last for 1 minute, that's 24*60=1440 frames. 
* Let's multiply that by 5 to make sure we capture enough =7200 frames.
* Supposing your overall duration is 24 hours that 86,400 seconds (86400000ms). 
* 86400/7200 = 12 seconds between frame (12000ms)

If there is some kind of set-up that might be interesting to show at the beginning, 
you might want to capture this at a faster rate, up to a frame per second, 
before going back to a longer gap between images for the duration of what happens next. 

Using the example timings above, in milliseconds of total duration and between frames, 
you command would be something like:

```
raspistill -o a%04d.jpg -t 86400000 -tl 12000
```

See **dropping frames** below to know how to speed up bits that are too long. 


#### USB storage sizing

You might find that your microSD does not have enough space for all these photos, 
so you can use a USB flash drive instead. At the default settings, the v1 camera's 5Mp images 
will each take just under 3MB or storage per shot.

If you are taking 7200 frames x 3MB you will need 22GB of space on your USB flash drive. 



### taking your first images

For a simple to understand and easy to follow introduction to time lapse photography see 
[https://computers.tutsplus.com/tutorials/creating-time-lapse-photography-with-a-raspberry-pi--cms-20794]

It guides you through the steps to:
* plug in camera module
* use the _NOOBS_ distribution to get the raspian operating system
* use **raspi-config** to enable the camera
* using **raspistill** to take a test shot
* using **screen** to run a capture that is resilient to loosing connectivity
* combine the captured stills into a movie


### previews

instead of capturing an image and copying (or viewing) the still, you can use raspistill in prview mode with -p (or -f for fullscreen). Note however that the camera board will remain active, and consuming power, for as long as you stream the preview. 

* help - [https://www.raspberrypi.org/documentation/usage/camera/raspicam/raspistill.md]


## Putting together your video

All the techniques shown below can be used on the Raspbian command line. 
If you prefer a graphical video editor to help you put together your final movie, 
consider using using your PC, plugging your USB flash drive containing the stills in, 
and try [OpenShot](http://www.openshot.org/) or other video editting software. 

#### dropping frames

if you want your video to run more quickly you can drop out every X-1 of X images 
(e.g. 4 our of 5 to make it run five times as quickly)

```
ls -d MyStillsFolder | awk '{nr++; if (nr % 5 == 0) print $0}' > stills5x.txt
```

If you want to do a quick check of the overall video, do this at 100x. 
It will be quick to create and allow you to tweak the options below until they are right. 

Then once you slow it back down to 5x you will get a feel for any sections to want to cut out, 
or even make slower. You can do all this with a **stillsChosen.txt** file that you put together 
from the stills5x or other files. Remove lines, or even repeat some to make sections last longer. 


#### orientation 

when you use mencoder to build the video you can add `-vf rotate=1` to turn clockwise, or `2` for anticlockwise. don't forget you need a comma to separate multiple -vf options. 


### Advanced Video Filter options

For Rotate, Crop, Scale, and other **-vf** options see
[http://www.mplayerhq.hu/DOCS/man/en/mplayer.1.html#VIDEO%20FILTERS]

If you want to crop the image use a photo editor like GIMP to make a rectangular selection 
and work out the Height and Width of that selection, then the X and Y of it's top left corner. 
You should also set the scale to be your Height and Width. See the following example:

```
mencoder -nosound -ovc lavc -lavcopts vcodec=mpeg4:vbitrate=8000000 -vf crop=891:1135:694:570,mirror,flip,scale=891:1135 -o OurTimeLaspeVideo.avi -mf type=jpeg:fps=24 mf://@stillsChosen.txt
```

## Stop motion animation

Rather than taking a shot at constant time intervals, you can control 
when to take each image, and arrange small changes to the subject between each. 
Then when you put the shots together into a video the subject will appear 
to change magically all by itself. 

Most of the process is as above, except you want manual control over 
when each shot is taken. Although you could use a remote terminal session to 
do this, it might be more convenient to have a simple push button. 
You could attach a button to your Pi's GPIO pins to do this, but leave it 
connected only by wires, not physically attached in case it moves the camera. 
For solutions see 

* [http://www.makeuseof.com/tag/make-stop-motion-video-rig-raspberry-pi/]
* [https://www.raspberrypi.org/learning/push-button-stop-motion/]

Alternatively, how about some kind of remote control, for instance with your 
mobile phone browser. 


### Candidates

* `motion` package
	- simple to install direct from Raspbian repos
	- runs as daemon (service starting up automatically on boot)
	- you can turn off motion-detection mode and use snapshot feature
	- includes web interface for interactive use
	- also has http API for use programmatically
		+ see [http://www.lavrsen.dk/foswiki/bin/view/Motion/MotionHttpAPI]
	- version 3.2 in many repos, quite old package
	- new version 4 being developed
	- works out of the box with USB cameras
		+ does it need `uv4l` or other libraries to use PiCam?
	- example install instructions:
		+ [https://pimylifeup.com/raspberry-pi-webcam-server/]
		+ 
*  RPi-Cam-Web-Interface
	- custom-built interface to run as a service
	- uses custom RaspiMJPEG executable forked from `raspicam` 
	- based on either `apache`, `nginx` or `php5` web servers
	- after setting up webservice, installation is simple
	- see [http://elinux.org/RPi-Cam-Web-Interface]
* triggercamera_app.py
	- python web server specifically for this purpose
	- [http://blog.cudmore.io/triggercamera/]
* 

Note: this is simply about an easy way to record frames when you want. 
If you really want to get serious about your animation, 
you might prefer a GUI interface that lets you review previous shots 
to get fluid-looking motion, e.g.: 

*  `qstopmotion` package
	-  C++ / Qt based GUI for cross-OS
	-  forked from original `stopmotion` package
*  stopmotion package
	-  dated but works
	-  add packages `uv4l uv4l-raspicam uv4l-raspicam-extras`
		+  credit [http://www.makeuseof.com/tag/make-stop-motion-video-rig-raspberry-pi/]
*  

## Roll your own code

* `picamera` python library [https://www.raspberrypi.org/blog/picamera-pure-python-interface-for-camera-module/]
	- example `pi-mation` also using `pygame` [https://www.gadgetdaily.xyz/raspberry-pi-stop-motion-animation/]
* 

