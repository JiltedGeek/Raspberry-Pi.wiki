Building a Kubernetes cluster on Ubuntu 20.04 with four Raspberry Pi 4 8GB.

Make sure you create 4 MicroSD cards with Ubuntu Server 20.04.1 LTS and you boot all the Pi's with that.

ssh is enabled by default (if you use the image RaspberryPi.org provides). However it may take 2 minutes before Ubuntu lets you in.

from a terminal ssh into each Pi.

`ssh ubuntu@192.168.1.175 (use your own IP address here)`

login with:

username: **ubuntu**
password: **ubuntu**

And create a new password by following the instructions on screen during first logon

My Pi's are configured like this at the end:

_pi-master     192.168.1.175_

_pi worker01   192.168.1.176_

_pi-worker02   192.168.1.177_

_pi-worker03   192.168.1.178_



`sudo nano /etc/hosts`

`sudo nano /etc/hostname`

`sudo reboot now`

`sudo nano /boot/firmware/cmdline.txt`

add the text: 
`cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1 swapaccount=1`

`sudo apt update && sudo apt dist-upgrade`

`sudo reboot`

sudo adduser pi

usermod -aG sudo pi

Install Docker

curl -sSL get.docker.com | sh

sudo usermod -aG docker pi

