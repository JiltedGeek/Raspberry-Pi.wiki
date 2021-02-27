Building a Kubernetes cluster on Ubuntu 20.04.1 with four **Raspberry Pi 4 8GB** (I tried this with 4 RPI model 3B (non plus), but they do not have enough memory, so don't bother ;) ).
Make sure you create 4 MicroSD cards with Ubuntu Server 20.04.1 LTS and you boot all the Pi's with that.
ssh is enabled by default (if you use the image RaspberryPi.org provides). However it may take 2 minutes before Ubuntu lets you in.

# THE FOLLOWING STEPS WE DO ON ALL NODES

from a terminal ssh into each Pi.

`ssh ubuntu@192.168.1.175 (use your own IP address here)`

login with:

username: **ubuntu**
password: **ubuntu**

And create a new password by following the instructions on screen during first logon
My Pi's are configured like this at the end:

----

pi120-master01   192.168.50.120
pi121-worker01   192.168.50.121
pi122-worker02   192.168.50.122
pi123-worker03   192.168.50.123

----

**Setup your hostnames as follows:**

`sudo nano /etc/hosts`

`sudo nano /etc/hostname`

`sudo nano /boot/firmware/cmdline.txt`

**add the text:**

`cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1 swapaccount=1`

If you get errors regarding memory try this instead:

`cgroup_enable=cpuset cgroup_enable=memory swapaccount=1`

**Continue with these commands:**

`sudo apt update && sudo apt upgrade -y && sudo apt clean && sudo apt autoclean && sudo apt autoremove -y && clear`

**Sit back and relax, this can take a while.**

`sudo adduser pi`

`sudo usermod -aG sudo pi`

`sudo reboot now`

### ssh back into all the Pi's, but now use the userid: **pi**

**Install Docker:**

`sudo curl -sSL get.docker.com | sh`

`sudo usermod -aG docker pi`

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


**Test that Docker is working, by using the these two commands:**

`systemctl status docker`

`docker run hello-world`

**Adding the Kubernetes repository:**

`sudo nano /etc/apt/sources.list.d/kubernetes.list`

Add this into the empty file:

`deb http://apt.kubernetes.io/ kubernetes-xenial main`

Now we will be adding the GPG key to the Pi's:

`curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -`

**Now installing the Kubernetes packages:**

`sudo apt update`

`sudo apt install kubeadm kubectl kubelet -y`

# THE NEXT STEPS WE ONLY DO ON THE MASTER NODE

`sudo kubeadm init --pod-network-cidr=10.244.0.0/16`

This also takes a while before it is finished. 

If you get an error about memory (when using an older Pi for instance) use this instead: 

`sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --ignore-preflight-errors=MEM`

Now you will get output that will include the join command, but do not join nodes just yet. ### Copy the output into a text file on your adminstration machine for later.

It also gave you three other commands to run, namely these:

`mkdir -p $HOME/.kube`

`sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`

`sudo chown $(id -u):$(id -g) $HOME/.kube/config`

Now run this command without sudo

`kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml`

Now check if all the pods come online with this watch command. You can exit out of it by using CTRL+C

`watch kubectl get pods --all-namespaces`

CTRL+C to get out of watch again

Now add all the nodes with the command that was provided earlier (that you copied and pasted to a seperate location)

The command looks something like this (with a huge hash number at the end). Add sudo to run as root.

`sudo kubeadm join 192.168.50.120:6443 --token 9soqrf.7r20ki7ewzwhawb8 \
    --discovery-token-ca-cert-hash sha256:`

From the master you can watch the nodes come to life by using this command (CTRL+C to get out again)

`watch kubectl get nodes`

Your Cluster is up and running (if everything went okay of course).


