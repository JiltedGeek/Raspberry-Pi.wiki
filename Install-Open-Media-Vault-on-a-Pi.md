First install Raspberry Pi OS Lite. Than give the following commands in this order.

```
sudo apt update && apt upgrade -y
```

```
wget -O - https://raw.githubusercontent.com/OpenMediaVault-Plugin-Developers/installScript/master/preinstall | sudo bash
```

```
sudo reboot now
```

```
wget -O - https://raw.githubusercontent.com/OpenMediaVault-Plugin-Developers/installScript/master/install | sudo bash
```

To get the IP address of your Pi read the resulta fro this command: You will need the IP to connect via a webbrowser after the next reboot.

```
sudo hostname -i
```

Write down the IP of you Pi.

```
sudo reboot now
```

In a webbrowser type:

```
http://<ip-of-your-Pi-you-got-in-the-previous-command-hostname-I>
```

```
_Default username:_ **admin** _password:_ **openmediavault**
```

