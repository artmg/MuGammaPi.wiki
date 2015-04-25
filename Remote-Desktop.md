
# Requirement

* Connect to the GUI Desktop from another PC
* Simply
* Without compromising security

# Solution

As SSH is configured by default on Pi, we will use SSH to Tunnel VNC. The "Secure" part of the name **S**ecure **SH**ell indicates that all traffic will be encrypted, including VNC. Also, however SSH is altered, to increase security or make it available across the internet, VNC will follow suit.

# VNC

## one time only setup

Prepare the Raspberry Pi

	# credit https://www.raspberrypi.org/documentation/remote-access/vnc/
	sudo apt-get install -y tightvncserver
	
	# initial config
	tightvncserver
	
Prepare your linux client

	# credit - http://www.penguintutor.com/linux/tightvnc
	sudo apt-get install xtightvncviewer

## each time you want to connect

From one terminal on your Linux client, connect SSH 

	ssh pi@192.168.x.x -L 5901:localhost:5901

Once SSH is connects the remote session, run the command... 

	vncserver

Then, from another terminal on your Linux client, run the VNC viewer 

	xtightvncviewer localhost:1

For ideas on Windows clients, using PUTTY, see http://raspisimon.no-ip.org/tunnelvnc.php
