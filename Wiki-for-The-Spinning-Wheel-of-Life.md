#2 Feb 2017 [memory leakage]
- although the clearchache is set regularly as a cron job, but still memory decreases quite rapidly.
- trying out the memory split at pi, see: http://www.htpcguides.com/headless-raspberry-pi-ram-memory-tweak/
- change from 64 to 32 for GPU

#25 Jan 2017 [Brand new setup]
- Browser 3.82 on Pi 3 Model B + Processing 3.2.3
1. Setting the Pi
>> date (because it doesn't allow processing installation - certificate problem) >>
`pi@raspberrypi ~ $ sudo date 0413144913` <br>
`Sat Apr 13 14:49:00 UTC 2013`
<br> That long number has the following format: MMDDhhmmYY – month month, day day, hour hour, minute minute and year year.
2. Download processing: 
`curl https://processing.org/download/install-arm.sh | sudo sh` <br>
to run processing: `sudo processing` <br>
> Add Carnivore library under processing / add library / select Carnivore / install   <br>
> Clone the Spinning Wheel of File folder, need some adjustment: <br>
>>  replace the self ip, use the command `ifconfig` <br>
>> try to run with a youtube playlist at the background <br>
>> adjust the frameRate and speed accordingly (subject to the internet speed as well to get the balance between the running visual and video playback) <br>
>> Increase memory in Processing > Preference
3. Terminal setting
<br> > force audio via 3.5 audio jack `sudo raspi-config`
<br> > In the terminal:  Setting the MTU value helps in changing the no of packet delivery 
`sudo ifconfig eth0 mtu 1200` 
<br> > set no blank screen through `sudo nano xxx` [ref1](http://3.bp.blogspot.com/-R8-SAfnb7j0/VC-QPEM9mqI/AAAAAAAAB5U/kZVF81zk6mU/s1600/Screen%2BShot%2B2014-10-04%2Bat%2B08.14.02.png) [ref2] (http://4.bp.blogspot.com/-wFgVwBc3NdQ/VC-QgsyqHPI/AAAAAAAAB5c/ESV30RscVRE/s1600/Screen%2BShot%2B2014-10-04%2Bat%2B08.15.16.png)
4. Setting browser
<br> > In the browser, go to perference, ucheck allow popup and advertisement then to privacy > never accept cookies
<br> > increase the memory via browser's preference (around 300 MB)
5.Setting up cron job to clear memory and cache
<br> > create a clearcache script at the home directory `sudo nano clearcache.sh`
<br> > write this on the file 
`#!/bin/sh
sync && echo 3 | sudo tee /proc/sys/vm/drop_caches
 `
<br> > set the permission right `sudo chmod 755 clearcache.sh`
<br> > to set a schedule cron job, go to Terminal  (need to have sudo infront because the command requires root permission)
`sudo crontab -e`
<br> > add the cron job, below is for every two mins run the clearcache.sh and then output the log
`*/5 * * * * /home/clearcache.sh >> /home/cache.log 2>&1`  (adjust from 2-5 min interval to get the optimal)
<br> > check if the cron job is available
`sudo crontab -l`
<br> > check the log file to see if it has been run and scheduled
<br> > to monitor the memory and cache, type `watch -n 1 free -m`
6. Problems >> need to fix in future
> need to check for live music. currently the browser doesn't support html5 video but apparently is getting the live data (but no video and audio)
7. Setup bluetooth mouse and device 
> 'bluetoothctl' command for connecting device, ref: http://lifehacker.com/everything-you-need-to-set-up-bluetooth-on-the-raspberr-1768482065
> add this line for auto connect devices, 'sudo nano /etc/rc.local' then 'hciconfig hci0 piscan'

#10 Dec 2016 [Major bug fix]
- Fix the missing ellipse issue, it was the misuse of variable counter in calulating the radius. 
- Minor fix on class name from particle system to packet system. It helps for my thinking logic
- Tried different network conditions e.g home broadband / 4G Lite (mobile). It behaves very differently. It also seems that few parameters need to tune as per the network conidtion to achieve the visual balance
mobile: (Download Speed: 17939 kbps (2242.4 KB/sec transfer rate))
home broadband: (Download Speed: 13163 kbps (1645.4 KB/sec transfer rate))
- [important discovery] Setting the MTU value helps in changing the no of packet delivery (command: sudo ifconfig eth0 mtu 1200 up)
- The video loop issue is unstable, sometimes it can run continuously for couple hours but sometimes it stops
- Settings in relation to cache / speed/ network packet
1/ for clear cache and buffer (need to set up a conj job): sync && echo 3 | sudo tee /proc/sys/vm/drop_caches
2/ swap memory (need to set up a conj job): swapoff -a && swapon -a
3/ Simlar to item 1: sudo /sbin/sysctl vm.drop_caches=3
4/ Setting MTU value (need to test between 1200-1300): sudo ifconfig wlan0 mtu xxxx up
- cron job detail: http://geeksterminal.com/clear-cache-memory-cronjob-linux/698/ => [every 5 mins] */5****  /root/clearcache.sh
->> stop running cron job: http://superuser.com/questions/232144/how-to-stop-a-currently-running-cron-job

#8 Dec 2016 [Fixing code]
- change to check receiver IP than sender IP (assume only proceed for those packet send from others to local)
- clean up code 
- swap back to 2D canvas  
- to solve the loop issue of youtube, try this: https://www.youtube.com/embed?listType=playlist&list=PLk6nqLYChSfG7N0kUWyKq_zraDMrWCDun&loop=1&autoplay=1

#5 Dec 2016 [Worked with other mini screen]
- The pi works well with the new Kuman 7" screen: https://www.amazon.co.uk/dp/B01F3K57XG/ref=cfb_at_prodpg
- seems fix the spinning issue. The visual is highly distorted by the frameRate. Seemingly, it can't be set lower than 10.
- disable screen blank:sudo nano xxxxxxx then Re start the file or just reboot >> http://generativeaesthetics.blogspot.dk/search?updated-min=2014-01-01T00:00:00-08:00&updated-max=2015-01-01T00:00:00-08:00&max-results=50
- recapped few things to fix
>> block youtube ad > update Epiphany > disable ad (preference) > monitor
>> adjust the speed of spinning > ongoing
>> Youtube Ips 
>> fix the spinning ellipes (or rethink the design)
>> laser cut for mounting
>> tried loop playlist: http://ia800202.us.archive.org/10/items/YoutubePlaylistLooper/youtube_playlist_looper.html

#22 Sep 2016 [Worked with mini screen]  
- The pi works quite well with the 7" screen: https://learn.adafruit.com/adafruit-5-800x480-tft-hdmi-monitor-touchscreen-backpack/overview
- minor config is need to be done for 800x480 (both processing program and Pi config.txt), see: https://learn.adafruit.com/adafruit-5-800x480-tft-hdmi-monitor-touchscreen-backpack/raspberry-pi-config
>> Youtube can't auto play and stop, suspecting it is the ad problem. 

#20 Sep 2016 [Worked with 3.5 audio jack external speaker]
- type "sudo raspi-config" to force from HDMI to 3.5 audio jack
- check out screen 7": http://www.waveshare.com/product/7inch-hdmi-lcd-b.htm
- other source for forcing awake and web browser: https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=150080

#19 Sep 2016 [Tried Pi 3 Model B > things work on Processing 3.2.1]
>> work out much better than Pi 2, but still a bit unstable that needs to fix (in terms of the program, load test, visual part)
steps: 
- for AU internet, just use FB login with AU-Guest
- For new pi installation- do the update first https://www.raspberrypi.org/documentation/raspbian/updating.md
- Download processing (as I have experienced SSL certificate problem and can't use the function curl or curl -k, I download it via processing.org site. seee: https://www.youtube.com/watch?v=LShej4l2rjM)
- to run processing, go to the directory (terminal) and type: sudo ./processing  (if error encountered, need to uninstall package by typing: sudo aptitude remove libgles2-mesa)
- In processing, add library > select Carnivore
- playlist web page: http://bit.ly/1ppETHQ
- Download The Spinning-Wheel-of-Life 
>> think of a pi screen for installation

#28 Apr 2016 [Tried ad blocking in Youtube successfully]
- Firefox addon: https://addons.mozilla.org/en-US/firefox/addon/youtube-enhancer-plus/
- remove interrupted video ad between videos in a playlist
- Every time installing the work, it always need to adjust framerate + alpha value due to different network connections and computer architecture.
>> next action [software]: clear outstanding/queued packets at a certain time

#27 Apr 2016 [Working on Pi - Model B+ technically]
- With the latest Carnivore for ARM, it supports PI now: https://github.com/RSG/Carnivore. Thx to RSG and Gottfried!
- make sure it is root access (sudo processing or sudo ./processing > to run processing as root)
* I also did a tcpdump update in Pi (get update and tcpdump) http://www.ronnutter.com/raspberry-pi-intro-to-tcpdump/
> other fixes are required: the visual throbber seems a bit distored in PI interface
>> next action [hardware]: Get the Pi 3 with better CPU power and test again. -> DONE 

#25 Apr 2016 [doesn't work with Pi because it is not 64-bit- library is not supported] 
- Install processing in Raspberry Pi Model B+ (https://www.raspberrypi.org/blog/now-available-for-download-processing/)
- In processing, add library > select Carnivore
