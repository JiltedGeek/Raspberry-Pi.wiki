
Use Ubuntu 20.04 on an AMD64 Virtual host. **This does not work on a Raspberry Pi**.

`sudo docker run --privileged -d --restart=unless-stopped -p 80:80 -p 443:443 rancher/rancher`

When this is done, get the container ID with:

`docker ps`

Substitute the <CONTAINER_ID> with the actual container ID, and watch Rancher being installed. 

`sudo docker logs -f <CONTAINER_ID>`

I run a webbrowser next to my terminal window with http://ip-address:8080 to see the website come up when install is done.

