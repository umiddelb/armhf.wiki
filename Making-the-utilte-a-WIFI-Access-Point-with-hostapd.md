# Synopsis
This article describes how-to enable the utilte as a WIFI Access Point.

# Before you start

## Install ubuntu 14.04.1

Get and install the ubuntu 14.04.1 install image mentioned [here](https://github.com/umiddelb/armhf/wiki/Installing-Ubuntu-14.04-on-the-utilite-computer-from-scatch#exhibit-download-a-prebuilt-archive-with-kernels-included). This images comes with the linux 3.10.17 kernel images (default kernel) and the necessary kernel modules needed to run `hostapd (8)`. Newer mainline kernels (3.15, 3.16, etc. ) lack the support for the build-in Marvell SDIO WIFI interface AFAIK.  

## Verify that your WIFI device is AP-mode capable

You may verify the device's ability to run the AP-mode with `sudo iw list` and look for the section starting with

    ...
    Supported interface modes:
        ...
        * AP
	...

# Install and configure `hostapd`

This package isn't included in the minimal image, you need to install it separately:

    sudo apt-get install hostapd
    sudo echo "/etc/hostapd/hostapd.conf" >/etc/default/hostapd

The `hostapd` configuration file is quite self-explaining, here you find the differences between the shipped version and my recent configuration:

    root@armh0:/etc/hostapd# rcsdiff -r1.1 hostapd.conf
    ===================================================================
    RCS file: hostapd.conf,v
    retrieving revision 1.1
    diff -r1.1 hostapd.conf
    6c6
    < interface=wlan0
    ---
    > interface=uap0
    19c19
    < #bridge=br0
    ---
    > bridge=br0
    25c25
    < # driver=hostap
    ---
    > driver=nl80211
    629c629
    < #ieee8021x=1
    ---
    > ieee8021x=0
    991c991
    < #wpa=1
    ---
    > wpa=2
    1000c1000
    < #wpa_passphrase=secret passphrase
    ---
    > wpa_passphrase=0123456789
    1021c1021
    < #wpa_key_mgmt=WPA-PSK WPA-EAP
    ---
    > wpa_key_mgmt=WPA-PSK WPA-PSK-SHA256
 

  




 
