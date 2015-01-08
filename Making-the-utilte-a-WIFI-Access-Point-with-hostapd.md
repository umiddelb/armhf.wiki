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
    ...




 
