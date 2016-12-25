
## time lapse photography

For a simple to understand and easy to follow introduction to time lapse photography see 
[https://computers.tutsplus.com/tutorials/creating-time-lapse-photography-with-a-raspberry-pi--cms-20794]

It guides you through the steps to:
* plug in camera module
* raspi-config enable camera
* try a test shot
* run a capture that is resilient to loosing connectivity
* combine the captured stills into a movie

### calculations

Essentially you need to work out how long you want the final movie to last, at 24 frames per second.
The when you compare this to how long the capturing will last, you can decide how much time to wait between frames. If you're not sure, take frames more regularly ... you can always throw away every other, or even 4 out of 5 if it would be boring ... at least you miss nothing like this. 

## makeshift lens

If you want to focus half a metre away or less, then your may find your single focus camera unit lacking. A cheap and simple solution is strapping a lens from a cheap pair of **reading glasses** directly in front of the camera unit. The common +2.00 graduation will allow you to capture at around 20cm away. 
 

## orientation 

when you use mencoder to build the video you can add `-vf rotate=1` to turn clockwise, or `2` for anticlockwise. don't forget you need a comma to separate multiple -vf options. 

## previews

instead of capturing an image and copying (or viewing) the still, you can use raspistill in prview mode with -p (or -f for fullscreen). Note however that the camera board will remain active, and consuming power, for as long as you stream the preview. 

* help - [https://www.raspberrypi.org/documentation/usage/camera/raspicam/raspistill.md]
* 