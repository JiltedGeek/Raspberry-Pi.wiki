Mining Monero altcoins on a Pi

**`sudo apt update `**

**`sudo apt full-upgrade  sudo apt-get clean`**

**` sudo reboot now`**

**` sudo apt-get install -y raspbian-nspawn-64`**

**`sudo reboot now`**

**` ds64-shell`**

To return to 32-bit simply type exit. You can toggle between 32-bit and 64-bit with these commands.
Now let’s install XMRig from within your 64-bit shell. First you’ll need to install all the dependencies.  

**`sudo apt-get install git build-essential cmake libuv1-dev libssl-dev libhwloc-dev`**

Once thats finished with hopefully no errors run the following commands:  

**`git clone https://github.com/xmrig/xmrig.git`**

**` cd xmrig`**

**` mkdir build`**

**` cd build`**

**` cmake ..`**

**` make`**
 

The build process can take some time to complete so be patient. After installation the next step is to choose a mining pool and start mining. I choose supportxmr because of their low pool fee but feel free to choose what best works for you.

Minergate mining:

**`./xmrig -o xmr.pool.minergate.com:45700 -u **jiltedgeek@gmail.com**`**

 
Make sure you run this from the build folder. If you aren’t already there then its


**`cd xmrig/build`**


–donate-level can be set to whatever you feel like donating to the pool.  

-o is the URL of your pool.  

-u should be your Monero wallet address.

-p stands for password but since SupportXMR doesnt require a password, this is used to identify your worker so give it a unique name.

Thats all you need to get started mining Monero on your Raspberry Pi.
For other XMRig options use 

**`./xmrig -h`**
