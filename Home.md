Welcome to the node-omxplayer-sync wiki!

#### releases
[release v1](https://drive.google.com/open?id=1iFb-vpNz6RJLLsBUSQYDPE4gyzqxrf8k)
- has all dependencies already installed. saves you an hour of compiling and d/l stuff.  
- it is based on [2018-11 raspbian stretch lite](http://downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2018-11-15/2018-11-13-raspbian-stretch-lite.zip)  
- see the project [setup](https://github.com/anonette/node-omxplayer-sync/blob/master/README.md#setup) for what is on it. 

#### deploy
 * write the provided image to an sdcard using [etcher](https://www.raspberrypi.org/documentation/installation/installing-images/) 
 * insert to your raspberry
   * it will take a few minutes for it to boot on first. 
   * image size is ~2G but will expand itself on first boot to fill the entire SD card size. 
 * to login use `pi/raspberry` user/password combo.  
   - `ssh pi@192.168.1.49` will get you in
   - there is also a project ssh key in ~/.ssh/authorized_keys. contact [me](yair99@gmail.com) for that one. then you can use `ssh pi@192.168.1.49 -i .ssh/anonette`, then you should [disable](https://www.raspberrypi.org/documentation/configuration/security.md) clear text password.

#### run
the nodes are configured to auto-run on boot.  
out of the box it will play the test **video.mp4** included on all connected nodes.  
change it to your own video file. see the project [recommended compression guidelines](https://github.com/anonette/node-omxplayer-sync#video-format).  
use any ftp software that supports **sftp** (cyberduck, filezilla, winscp)

#### monitor
[find one of your raspberry nodes](https://learn.pimoroni.com/tutorial/raspberry-pi/finding-your-raspberry-pi) on the network and open it in a browser. for example http://192.168.1.49:8080



