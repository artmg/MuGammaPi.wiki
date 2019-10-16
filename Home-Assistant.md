Home Assistant
==============

This article looks specifically at the home automation software called Home Assistant (HA or Hass).

See also:

* https://github.com/artmg/MuGammaPi/wiki/home-assistant-docker
    * deploying Home Assistant using Docker
* https://github.com/artmg/MuGammaPi/wiki/home-automation
    * For other deployment method with Home Assistant
    * For other home automation software products, such as Domoticz
    * For accompanying hardware products like radios
* https://github.com/artmg/MuGammaPi/wiki/other-devices#how-to-outgrow-the-pi-hardware
    * How to outgrow the Pi hardware
* https://github.com/artmg/MuGammaPi/wiki/audio-hub
    * for audio systems you can integrate and control using 
* https://github.com/artmg/MuGammaPi/wiki/Raspbian-basics
    * for setting up an OS ready if you are using a Pi to host Hass


## Install Home Assistant

This article currently focusses on a single deployment method. For others see 
https://github.com/artmg/MuGammaPi/wiki/home-automation#comparing-deployment-options

If you start to outgrow this deployment method you can:

* move onto a more complex and rich software setup in Docker Containers
    * https://github.com/artmg/MuGammaPi/wiki/home-assistant-docker
* Use a more resilient and performant hardware platform:
    * https://github.com/artmg/MuGammaPi/wiki/other-devices#how-to-outgrow-the-pi-hardware


### venv install

