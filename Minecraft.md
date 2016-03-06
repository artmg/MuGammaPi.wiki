
## Minecraft Pi edition

### About

* The Raspberry Pi **ReadMe** 'official documentation' for Minecraft - https://www.raspberrypi.org/documentation/usage/minecraft/README.md 
* Gamepedia's independent page on Pi Edition - http://minecraft.gamepedia.com/Pi_Edition
* Gamepedia's introduction to different Editions - http://minecraft.gamepedia.com/Minecraft#Platforms

### installing

If you use a recent NOOBS distro, Minecraft Pi edition is installed. If you have another distro, you can install it...

 sudo apt-get update
 sudo apt-get install minecraft-pi
 # credit https://www.raspberrypi.org/updates-to-minecraft-documentation/

#### on other platforms

The Pi (and pocket) editions are coded and compiled to execute on ARM hardware (socket on chip devices such as smartphones). If you want to code with Minecraft on other platforms like regular PCs, you need to use plugins such as RaspberryJuice - http://www.stuffaboutcode.com/2014/10/minecraft-raspberryjuice-and-canarymod.html


### Using Pi Edition to code...

The main purpose of Pi Edition is the ability to make calls to Minecraft from Python code, as a way to learn programming. The ReadMe has snippets to introduce some of the things you can do.

Introductory course for Minecraft Pi - https://www.raspberrypi.org/learning/getting-started-with-minecraft-pi/

Fuller documentation for the Minecraft Python API (including a full list of **Block IDs** and **Data Codes** for setBlock commands) - http://www.stuffaboutcode.com/p/minecraft-api-reference.html

#### modes

The world is in Creative Mode by default, but according to https://www.raspberrypi.org/updates-to-minecraft-documentation/#comment-1026720 there are scripts to set or emulate Survival Mode at http://www.ledgerlabs.us/raspberrypi/files/minecraft/patches/mcpipatched_survival_binary.zip
 

## Worlds

How to transfer worlds in and out of the Pi

According to gamepedia http://minecraft.gamepedia.com/.minecraft the worlds are stored in

 ~/.minecraft/saves/WorldName


Is there a world.ini file with a Generator section than controls

### renaming

Credit - https://mcpionline.wordpress.com/2013/02/19/installing-and-renaming-worlds/

You can use File Manager or Terminal to rename the worlds in their saved folder, simply by changing the folder name (Rename in File Manager or **mv** in Terminal).

 ~/.minecraft/games/com.mojang/minecraftWorlds/

### worlds on network shares

* Can we make Minecraft look at a network share for its worlds? 
* Will it be too slow?

## Server

see also the more in-depth server configurations in Lubuild 
[https://github.com/artmg/lubuild/blob/master/help/use/games-Minecraft.md]

### general server setup  

The official download site for Minecraft Server is the same as the client - http://minecraft.net/download.jsp

Normally running a Minecraft server requires a host running Java 6 JRE (or newer). Java JDK is a subset of JRE so will also work. OpenJDK 6 on Linux _might_ work but some issues have been reported (credit - http://minecraft.gamepedia.com/Server/Requirements )

* Linux command line server install - http://www.minecraftforum.net/viewtopic.php?t=628
* Linux explained server install - http://minecraft.gamepedia.com/Setting_up_a_server#Linux_instructions

### quick server

How to allow other people on your network to join you in your current world, enter chat and send **/publish**

credit - http://minecraft.gamepedia.com/Multiplayer#Local_area_network

### pi auto server

According to the Pi Minecraft ReadMe ... "Networked game - If multiple people connect Raspberry Pis to a local network they can join the same Minecraft world and play together. Players can see each other in the Minecraft world."

_(have not yet validated this)_

However you may not be able to mix and match editions (PC, Pocket, Pi) , according to http://www.minecraftforum.net/forums/other-platforms/minecraft-pi-edition/2294625

### pi server setup

The ArchLinux ARMv7 instructions at http://minecraft.gamepedia.com/Setting_up_a_server#Arch_Linux_ARMv7 claim to be tested on a Pi2.

* how to install Minecraft PE server - http://richard.mackney.com/minecraft-pe-server-on-raspberry-pi-2/
* Using Mojang server download - http://www.stuffaboutcode.com/2015/02/raspberry-pi-2-minecraft-server.html

According to http://minecraft.gamepedia.com/Custom_server_list#Survival there are two custom servers that support Pocket Edition (PE) on which Minecraft Pi is based:
* Dragonet
* PocketMine-MP



