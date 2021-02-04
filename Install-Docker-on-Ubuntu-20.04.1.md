
`sudo curl -sSL get.docker.com | sh`

To put my user account called pi in the docker group I do the following:

`sudo usermod -aG docker pi`

`sudo gpasswd -a pi docker`

`getent group docker`

Which will give you this back `docker:x:119:pi` showing that the user **pi** is in the docker group now.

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

ssh back into all the Pi's, but now use the userid: pi

**Test that Docker is working, by using the these two commands:**

`sudo systemctl status docker`

`docker info`

`docker ps`
