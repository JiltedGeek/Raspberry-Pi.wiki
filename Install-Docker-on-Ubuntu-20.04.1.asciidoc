
`sudo apt  install docker.io`

To put my user account called **pi** in the **docker** group I do the following:

`sudo usermod -aG docker pi`

To make it active log off and log on again. Now the account will have the group attached.

To check that docker command works (without sudo) type:

`docker version`

Test that Docker is working, by using the these two commands:

`sudo systemctl status docker`


Docker-compose install is like this

`sudo apt-get install -y python3 python3-pip`

`sudo pip3 -v install docker-compose`



***

`sudo nano /etc/docker/daemon.json`
----

{
   "exec-opts": ["native.cgroupdriver=systemd"],
   "log-driver": "json-file",
   "log-opts": {
     "max-size": "100m"
   },
   "storage-driver": "overlay2"
 }

----
`sudo nano /etc/sysctl.conf`

remove the # from line to unmark it: #net.ipv4.ip_forward=1

`sudo reboot now`



