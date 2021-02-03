Ubuntu has its own local DNS server running. This can conflict with apps like Docker for example. Therfore I stop it and disable it.

`sudo systemctl stop systemd-resolved.service`

`sudo systemctl disable systemd-resolved.service`

`sudo nano /etc/resolv.conf`

and edit the dns server IP to one on the internet (e.g. 1.1.1.1).