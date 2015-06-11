# Synopsis
This tutorial describes useful things if you want to set up and run Docker on your RaspberryPi from scratch.
If you prefer a ready to use image you may want to read [this article](http://blog.hypriot.com/post/brand-new-getting-started-guide/) and take the image provided by the [hypriot team](http://blog.hypriot.com/). As always some people feel better if they can do the set up by themselves and don't need to trust other people's images. If you belong to this particular group you may want to continue reading.
 
# Before you start
You will need a RPi running Raspbian. I've taken the [stand alone image](https://www.raspberrypi.org/downloads/) (and not NOOBS), since I wanted to use the RPi headless.

# Making a raspbian server from a default raspbian image
The official Raspbian comes with a lot of packages pre-installed, many of them don't make sense if you want to run the RPi as a server without a display attached. So I've decided to delete packages I'm not going to miss (thanks to [cnxsoft](http://www.cnx-software.com/2012/07/31/84-mb-minimal-raspbian-armhf-image-for-raspberry-pi/)).    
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
# Compiling your docker enabled kernel
I'm just in the process of discussing a [pull request](https://github.com/raspberrypi/linux/pull/1020) adding the necessary kernel options to the standard raspbian kernel. In the meantime you can try to use my [fork](https://github.com/umiddelb/rpi-linux) for [compiling the kernel]().
```
$ git clone --depth=1 https://github.com/umiddelb/rpi-linux
$ sudo apt-get install bc
$ cd rpi-linux
$ export KERNEL=kernel
$ make bcmrpi_defconfig
$ make zImage modules dtbs
$ sudo make modules_install
$ sudo cp arch/arm/boot/dts/*.dtb /boot/
$ sudo cp arch/arm/boot/dts/overlays/*.dtb* /boot/overlays/
$ sudo scripts/mkknlimg arch/arm/boot/zImage /boot/$KERNEL.img
```


