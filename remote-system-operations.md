## Remote system operations

To permit this server to remotely operate other systems, for example rebooting or shutting them down, 
you first of all need to be in the context of the 
service that will make the remote calls, e.g.

If you have any scripts that require privilege on remote device, 
such as reboot or shutdown, then you will need to 
set up the user and privileges on each device. 
The examples below use the username **sysmain** 
but you should choose your own for security

The solution for implementing this was inspired by 
https://www.youtube.com/watch?v=Ai7fqCWK41w

NB: There are simpler ways to set this up, 
but SSH weaknesses like Pivoting are **real threats to security**.
For more on SSH Hardening skim through the somewhat detailed 
https://csrc.nist.gov/publications/detail/nistir/7966/final

We use the Forced Command with Authorised Keys, 
so if a key is stolen it can only be used to execute that command. 
It simply means we need one key for reboot and another for shutdown.

### User context

The instructions below assume that you are in the 
user context that will be used to initiate the remote calls. 
In other words you are in the home folder of the 

All file locations are relative to that using .

```
LOCAL_SERVICE_USER=myserviceuser

# either become the user
sudo -u $LOCAL_SERVICE_USER -H -s

# or move into their folder
pushd /home/$LOCAL_SERVICE_USER
```


```
ssh-keygen -t rsa -N '' -f ./.ssh/sysmain_reboot_key
ssh-keygen -t rsa -N '' -f ./.ssh/sysmain_poweroff_key

# This is the server and any CURRENT username you use to log on manually
REMOTE_SERVER=username@remote.example.com

# set up a socket to hold open the connection for multiple commands
SSH_SOCKET=./.ssh/$REMOTE_SERVER
echo "We are about to open an SSH socket in the user context 
This means no certs are yet in place, so you may need to:
  a) say 'yes' to add to known hosts
  b) enter the password for $REMOTE_SERVER"
# credit https://stackoverflow.com/a/51792596
ssh -M -f -N -o ControlPath=$SSH_SOCKET $REMOTE_SERVER

# don't use ssh-copy-id as that copies to the current user 
# who is logging on, not the new user we are about to create
# for now just push the public key to tmp

scp -o ControlPath=$SSH_SOCKET ./.ssh/sysmain_reboot_key.pub $REMOTE_SERVER:/tmp/
scp -o ControlPath=$SSH_SOCKET ./.ssh/sysmain_poweroff_key.pub $REMOTE_SERVER:/tmp/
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



# EITHER Exit the HA user context
exit

# OR the folder
popd
```

## Example usage

```
ssh -i /home/$USER/.ssh/sysmain_reboot_key sysmain@my_server
```

## Footnotes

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


