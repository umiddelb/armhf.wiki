# Synopsis
This tutorial describes useful things if you want to set up and run Docker on your RaspberryPi from scratch.
If you prefer a ready to use image you may want to read [this article](http://blog.hypriot.com/post/brand-new-getting-started-guide/) and take the image provided by the [Hypriot team](http://blog.hypriot.com/). As always some people feel better if they can do the set up by themselves and don't need to trust other people's images. If you belong to this particular group you may want to continue reading.
 
# 0 Before you start
You will need a Raspberry Pi running Raspbian. I've taken the [stand alone image](https://www.raspberrypi.org/downloads/) (and not NOOBS), since I wanted to use the Raspberry Pi headless.

# 1 Make a raspbian server from a default raspbian image
The official Raspbian comes with a lot of packages pre-installed, many of them don't make sense if you want to run the Raspberry Pi as a server (e.g. without a display attached). So I've decided to delete packages I'm not going to miss very much (thanks to [cnxsoft](http://www.cnx-software.com/2012/07/31/84-mb-minimal-raspbian-armhf-image-for-raspberry-pi/)).    
```
sudo apt-get -y remove `sudo dpkg --get-selections | grep -v "deinstall" | grep x11 | sed s/install//`
sudo apt-get -y remove `sudo dpkg --get-selections | grep -v "deinstall" | grep python | sed s/install//`
sudo apt-get -y remove `sudo dpkg --get-selections | grep -v "deinstall" | grep sound | sed s/install//`
sudo apt-get -y remove `sudo dpkg --get-selections | grep -v "deinstall" | grep gnome | sed s/install//`
sudo apt-get -y remove `sudo dpkg --get-selections | grep -v "deinstall" | grep lxde | sed s/install//`
sudo apt-get -y remove `sudo dpkg --get-selections | grep -v "deinstall" | grep gtk | sed s/install//`
sudo apt-get -y remove `sudo dpkg --get-selections | grep -v "deinstall" | grep desktop | sed s/install//`
sudo apt-get -y remove `sudo dpkg --get-selections | grep -v "deinstall" | grep gstreamer | sed s/install//`
sudo apt-get -y remove `sudo dpkg --get-selections | grep -v "deinstall" | grep avahi | sed s/install//`
sudo apt-get -y remove `sudo dpkg --get-selections | grep -v "deinstall" | grep dbus | sed s/install//`
sudo apt-get -y remove `sudo dpkg --get-selections | grep -v "deinstall" | grep freetype | sed s/install//`
sudo apt-get -y autoremove
sudo apt-get clean
```
# 2 Compile your docker enabled kernel
A kernel built from the [latest sources](https://github.com/raspberrypi/linux) will support Docker now! It takes some time until this (or a newer) kernel will be part of the [standard Raspbian image](http://downloads.raspberrypi.org/raspbian_latest). 

```
$ git clone --depth=1 https://github.com/raspberrypi/linux.git
$ sudo apt-get install bc
$ cd linux
$ export KERNEL=kernel
$ make bcmrpi_defconfig
$ make zImage modules dtbs
$ sudo make modules_install
$ sudo cp arch/arm/boot/dts/*.dtb /boot/
$ sudo cp arch/arm/boot/dts/overlays/*.dtb* /boot/overlays/
$ sudo scripts/mkknlimg arch/arm/boot/zImage /boot/$KERNEL.img
```

# 3 Build the Docker installation package (optional)
The [Hypriot team](http://blog.hypriot.com/) has made a great job, automating the process of building a [raspbian wheezy package](https://github.com/hypriot/rpi-docker-builder) for Docker, with Docker on ARM. Any docker enabled ARMv7 device will work as well. If you don't have any, you may take a look at [Scaleway](https://www.scaleway.com/), they offer AWS like services based on ARMv7:
```
git clone https://github.com/hypriot/rpi-docker-builder.git
sed -i 's/1.7.0-rc2/1.6.0/' run-builder.sh
sudo sh build.sh
sudo sh run-builder.sh
```
You will find the docker install package in ./dist/docker-hypriot_1.6.0-1_armhf.deb .

# 4 Install the docker installation package on your Raspberry Pi

The Hypriot team offers the [installation package for download](http://blog.hypriot.com/downloads/) now, you don't need to create the installation package by yourself. 

```
$ curl -sSL http://downloads.hypriot.com/docker-hypriot_1.7.0-1_armhf.deb >/tmp/docker-hypriot_1.7.0-1_armhf.deb
$ sudo dpkg -i /tmp/docker-hypriot_1.7.0-1_armhf.deb
$ rm -f /tmp/docker-hypriot_1.7.0-1_armhf.deb
$ sudo sh -c 'usermod -aG docker $SUDO_USER'
```
See if it works:
```
$ sudo docker info
Containers: 9
Images: 4
Storage Driver: overlay
 Backing Filesystem: extfs
Execution Driver: native-0.2
Logging Driver: json-file
Kernel Version: 3.18.14+
Operating System: Raspbian GNU/Linux 7 (wheezy)
CPUs: 1
Total Memory: 483 MiB
Name: pi
ID: XG4B:O3AF:S25J:OPFV:TGV6:5M6Y:AGBT:R25F:DQ3X:WV2I:IKRW:TD7V
Debug mode (server): true
File Descriptors: 9
Goroutines: 14
System Time: 2015-06-19T13:44:39.938615787+02:00
EventsListeners: 0
Init SHA1: 18a9995bdcb962bd58a93d4dc893f85a62f5790f
Init Path: /usr/lib/docker/dockerinit
Docker Root Dir: /var/lib/docker
WARNING: No memory limit support
WARNING: No swap limit support

$ docker run -i -t resin/rpi-raspbian
Unable to find image 'resin/rpi-raspbian:latest' locally
latest: Pulling from resin/rpi-raspbian
e5b5b7f4ea00: Pull complete
ac7d98c00e74: Already exists
Digest: sha256:2c20857dfa4ddd2da899488e2555e9fd28d6f01d48b0614cf008d5f266c3be1d
Status: Downloaded newer image for resin/rpi-raspbian:latest
root@ecb96c961239:/# cat /etc/os-release 
PRETTY_NAME="Raspbian GNU/Linux 8 (jessie)"
NAME="Raspbian GNU/Linux"
VERSION_ID="8"
VERSION="8 (jessie)"
ID=raspbian
ID_LIKE=debian
HOME_URL="http://www.raspbian.org/"
SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"
```
OK, you're done. 

