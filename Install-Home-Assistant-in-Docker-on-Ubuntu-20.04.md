
First make a folder in your homefolder for Home Assistant

    cd ~
    mkdir homeassistant


Now install Home Assistant in Docker

    docker run --init -d \
      --name homeassistant \
      --restart=unless-stopped \
      -v /etc/localtime:/etc/localtime:ro \
      -v ~/homeassistant:/config \
      --network=host \
      homeassistant/home-assistant:stable

Check after the installation is done if Home Assistant is running in Docker

`watch docker ps`

CTRL+C to step out of watch and proceed

Go to your webbrowser and use the IP address of your machine to connect to Home Assistant over TCP port 8123 for me that looks like this.

`http://192.168.50.31:8123`

Now follow the instructions on the screen to further configure Home Assistant.

