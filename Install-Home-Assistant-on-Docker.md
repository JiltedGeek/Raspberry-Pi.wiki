

    docker run --init -d \
      --name homeassistant \
      --restart=unless-stopped \
      -v /etc/localtime:/etc/localtime:ro \
      -v /PATH_TO_YOUR_CONFIG:/config \
      --network=host \
      homeassistant/raspberrypi4:stable

Make sure that PATH_TO_YOUR_CONFIG points to a folder on your Pi. I created /etc/homeassistant for it and pointed the Docker script to that, like: -v /etc/homeassistant:/config \

    docker run --init -d \
      --name homeassistant \
      --restart=unless-stopped \
      -v /etc/localtime:/etc/localtime:ro \
      -v /etc/homeassistant:/config \
      --network=host \
      homeassistant/raspberrypi4:stable

