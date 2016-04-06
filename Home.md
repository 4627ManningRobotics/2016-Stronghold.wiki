Steps taken to build rPi2 vision image.

Reference URLs:

* [Download Raspbian](https://downloads.raspberrypi.org/raspbian_latest)
* [GRIP on an rPi2](https://github.com/WPIRoboticsProjects/GRIP/wiki/Running-GRIP-on-a-Raspberry-Pi-2)


***

* Download Raspbian
* on a linux machine, blow it onto a microSD:
    <pre> sudo dd if=2015-11-21-raspbian-jessie.img of=/dev/sdc bs=1M </pre>
* After the light stops blinking, move it to the rpi and power up.
    <pre>ssh pi@raspberrypi.local</pre>

* Run configurator:
    <pre>sudo raspi-config </pre>

    * Expand Filesystem
    * Change User Password
    * Boot Options
        * Console, Autologin
    * Advanced Options
        * Serial
            * Yes
        * Hostname
            <pre>pi4627</pre>
* Create vision/grip dir.
    <pre>mkdir -p ~/vision/grip</pre>

* Install a bunch of packages:
    <pre> sudo apt-get update && sudo apt-get -y install oracle-java8-jdk git cmake libjpeg8-dev</pre>

* Install mjpg-streamer
    <pre> 
    cd ~/vision
    git clone https://github.com/jacksonliam/mjpg-streamer.git
    cd mjpg-streamer/mjpg-streamer-experimental
    make clean all
    sudo make install
    </pre>

* edit ~/.bashrc
    * add:
        <pre>LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH</pre>

* Install some external dependencies.  Need to do this from your host computer due to dropbox idiocy.
    * https://www.dropbox.com/s/2potc32v07pmki8/libntcore.so?dl=0
    * https://www.dropbox.com/s/k0r8lf501kyqh3g/libstdc%2B%2B.so.6?dl=0
    * scp them to the raspberrypi and put them in ~/Downloads.
        <pre>scp libntcore.so libstdc++.so.6 pi@pi4627.local:Downloads/</pre>

    <pre>mv ~/Downloads/lib* ~/vision/grip/</pre>

***

This is where the funkiness begins.

The [wiki page](https://github.com/WPIRoboticsProjects/GRIP/wiki/Running-GRIP-on-a-Raspberry-Pi-2) instructs you to download a custom build of GRIP named core-1.2.0-5-g3a658db-all.jar.  Unfortunately, this file is uploaded from the host computer when you Deploy from within GRIP.  If the host computer is running Grip v1.2.0 or some other release, then you can't follow the directions.  So you need to get creative.

* Install GRIP on your host computer, deploy a normal GRIP to rPi  by following the instructions on the above wiki page but without installing core-1.2.0-5-g3a658db-all.jar into your host's GRIP directory.
    * Username: pi
    * Password: <whatever you set it to>
    * Address: pi4627.local
    * Deploy Directory: /home/pi/vision/grip
    * Java Home: /usr
* Now you should have a 'deployed' grip:
    <pre>
    -rwxr-xr-x 1 pi pi      420 Feb  7 14:13 grip
    -rw-r--r-- 1 pi pi 36375002 Feb  7 00:44 grip.jar
    -rw-r----- 1 pi pi   610024 Feb  7 13:19 libntcore.so
    -rw-r----- 1 pi pi  1035856 Feb  7 13:19 libstdc++.so.6
    -rw-r--r-- 1 pi pi     4006 Feb  7 14:22 project.grip
    </pre>

* Now you need to scp core-1.2.0-5-g3a658db-all.jar from per the above Wiki page into pi4627.local:vision/grip/
* Next you mv the deployed grip.jar out of the way and link the rPi specific one into place.
    <pre>
    cd vision/grip
    mv grip.jar grip.jar.bak
    cp core-1.2.0-5-g3a658db-all.jar grip.jar
    </pre>
* It should now look like this:
    <pre>
    -rw-r--r-- 1 pi pi 57445283 Feb  7 14:15 core-1.2.0-5-g3a658db-all.jar
    -rwxr-xr-x 1 pi pi      420 Feb  7 14:13 grip
    -rw-r--r-- 1 pi pi 57445283 Feb  7 00:44 grip.jar
    -rw-r----- 1 pi pi   610024 Feb  7 13:19 libntcore.so
    -rw-r----- 1 pi pi  1035856 Feb  7 13:19 libstdc++.so.6
    -rw-r--r-- 1 pi pi     4006 Feb  7 14:22 project.grip
    </pre>

* Next we need to copy our project file from our host computer into pi4627.local:vision/grip/project.grip
    <pre>
    scp myawesomeproject.grip pi@pi4627.local:vision/grip/project.grip
    </pre>

* lets build a startup script to launch it all:
````bash
#!/bin/sh
# Kill everything.
killall -q java
killall -q mjpg_streamer
sudo rm -f /root/GRIP.log*
sleep 2
# In case someone accidentally hits the 'deploy' button.
cd /home/pi/vision/grip
cp /home/pi/vision/grip/core-1.2.0-5-g3a658db-all.jar /home/pi/vision/grip/grip.jar
#
if [ -e /dev/video0 ];
then
        env LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH mjpg_streamer -o "output_http.so -w /usr/local/www -p 1180" -i "input_uvc.so -f 15 -r 320x200 -y -n" &
fi
env LD_LIBRARY_PATH=/home/pi/vision/grip:$LD_LIBRARY_PATH java -jar /home/pi/vision/grip/grip.jar /home/pi/vision/grip/project.grip &
^D
````
* make it executable:
    <pre>chmod 755 /home/pi/vision/start_everything.sh</pre>

* add the following to /etc/rc.local, just before the "exit 0" at the bottom:
    <pre>/home/pi/vision/start_everything.sh &</pre>

  That will start GRIP at boot.  Seems to take 32 seconds from power-on before contours are published in the network tables.

***

If you got this far, it should be functional.   Don't use the "Deploy" button within GRIP because you will clobber the custom rPi2 version.  You need to manually upload your new project file from your desktop to the rPi2:
<pre> scp myawesomeproject.grip pi@pi4627.local:vision/grip/project.grip </pre>
and restart grip:
<pre> ssh pi@pi4627.local vision/start_everything.sh</pre>