The Home Assistant software is written in Python 3. 
Once of the recommended methods of deploying it  
is using a [Python Virtual Environment](https://docs.python.org/3/tutorial/venv.html), 
a neat way to avoid clashes over version dependencies. 

Here are a straightforward set of instructions for 
installing on a clean Raspbian Stretch Lite distro, 
with a virtual environment set up in the folder 
**/srv/homeassistant/**.

Note that although the sudo command is used to 'become' 
the homeassistant user, the elevated privilege is rarely 
required. We simply use sudo instead of su 
so no user password is requested. 


```
### Dependencies
# credit - https://www.home-assistant.io/docs/installation/raspberry-pi/
# Install Python 3 with virtual environments and installer
# v3.5.3 requires c. 60MB on Stretch Lite 
sudo apt-get install -y python3 python3-venv python3-pip

# prepare homeassistant user etc
sudo useradd -rm homeassistant -G dialout,gpio
cd /srv
sudo mkdir homeassistant
sudo chown homeassistant:homeassistant homeassistant
sudo -u homeassistant -H -s

### venv
# Now as that user activate the virtual environment
cd /srv/homeassistant
python3 -m venv .
source bin/activate
# technically speaking, as you have initiated the current venv
# with python3 you no longer need to specify 3 after python or pip

### obtain python modules
# within that venv install the software and test it
python3 -m pip install wheel

# installing this software is likely to take a few minutes
pip3 install homeassistant
# if it fails with an error (such as urlopen) it could 
# be a simple network hiccup - just retry that command

### initial install
# this will likely to take a few minutes
hass
# once you see `(MainThread)` messages it is running
# test with http:MyServer:8123
# once the installation messages stop appearing...
# break with Ctrl-C
# and `exit` from su shell
```

### install as service

```
### autostart daemon
sudo tee /etc/systemd/system/home-assistant@homeassistant.service <<EOF!
[Unit]
Description=Home Assistant
After=network-online.target

[Service]
Type=simple
User=%i
# this is the command for hass in python venv
# credit https://www.home-assistant.io/docs/autostart/systemd/
ExecStart=/srv/homeassistant/bin/hass -c "/home/homeassistant/.homeassistant"

[Install]
WantedBy=multi-user.target
EOF!

sudo systemctl start home-assistant@homeassistant
sudo systemctl status home-assistant@homeassistant
```

## http services

Clients connect to Hass via a web browser, 
and by default this is on port 8123


### allow privileged ports

Note that this has to allow the home assistant user 
to attach to privileged ports (those under port 1024).
Normally only root can attach to privileged ports. 

```
# This will not work!
# sudo setcap 'cap_net_bind_service=+ep' /srv/homeassistant/bin/hass
# because it actually runs python
```

We chose to not use setcap to allow **any** python program whatsoever, 
but you make the choice for the security of your environment. 
We assume here that you are happy to trust any code run by the 
home assistant user to bind to listen for https.

```
sudo apt install -y autobind
sudo touch /etc/authbind/byport/443
sudo chown homeassistant:homeassistant /etc/authbind/byport/443
sudo chmod 755 /etc/authbind/byport/443

sudo sed -i 's\ExecStart=/srv/homeassistant\ExecStart=/usr/bin/authbind --deep /srv/homeassistant\g' /etc/systemd/system/home-assistant@homeassistant.service

```

If you are hesitant to allow access to any privileged ports, 
then consider using nginx to proxy in front of hass - 
see https://www.home-assistant.io/docs/ecosystem/nginx/

Alternatively you can use iptables to redirect


### automatic port redirects

Redirect to default port on correct protocol and 
fully qualified domain name (FQDN).

```
sudo apt install -y nginx

DOMAIN_NAME=example.tld
PROTOCOL_PREFIX=https
WRONG_PORT1=80
WRONG_PORT2=8123

# credit https://www.home-assistant.io/docs/ecosystem/nginx_subdomain/#http-to-https-redirection
# credit https://www.reddit.com/r/nginx/comments/4hov19/redirect_from_short_name_to_fqdn/

sudo tee /etc/nginx/sites-available/default <<EOF!
server {
    listen       $WRONG_PORT1;
    server_name  _;
    return       301 $PROTOCOL_PREFIX://\$host.$DOMAIN_NAME\$request_uri;
}

server {
    listen       $WRONG_PORT1;
    server_name  *.$DOMAIN_NAME;
    return       301 $PROTOCOL_PREFIX://\$host\$request_uri;
}

server {
    listen       $WRONG_PORT2;
    server_name  _;
    return       301 $PROTOCOL_PREFIX://\$host.$DOMAIN_NAME\$request_uri;
}

server {
    listen       $WRONG_PORT2;
    server_name  *.$DOMAIN_NAME;
    return       301 $PROTOCOL_PREFIX://\$host\$request_uri;
}
EOF!

```

remember to switch from the default port 8123 in configuration.yaml

http:
    server_port: 443

### Issues

#### Empty Response

If your browser tells you the server does not respond, it might be because you switched over to https with an ssl certificate.

If you use standard ports, you can 
redirect http (80) requests to https (443) 
by configuring a lightweight webserver to respond instead. 

If you use a custom port then you simply have to remember the correct protocol to specify on the url!

#### misc issues

```
[aiohttp.access] Error in logging
asyncio/sslproto.py", line 306, in get_extra_info
```

Fixed in recent Python versions
https://github.com/home-assistant/home-assistant/issues/9762

### https certificate issues with API

requests.exceptions.SSLError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:720)

This occurred when running scenegen on server with https certs

`sudo pip3 install certifi`

still fails

`sudo pip3 install requests[security]`

requests.exceptions.SSLError: ("bad handshake: Error([('SSL routines', 'tls_process_server_certificate', 'certificate verify failed')],)",)



## Maintain and troubleshoot


### Check the Logs

From the front-end, you can view the Logs on the About Page:

* open the side-bar
* look under Developer
* click on the last icon (i) for Info page
* when the "About" page appears, scroll down towards the bottom

If you are logged onto the console via ssh:

```
sudo journalctl -u home-assistant@homeassistant.service
```

and if you want to capture the logs into a file add `> filename` onto the end. See also Workflow Scripts below for **./log-view.sh**


### Update HA

```
# first ensure the service is stopped for the upgrade
sudo systemctl stop home-assistant@homeassistant

# credit - https://www.home-assistant.io/docs/installation/raspberry-pi/#updating

sudo -u homeassistant -H -s
source /srv/homeassistant/bin/activate
# you may want to upgrade the pip version at the same time
# pip3 install --upgrade pip
pip3 install --upgrade homeassistant

# this will begin the download and upgrade process
# which may take a few minutes

# although you could restart the service now, you might prefer 
# to run it in the console first time to check for errors
hass

# break with Ctrl-C once the installation messages stop appearing


# quit the virtual environment
exit

```

For other options, such as downgrading 
to a specific version, or upgrading to the beta or head, 
see https://www.home-assistant.io/docs/installation/virtualenv/#run-a-specific-version

### Upgrade Python

You may be interested to know that 
Raspbian's Python package versions 
lag behind the latest available for download from python.org.
You may instead choose to download and build 
the latest version by following instructions such as below:

NB: for python 3.7 - depends: add libffi-dev
Also use the make option:   `make -j4   # use 4 cores = much faster``

* https://www.scivision.dev/compile-install-python-beta-raspberry-pi/
* old sources 
  * https://samx18.io/blog/2018/09/05/python3_raspberrypi.html
  * https://gist.github.com/SeppPenner/6a5a30ebc8f79936fa136c524417761d

Alternatively you could use **conda** (not sure if 3.7 is there yet?)

* install in user (not sudo)
* add the rpi channel `conda config --add channels rpi` 
* install it precompiled `conda install python=3.6`
* you can even use conda to manage your environments `conda create -n hass python=3.6` that you then `source activate hass`


#### create new venv

Once you have upgraded the Python version
you must then create a new virtual environment 
using this newer Python version.

```
# credit https://community.home-assistant.io/t/you-just-won-the-lottery-how-do-you-build-the-most-stable-ha-server/50762/9

# stop the service so it can't interfere
sudo service home-assistant@homeassistant stop
# save the old environment
sudo mv /srv/homeassistant{,.`date +%y%m%d`}
# permission a folder for the new one
sudo mkdir /srv/homeassistant
sudo chown homeassistant:homeassistant /srv/homeassistant

# go into the user context ready to set up the new venv
sudo -u homeassistant -H -s

# check which versions are installed
ls -la /usr/bin/python*
# and choose the APPROPRIATE VERSION below

# use the version you want to create the venv 
# this may take a minute or three
python3 -m venv /srv/homeassistant
# now activate it
source /srv/homeassistant/bin/activate

# test the version
# in the venv the major version is set automatically
python --version
pip --version

# you may want to upgrade the pip version at the same time
pip install --upgrade pip

pip install homeassistant
hass
```

This method is less time consuming and more reliable than 
a previously used method of freezing the requirements.txt file
as described in https://community.home-assistant.io/t/python-3-6-upgrade-of-a-virtualenv/21722


### Upgrade Raspbian

Very occasionally you may come across an issue that requires 
you to upgrade your whole OS to a new version of Raspbian. 
It takes quite a while, but is pretty straightforward, 
and is usually far less effort than reinstalling afresh. 

```
# change e.g. from stretch to buster
sudo editor /etc/apt/sources.list
sudo editor /etc/apt/sources.list.d/raspi.list
sudo apt update

# do the upgrade
sudo apt dist-upgrade
# alternatively if you want it to be totally hands off...
# this leaves old configs you had changed as they were
# DEBIAN_FRONTEND=noninteractive sudo apt-get -o Dpkg::Options::=--force-confold -o Dpkg::Options::=--force-confdef -y --allow-downgrades --allow-remove-essential --allow-change-held-packages dist-upgrade
# credit https://stackoverflow.com/a/55043303

sudo apt autoremove
sudo apt list --installed
```

As the Python version is likely to have been upgraded, 
you should follow instructions above to recreate the venv.


## Workflow

Configuration tweaks:

* Begin editing entities in web UI
* Check the dev_state to see the settings
* move important settings into configuration files

Environments:

* set up a 'dev' instance in a virtual machine (e.g. Lubuntu on Virtualbox)
* save your config changes to GitLab (private repos for free)
* when tested, pull this config to your Live device

### make config easy to find

```
# link config/data folders back to default pi user's home
ln -s /home/homeassistant/.homeassistant/ ~/haconf
ln -s /srv/Data/ ~/hadata
```

### set up git for workflow

```
SERVICE_ID=gitlab
SERVICE_USER=myuser
SERVICE_DEVICE=myserver
SERVICE_EMAIL=email@me.com
SERVICE_HOST=gitlab.com
SERVICE_REPO=myrepo
SERVICE_FILEMODE=true
```

* you might pick filemode false if your repo was from a different OS
* Generate a main key on your main PC
    * see https://github.com/artmg/lubuild/blob/master/help/use/git-source-control.md#using-ssh-keys
    * Add SSH Key to Account Settings
* On instances generate different key
    * e.g. `SERVICE_USER=myuser-myhass`
    * go into the Project's Repository Settings
    * add as Deploy Key with Read-Write access

#### prepare to use git on device

```
#### Initial upload
sudo apt install -y git

# tweak permissions on folder owned by homeassistant user
cd ~/haconf
sudo chmod 777 .
sudo chmod -R 766 *
umask 11
```

#### first time to create repo

```
tee -a .gitignore << EOF!
/secrets.yaml
/home-assistant_v2.db*
/home-assistant.log
/.uuid
/.storage
/.HA_VERSION
EOF!

git init
git config user.name $SERVICE_USER
git config user.email $SERVICE_EMAIL
git remote add origin git@$SERVICE_HOST:$SERVICE_USER/$SERVICE_REPO.git
git config core.fileMode $SERVICE_FILEMODE

git add *
git add .gitignore
git status
git commit -m "Out of the box files from HA version `cat .HA_VERSION`"

git push -u origin master
```

#### OR clone an existing repo

```
git clone git@$SERVICE_HOST:$SERVICE_USER/$SERVICE_REPO.git
```

#### OR merge into the existing project

```
# just as first time 
git init
git config user.name $SERVICE_USER
git config user.email $SERVICE_EMAIL
git remote add origin git@$SERVICE_HOST:$SERVICE_USER/$SERVICE_REPO.git
git config core.fileMode $SERVICE_FILEMODE

git branch --set-upstream origin master

git branch --set-upstream-to=origin/<branch> master

git fetch
```

##### alternative method

**DON'T DO THIS** It may junk useful changes

```
# or did we do a 
# git pull
# git reset --hard

git reset origin/master  # This is how to spot the local changes

git commit -a -m "Added in latest version of skeleton files"
git push -u origin master

```


### Workflow scripts

Create the three workflow scripts you will use over and over again
to pull the latest config, restart the server 
and check the logs for progress/errors. 

```
cd ~/haconf

tee update-config.sh << EOF!
# updates the configuration from the repo
# and sets permissions
git stash
git pull
sudo chown homeassistant:homeassistant *
sudo chmod -R 777 .
EOF!
chmod +r update-config.sh

tee restart.sh << EOF!
sudo systemctl restart home-assistant@homeassistant
sudo systemctl status home-assistant@homeassistant
EOF!
chmod +r restart.sh

tee log-view.sh << EOF!
sudo journalctl -u home-assistant@homeassistant.service
EOF!
chmod +r log-view.sh
```

### Custom Components

#### HACS

This is a Community Store allowing you to browse, install
and update custom components from github

```
sudo -u homeassistant -H -s
HACS_DIR=/home/homeassistant/.homeassistant/custom_components
mkdir $HACS_DIR
cd $HACS_DIR
```

* download and install
  - https://custom-components.github.io/hacs/installation/terminal/
  - now `exit` from HA user context
* create a minimally privleged github access token
  - https://custom-components.github.io/hacs/installation/configuration/
  - this just allows HACS to browse github as you, not to modify any repos
* add this to your configuration.yaml

```
hacs:
  token: 
```

* pull the latest config version
* restart the server
* ensure you have added firewall allow rules for github.com


#### Manual example

The folder containing the HA configuration files is 
considered as an alias to `/config` so a `./www/` subfolder of it 
will be available at the front-end. 
Lovelace configuration has an internal alias to www 
called `local` where you must supply explicit filenames 
including versions. There is also the `customcards` alias, 
where no version is needed.

https://github.com/kalkih/mini-media-player

```
sudo -u homeassistant -H -s
mkdir -p www
cd www
wget https://github.com/kalkih/mini-media-player/releases/download/v1.2.2/mini-media-player-bundle.js
```

* add this to your ui-lovelace.yaml

```
resources:
  - url: /local/mini-media-player-bundle.js?v=1.2.2
    type: module
```

#### custom components in workflow

Using the manual approach to custom components 
will keep all files within the configuration folder 
and its subfolders. This makes them easy to manage, 
even in a Docker deployment. 

You may choose to leave all custom components to be stored 
and managed within your own git config repository. 
However you might consider that this constitutes unnecessary duplication
and decide instead to exclude the content but reference the source as follows.

* in your configuration folder...
   * add an exclusion into your `.gitignore` file
      * `www`
   * build a script to pull all external components upon demand
      * e.g. `www-get-components.sh`

```
# pull external components into www subfolder of configuration directory
(
  cd "$(dirname "$0")"
  mkdir -p www
  cd www

  wget https://github.com/kalkih/mini-media-player/releases/download/v1.4.1/mini-media-player-bundle.js
)
```


## Abstractions

Although this might be a little hard to get your head around at first, 
you can abstract entities in HA to make things easier to use. 
For example you can create groups of objects, 
so that several items can be controlled simultaneously. 
Or you can use automations to define _behaviours_, 
that can then be controlled via the interface or by other automations. 

### Light Groups

Here is a simple abstraction, but useful in a room with many identical lights. 

https://www.home-assistant.io/components/light.group/

Note that the resulting entity ids will be based on the name
but using the typical entity ID format, lowercase, underscores for spaces, dashes and non-alphnums
e.g. `Kitchen Lights` becomes `light.kitchen_lights`

For some background on alternatives to Light Groups with pros and cons see

* https://community.home-assistant.io/t/new-light-groups-why-migrate/46811
* https://bonani.tech/three-different-approaches-for-grouping-light-entities-in-home-assistant/

#### Workaround for parallel control

The current implementation of Groups and Scenes works through the entities in series,
which makes for a less pleasing effect in many cases. 
Here is an example of sequences being used to execute changes in parallel instead. 

https://github.com/home-assistant/home-assistant/issues/17477

### Automations to give human spaces context

Thanks to @Tinkerer in [HA Discord channels](https://discordapp.com/channels/330944238910963714/330990175188418561) for these suggestions

* Overview:
  * the first decision point is - is the room in use
  * Then the second is - if so, how bright is it/what state should the room be in
  * Then the third is - make it so!

* "is the living room occupied"
  * https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/living_room/living_room_occupied.yaml 
  * https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/living_room/living_room_not_occupied.yaml
  * Those look purely at whether the media devices in the room are being used - regardless of whether anybody is home, guests are over, etc
* define typical States for the room
  * https://github.com/DubhAd/Home-AssistantConfig/blob/master/input_select/living_room.yaml
* choose which state is the most appropriate
  * https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/living_room/living_room_day_on.yaml
  * uses the light level and whether the room is occupied to map the room to one of a number of states
* Use an automation to set the lights to the desired state
  * https://github.com/DubhAd/Home-AssistantConfig/blob/master/automation/living_room/living_room_lights_day_on.yaml
  * this is one of many examples
  * assumes that lighting automations are enabled


## Capture scene from current settings

Scenegen to capture current settings into yaml files for Scenes

https://github.com/home-assistant/scenegen

```
# credit https://www.home-assistant.io/docs/ecosystem/scenegen/
git clone https://github.com/home-assistant/scenegen.git
cd scenegen
sudo pip3 install configparser
```

### API tokens

* Create a Long Lived Access Token (LLAT):
 	* log onto instance
 	* show the Hass Menu (top left)
 	* click on the (i) account info symbol to see your Profile
 	* Long-Lived Access Tokens / Create Token
 	* copy the token and save somewhere safe
 
### scenegen example

```
LLAT=...
PORT=443
./scenegen.py https://server.domain.name:$PORT/api/states -k $LLAT
```

[certificate error]

tried:

sudo pip3 install certifi

sudo pip3 install requests[security]


requests.exceptions.SSLError: ("bad handshake: Error([('SSL routines', 'tls_process_server_certificate', 'certificate verify failed')],)",)


 
## Advanced configuration

### Configuration outside of yaml

Although your main means of controlling the HA config 
is via the configuration.yaml file and its subordinates, 
there is also some data from the GUI that goes into other places:


* .storage subfolder
	* auth
		* user accounts for GUI
	* auth_provider.homeassistant
		* hashed passwords for GUI users
	* core.entity_registry
		* discovered devices that have had custom attributes entered in the GUI
		* e.g. entity_id renamed to something more friendly
* home-assistant_v2.db
	* this is generally the historical data recored
* 

### Data onto USB

In order to make the device more resilient 
by reducing the probability of drive failure 
on the main OS microSD card, 
we can move the recorder database onto a USB flash drive instead. 

* (Moving database to USB)[http://blog.ceard.tech/2017/10/home-assistant-moving-logs-and-database.html]

You can also move (and trim) the log file too, 
not by using the `logger:` in configuration.yaml, 
but with command line options. 

* https://www.home-assistant.io/docs/tools/hass/
* https://community.home-assistant.io/t/custom-log-file-location/12360/13

#### with MySQL

Also, perhaps using MySql instead might help with resilience?

* (using MySql for Recorder)[https://www.home-assistant.io/components/recorder/#custom-database-engines]

```
# check where mysql cnf file could be
mysql --help | grep "Default options" -A 1 
# now edit it
datadir=
# use a sed to change this?
```

* Later could consider using influx db instead, 
although there may be a HA component (on its way to help with that)[https://community.home-assistant.io/t/64399]. 

### remote system maintenance

If you have any scripts that require privilege on remote device, 
such as reboot or shutdown, then you will need to 
set up the user and privileges on each device. 
The examples below use the username **sysmain** 
but you should choose your own for security

The solution for implementing this was inspired by 
https://www.youtube.com/watch?v=Ai7fqCWK41w

NB: There are simpler ways to set this up, 
but SSH weaknesses like Pivoting are real threats to security.
For more on SSH Hardening skim through the somewhat detailed 
https://csrc.nist.gov/publications/detail/nistir/7966/final

We use the Forced Command with Authorised Keys, 
so if a key is stolen it can only be used to execute that command. 
It simply means we need one key for reboot and another for shutdown.

```
# HA will act in the following context, 
# so become that user before creating the keys
sudo -u homeassistant -H -s

ssh-keygen -t rsa -N '' -f ~/.ssh/sysmain_reboot_key
ssh-keygen -t rsa -N '' -f ~/.ssh/sysmain_poweroff_key

# This is the server and any CURRENT username you use to log on manually
REMOTE_SERVER=username@remote.example.com

# set up a socket to hold open the connection for multiple commands
SSH_SOCKET=~/.ssh/$REMOTE_SERVER
echo "We are about to open an SSH socket in the HA user context 
This means no certs are yet in place, so you may need to:
  a) say 'yes' to add to known hosts
  b) enter the password for $REMOTE_SERVER"
# credit https://stackoverflow.com/a/51792596
ssh -M -f -N -o ControlPath=$SSH_SOCKET $REMOTE_SERVER

# don't use ssh-copy-id as that copies to the current user 
# who is logging on, not the new user we are about to create
# for now just push the public key to tmp

scp -o ControlPath=$SSH_SOCKET ~/.ssh/sysmain_reboot_key.pub $REMOTE_SERVER:/tmp/
scp -o ControlPath=$SSH_SOCKET ~/.ssh/sysmain_poweroff_key.pub $REMOTE_SERVER:/tmp/
ssh -o ControlPath=$SSH_SOCKET $REMOTE_SERVER

###########
# Now you are on the remote server, this will be the new username

SYSMAIN_USER=sysmain

# create a non-system user without any group memberships
sudo useradd -m $SYSMAIN_USER

#### ALLOW LOGIN AND SPECIFY COMMAND
# In a properly hardened environment we could have specific a source server too
sudo mkdir -p /home/$SYSMAIN_USER/.ssh
echo command=\"/bin/systemctl reboot\" "$(cat /tmp/sysmain_reboot_key.pub)" | sudo tee -a /home/$SYSMAIN_USER/.ssh/authorized_keys
echo command=\"/bin/systemctl poweroff\" "$(cat /tmp/sysmain_poweroff_key.pub)" | sudo tee -a /home/$SYSMAIN_USER/.ssh/authorized_keys

# ensure that permissions are correct on installed public keys
# see https://unix.stackexchange.com/a/365958
# credit https://unix.stackexchange.com/a/210232
sudo chown -R $SYSMAIN_USER:$SYSMAIN_USER /home/$SYSMAIN_USER/.ssh
sudo chmod 700 /home/$SYSMAIN_USER/.ssh
sudo chmod 600 /home/$SYSMAIN_USER/.ssh/authorized_keys

#### ALLOW calling the command
# granular permissions to not require sudo
# delegate only certain commands to certain users 
# credit https://unix.stackexchange.com/a/465236
# /bin/systemctl is the command that actually performs the reboots on debian 

sudo tee /etc/sudoers.d/101_HA_sysmain_down <<EOF!
# allow Home Assistant to ssh as this user and perform maintenance without sudo
$SYSMAIN_USER ALL=NOPASSWD: /bin/systemctl
EOF!

#### ALLOW THE ACTIONS IN POLKIT
# credit https://askubuntu.com/a/251942
sudo tee /etc/polkit-1/localauthority/50-local.d/allow-$SYSMAIN_USER-to-shutdown.pkla<<EOF!
[Allow this user to manage services]
Identity=unix-user:$SYSMAIN_USER
Action=org.freedesktop.systemd1.manage-units
ResultAny=yes

[Allow this user to set wall message]
Identity=unix-user:$SYSMAIN_USER
Action=org.freedesktop.login1.set-wall-message
ResultAny=yes

[Allow this user to poweroff]
Identity=unix-user:$SYSMAIN_USER
Action=org.freedesktop.login1.power-off
#Action=org.freedesktop.login1.power-off-multiple-sessions
ResultAny=yes

[Allow this user to reboot]
Identity=unix-user:$SYSMAIN_USER
Action=org.freedesktop.login1.reboot
#Action=org.freedesktop.login1.reboot-multiple-sessions
ResultAny=yes
EOF!



### Cleanup

# Exit remote shell
exit
# Need to paste the next bits separately #########

# exit the SSH 'Master' socket to close that
ssh -S $SSH_SOCKET -O exit $REMOTE_SERVER
# Exit the HA user context
exit

```

example of using this

```
reboot_test:
  alias: Reboot Test Script
  sequence:
    - service: shell_command.reboot_test

shell_command:
  myserver_reboot: 'ssh -i /home/homeassistant/.ssh/sysmain_reboot_key sysmain@my_server'

```

Note that for a combination of simplicity and security 
this method uses a key per command, 
due to the way that SSH Auth Keys Forced Command
replaces any proposed commands with the single one specified by the key. 

You could get around this limitations by using a wrapper 
like 'the only script' at 
http://at.magma-soft.at/sw/blog/posts/The_Only_Way_For_SSH_Forced_Commands/

If you were permitting a range of options for execution 
in this way, you might also consider allowing 
the systemctl command in your sudoers allowed file, 
as this offers not only shutdown / reboot but other job control too.



## Hardware installation

### Serial device

If you use Home Assistant and have access to a console 
or SSH, you can check out which device is being used 

```
# discover serial device
ls -la /dev/serial* 
# or 
ls -la /sys/class/tty/ | grep serial
or 
ls -la /sys/class/tty/*/device/driver
```

If you get permissions errors in the logs, 
it may be because Raspbian defaults to making 
a console available via GPIOs. 

```
# check whether root can use the serial device
sudo echo AT >/dev/ttyXXXX
# a Permission Denied error with sudo indicates the device is in use
```

You can disable this to allow your device integration 
full access to the port:

```
sudo cp /boot/cmdline.txt /boot/cmdline.txt.original
# remove option   console=serial0,115200
sudo editor /boot/cmdline.txt
```

## Thing connections

### Controlling devices without proprietary gateway

Many smart device systems are built around a proprietary gateway device. Examples include Ikea Trådfri and Philips Hue lighting systems. However as these are all simply Zigbee meshes where the gateway provides an API for application-level access, it should be feasible to avoid the gateway.

Candidates:

* ZHA
	* Zigbee Home Automation
	* built in and works pretty well out of the box
	* Supports a variety of hardware
	* https://www.home-assistant.io/components/zha/
* Zigbee2MQTT
	* offloads the device code from HA to MQTT connectors
	* https://github.com/Koenkk/zigbee2mqtt
	* https://github.com/danielwelch/hassio-zigbee2mqtt
* ZiGate
	* This is actually a hardware device https://zigate.fr/
	* https://community.home-assistant.io/t/36820/281
* 

NB: Early versions of some hardware may not be fully compatible, and may require the proprietary gateway to upgrade their firmware. https://community.home-assistant.io/t/52108/158


### Hue Bulb reset

As I could not reset Hue bulbs with an on/off light sequence, 
I set up a separate python venv for huethief

```
#### Set up the venv and software
# install system packages if not already installed
sudo apt install -y git python3-venv

# create the folder and permission it for interactive use
sudo mkdir /srv/huethief
sudo chown pi:pi /srv/huethief

# create the venv, add the software and the python prereqs
python3 -m venv /srv/huethief
cd /srv/huethief
git clone https://github.com/vanviegen/hue-thief
cd /srv/huethief/hue-thief
source /srv/huethief/bin/activate
pip3 install wheel
pip3 install -r requirements.txt


#### run the software
cd /srv/huethief/hue-thief
source /srv/huethief/bin/activate
sudo systemctl stop home-assistant@homeassistant

# power on the devices and immediately run...
python3 hue-thief.py /dev/ttyAMA0

```

## Removing devices

If you have issues with ZHA devices then 
remove them using the Configuration / ZHA pane.
Dropping down the list and choosing the name is 
now simpler than the old method of using 
the service interface (dev-service) and selecting:

`zha.remove  {"ieee_addr": "...."}`


### How to find the ieee address

It is now easier as you can simply 
Look at the object in the Entity Registry,
although the 'Cog' settings menu still tells you 
the last few bytes.


### remove from database

If you still get errors you might try manual removal.
Get the IEEE address from the GUI and then follow this.

**WARNING**: this risks messing up your database, 
especially if you have not already removed the item 
as well as you can via the interface. Be Warned! 
And make sure you hang onto the backup made below.

```
# install sqlite3 if you don't have it yet

# move to the folder containing your zigbee.db, 
# e.g. where your configuration.yaml is
cd path


ieee_addr=00:15:8d:00:02:9a:78:82
sql_db=zigbee.db

# back up the database just in case
sudo cp $sql_db{,.`date +%y%m%d.%H%M%S`}

sudo sqlite3 $sql_db "delete from attributes where ieee=\""$ieee_addr"\""
sudo sqlite3 $sql_db "delete from devices where ieee=\""$ieee_addr"\""
sudo sqlite3 $sql_db "delete from output_clusters where ieee=\""$ieee_addr"\""
sudo sqlite3 $sql_db "delete from clusters where ieee=\""$ieee_addr"\""
sudo sqlite3 $sql_db "delete from endpoints where ieee=\""$ieee_addr"\""
```

## Maintenance

### Config backup

#### Zigbee Device Backup

Once you have configured your Zigbee devices, 
you might consider backing up the database file 
specified in the zha section of configuration.yaml

#### General backup of databases and storage


```
# as main (admin) user:

# You should quiesce your services 
# to maintain db integrity during the copy
sudo service home-assistant@homeassistant stop

cd $HOME
STAMP=`date +%y%m%d-%H%M%S`
mkdir backup.$STAMP
cd backup.$STAMP
mkdir data
cp -p ../hadata/* data/
mkdir storage
sudo cp -p ../haconf/.storage/* storage/
cd ..
sudo service home-assistant@homeassistant start
```

