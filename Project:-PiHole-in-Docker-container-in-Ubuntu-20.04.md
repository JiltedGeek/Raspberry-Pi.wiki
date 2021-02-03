
Make sure you run Ubuntu and the latest version of Docker.

Now first disable the local DNS server on Ubuntu. Yes, it has its own DNS server we have to get rid off first.

Ubuntu has its own local DNS server running. This can conflict with apps like Docker for example. Therfore I stop it and disable it.

`sudo systemctl stop systemd-resolved.service`

`sudo systemctl disable systemd-resolved.service`

`sudo nano /etc/resolv.conf`

and edit the dns server IP to one on the internet (e.g. 1.1.1.1 HasFlare or Googles 8.8.8.8).

Now let's get the PiHole Docker bash script in place.

sudo nano pihole_run.sh

and copy/paste this in the empty document.


***

#!/bin/bash

# https://github.com/pi-hole/docker-pi-hole/blob/master/README.md

PIHOLE_BASE="${PIHOLE_BASE:-$(pwd)}"
[[ -d "$PIHOLE_BASE" ]] || mkdir -p "$PIHOLE_BASE" || { echo "Couldn't create storage directory: $PIHOLE_BASE"; exit 1; }

# Note: ServerIP should be replaced with your external ip.
docker run -d \
    --name pihole \
    -p 53:53/tcp -p 53:53/udp \
    -p 80:80 \
    -p 443:443 \
    -e TZ="America/Chicago" \
    -v "${PIHOLE_BASE}/etc-pihole/:/etc/pihole/" \
    -v "${PIHOLE_BASE}/etc-dnsmasq.d/:/etc/dnsmasq.d/" \
    --dns=127.0.0.1 --dns=1.1.1.1 \
    --restart=unless-stopped \
    --hostname pi.hole \
    -e VIRTUAL_HOST="pi.hole" \
    -e PROXY_LOCATION="pi.hole" \
    -e ServerIP="127.0.0.1" \
    pihole/pihole:latest

printf 'Starting up pihole container '
for i in $(seq 1 20); do
    if [ "$(docker inspect -f "{{.State.Health.Status}}" pihole)" == "healthy" ] ; then
        printf ' OK'
        echo -e "\n$(docker logs pihole 2> /dev/null | grep 'password:') for your pi-hole: https://${IP}/admin/"
        exit 0
    else
        sleep 3
        printf '.'
    fi

    if [ $i -eq 20 ] ; then
        echo -e "\nTimed out waiting for Pi-hole start, consult your container logs for more info (\`docker logs pihole\`)"
        exit 1
    fi
done;

***

Now put your External IP address instead of the 127.0.0.1 Addres in the line that says: _**-e ServerIP="127.0.0.1" \**_

Also insert the right time zone information at line: **-e TZ="Europe/Amsterdam"**. If you don't know the correct spelling use these commands and copy/paste it.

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

