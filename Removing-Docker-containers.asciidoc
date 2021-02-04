Use this command

`sudo docker ps`

to show all docker containers, in this case you see one for PiHole with container ID: c81703aeb242
----
CONTAINER ID        IMAGE                  COMMAND             CREATED             STATUS                  PORTS                                                                                                  NAMES
c81703aeb242        pihole/pihole:latest   "/s6-init"          25 hours ago        Up 25 hours (healthy)   0.0.0.0:53->53/udp, 0.0.0.0:53->53/tcp, 0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp, 0.0.0.0:67->67/udp   pihole
----

Use the container ID in the command to stop it first

`sudo docker container stop c81703aeb242`

And then remove it with this command

`sudo docker container rm c81703aeb242`
