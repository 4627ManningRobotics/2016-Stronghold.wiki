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
    <pre> sudo apt-get update && sudo apt-get -y install oracle-java8-jdk git cmake ligjpeg8-dev</pre>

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
