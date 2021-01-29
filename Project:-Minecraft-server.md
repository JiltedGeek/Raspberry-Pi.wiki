**`sudo mkdir /home/minecraft`**

**`cd /home/minecraft`**

**`sudo wget https://hub.spigotmc.org/jenkins/job/BuildTools/lastSuccessfulBuild/artifact/target/BuildTools.jar`**

**`sudo apt update`**

**`sudo apt install default-jdk`**

**`sudo java -jar BuildTools.jar`**


**`sudo java -Xms512M -Xmx1008M -jar /home/minecraft/spigot-1.16.3.jar nogui`**

**`sudo nano eula.txt`**

**`sudo java -Xms512M -Xmx1008M -jar /home/minecraft/spigot-1.16.3.jar nogui`**


**`sudo nano /home/minecraft/server.properties`**

**`view-distance=5`**

**`max-players=4`**

**`pvp = false`**



**`cd /home/minecraft/plugins`**

**`sudo wget -O NoSpawnChunks.jar http://ci.dmulloy2.net/job/NoSpawnChunks/`**


**`sudo nano /home/startminecraft.sh`**

**`#!/bin/bash`**

**`cd /home/minecraft`**

**`sudo java -Xms512M -Xmx1008M -jar /home/minecraft/spigot-1.16.3.jar nogui &`**


**`sudo chmod +x home/startminecraft.sh`**

**`./startminecraft.sh`**

**`sudo nano /etc/rc.local`**

**`bash /home/minecraft-start.sh`**
