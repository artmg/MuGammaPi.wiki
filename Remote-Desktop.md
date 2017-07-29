
# Requirement

* Connect to the GUI Desktop from another PC
* Simply
* Without compromising security

# Solution

As SSH is configured by default on Pi, we will use SSH to Tunnel VNC. 

VNC is a remote desktop service, but it has no encryption of its own, 
and it only has a simple password for authentication. 
The "Secure" part of the name **S**ecure **SH**ell indicates that 
it can make up for these deficiencies. All traffic will be encrypted, 
and SSH uses the best array of authentication options you have available 
for logging onto a device. With SSH you can configure your devices 
to increase security or make connections available across the internet. 
Then, in whatever scenario you use SSH, VNC safely uses the tunnel it makes. 

A Tunnel is where SSH takes one of the network 'ports' from the remote device. 
This is not a physical network port, like the socket where you plug in 
an ethernet cable. It is one of the 65,536 numbered 'sockets' the 
device uses for communicting with others using TCPIP. SSH says 
"I'm going to take everything coming into and out of port, say, 5900 
at the remote end and divert it down my tunnel". 
Now it comes out of and goes into a port at your local end instead. 

There are pictures comparing communications with and without an SSH tunnel at 
[https://devzone.zend.com/3344/zend-studio-to-zend-debugger-over-ssh/] 


So the overall process to set up Remote Desktop is:

* connect with SSH that you have configured to create a tunnel
* authenticate to get yourself a remote command prompt
* start the vncserver remotely
* now locally run the vnc client to connect to your local end of the tunnel


## Basics

you can connect to the terminal simply using SSH

	ssh pi@192.168.x.x

If you don't know the IP address then use Samba Lookup...

	nmblookup raspberrypi


# VNC

## one time only setup

Prepare the server (your Raspberry Pi)
```
# credit https://www.raspberrypi.org/documentation/remote-access/vnc/
sudo apt-get install -y tightvncserver

# initial config
tightvncserver
```
Prepare your linux client
```
# credit - http://www.penguintutor.com/linux/tightvnc
sudo apt-get install -y xtightvncviewer libnss-mdns 
```

If you want to reset the vnc password, 
use `vncpasswd`


## each time you want to connect

From one terminal on your Linux client, connect SSH 

	ssh pi@192.168.x.x -L 5901:localhost:5901

Once SSH is connects the remote session, run the command... 

	vncserver

Then, from another terminal on your Linux client, run the VNC viewer 

	xtightvncviewer localhost:1

For ideas on Windows clients, using PUTTY, see http://raspisimon.no-ip.org/tunnelvnc.php

## simple instructions to connect

```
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
```

## Windows

If you want to connect from a Windows client you should get 

* puTTY [https://crl.ucsd.edu/handbook/vnc/]
	* you only need the EXE for remote dekstop
	* BUT you might find file transfer tools in the MSI handy
	* see SFTP and SCP in [https://github.com/artmg/lubuild/blob/master/help/configure/Networked-Services.md#sftp] 
* to generate and install a certificate (instead of username and password)
	* [https://github.com/artmg/lubuild/blob/master/help/configure/Networked-Services.md#generate-keys-on-windows]
* realvnc [https://www.realvnc.com]

The steps to configure puTTY are clearly explained at 
[https://crl.ucsd.edu/handbook/vnc/] 
