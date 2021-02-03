
Make sure you run Ubuntu and the latest version of Docker.

Now first disable the local DNS server on Ubuntu. Yes, it has its own DNS server we have to get rid off first.

Ubuntu has its own local DNS server running. This can conflict with apps like Docker for example. Therfore I stop it and disable it.

`sudo systemctl stop systemd-resolved.service`

`sudo systemctl disable systemd-resolved.service`

`sudo nano /etc/resolv.conf`

and edit the dns server IP to one on the internet (e.g. 1.1.1.1 HasFlare or Googles 8.8.8.8).

Let's pull the latest docker files for pihole

`docker pull pihole/pihole`

Now let's get the yaml file for docker-compose in place.

`sudo nano docker-compose.yml`

and copy/paste this in the empty document.


***

version: "3"

# More info at https://github.com/pi-hole/docker-pi-hole/ and https://docs.pi-hole.net/
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "67:67/udp"
      - "80:80/tcp"
      - "443:443/tcp"
    environment:
      TZ: 'Europe/Amsterdam'
      WEBPASSWORD: 'your password here'
    # Volumes store your data between container upgrades
    volumes:
      - './etc-pihole/:/etc/pihole/'
      - './etc-dnsmasq.d/:/etc/dnsmasq.d/'
    # Recommended but not required (DHCP needs NET_ADMIN)
    #   https://github.com/pi-hole/docker-pi-hole#note-on-capabilities
    cap_add:
      - NET_ADMIN
    restart: unless-stopped

***

Insert the right time zone information at line: **-e TZ="Europe/Amsterdam"**. If you don't know the correct spelling use these commands and copy/paste it.

`sudo dpkg-reconfigure tzdata`

Follow the steps shown on the screen.

`timedatectl`

Which gives you something like this, and you copy the text after Time zone: (without the (CET, stuff).

_Local time: Wed 2021-02-03 18:01:32 CET_
_Universal time: Wed 2021-02-03 17:01:32 UTC_
_RTC time: n/a_
_Time zone: **Europe/Amsterdam** (CET, +0100)_
_System clock synchronized: yes_
_NTP service: active_
_RTC in local TZ: no_ 

Now let us use the yaml file with docker compose

`sudo docker-compose up --detach`

And the command should give you: Starting pihole ... done

Now browse to the url of your Pi in a webbrowser and you should the see PiHole website. Go to the http://ip address/admin and login with the password you put on the yaml file.

Change your clients to use the Pi ip address for their DNS server and they will work with PiHole from there on out.


