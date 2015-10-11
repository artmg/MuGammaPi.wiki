
# Requirement

* Connect to the GUI Desktop from another PC
* Simply
* Without compromising security

# Solution

As SSH is configured by default on Pi, we will use SSH to Tunnel VNC. The "Secure" part of the name **S**ecure **SH**ell indicates that all traffic will be encrypted, including VNC. Also, however SSH is altered, to increase security or make it available across the internet, VNC will follow suit.

## Basics

you can connect to the terminal simply using SSH

	ssh pi@192.168.x.x

If you don't know the IP address then use Samba Lookup...

	nmblookup raspberrypi

# VNC

## one time only setup

Prepare the Raspberry Pi

	# credit https://www.raspberrypi.org/documentation/remote-access/vnc/
	sudo apt-get install -y tightvncserver
	
	# initial config
	tightvncserver
	
Prepare your linux client

	# credit - http://www.penguintutor.com/linux/tightvnc
	sudo apt-get install -y xtightvncviewer libnss-mdns 

## each time you want to connect

From one terminal on your Linux client, connect SSH 

	ssh pi@192.168.x.x -L 5901:localhost:5901

Once SSH is connects the remote session, run the command... 

	vncserver

Then, from another terminal on your Linux client, run the VNC viewer 

	xtightvncviewer localhost:1

For ideas on Windows clients, using PUTTY, see http://raspisimon.no-ip.org/tunnelvnc.php

## simple instructions to connect

    # set up as per https://github.com/artmg/MuGammaPi/wiki/Remote-Desktop
    # if you prefer to pass the ssh password on the commandline install sshpass 
    
    # start up a terminal session and paste in these commands...
    
    ssh pi@raspberrypi.local -L 5901:localhost:5901
    # type in your password 
    
    # now you have your ssh connection
    vncserver -geometry 800x480 
    
    # this was a bit too big to fit
    # vncserver -geometry 1024x600 
    
    # start a separate terminal window
    # and run...
    
    echo raspbe|xtightvncviewer -autopass localhost:1
    
    # when you have finished, close the vnc viewer program
    # then close that separate (local) terminal window
    exit
    
    # go back to your ssh terminal window
    
    # stop the remote desktop server
    vncserver -kill :1
    
    # come out of the ssh session
    exit
    
    # and finally close that original terminal session
    exit
 
