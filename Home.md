Welcome to the node-omxplayer-sync wiki!

[here](https://drive.google.com/open?id=1iFb-vpNz6RJLLsBUSQYDPE4gyzqxrf8k) is an image of a working(...) multi-video raspberry pi image

## to use
write it to an sdcard using [etcher](https://www.raspberrypi.org/documentation/installation/installing-images/)

a few notes about the image

- image size is ~2G but will expand itself on first boot to fill the entire SD card size. 
- the default `pi\raspberry` user/password combo, but there is also an ssh key in ~/.ssh/authorized_keys. 
- it is recommended to disable the clear_text password and use that one. 
- change the hostname after you deploy the image on a fresh raspi. it is not necessary. 

on initial run it will play the test **video.mp4** included.  
change that to your own video file. use any ftp software that supports **sftp** (filezilla, winscp, etc.)

to monitor the service [find one of your raspberry nodes](https://learn.pimoroni.com/tutorial/raspberry-pi/finding-your-raspberry-pi) on the network and open it in a browser. for example http://192.168.1.49:8080



