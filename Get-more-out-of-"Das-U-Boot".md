# Synopsis
The majority of recent ARM based devices use "Das U-Boot" (u-boot) to load and start the linux kernel. The ODROID devices use a special enhancement in order to provide an end-user friendly way to customize the boot process. If you need more flexibility it is worth to take a look behind the scenes and to overcome the limitations.

## What is u-boot?

U-boot is a boot loader like [lilo]() or [grub]() designed for embedded devices. U-boot is maintained by [denx]() and published under the GNU XXX licence. Compared to grub u-boot doesn't offer that level of self configuration ability end user friendliness. On the other side u-boot has a much lower footprint.

The most convenient way to interact with u-boot is via serial console. Many ARM devices offer serial access via USB, which makes it easy to manage console access. Just connect the serial console via USB to another Linux box and you have remote serial access to your ARM device. Login to your Linux box via ssh and open the serial connection via [minicom](...)

```
sudo minicom -D /dev/ttyUSB0
```

Press `^A x` to exit your minicom session. 

`minicom` isn't the only terminal emulator for serial access, [screen]() and [...]() are popular alternatives.

## The boot process

When a device gets powered on it has to walk through various initialization stages until you see the first login prompt. 


### Stage 1 (secondary program loader /SPL)
The very first piece of program code to be excuted is responsible for the board initialization, loads the u-boot binary ('secondary program') and handles the control flow over to the u-boot main program.
 
This piece of code is very SoC specific and often provided as closed source / binary blob by the SoC vendor.

The secondary program loader (SPL) and the u-boot binary reside in a special on-board flash memory region or on the first sectors of the uSD/eMMC card. The ODROID devices use uSD/eMMC to store SPL and u-boot binary, the specific uSD/eMMC storage regions are explained here:

* C1
* XU4
* ... 


### Stage 2 (u-boot)
load the working/default environment
load user specific uEnv
load user specific boot.scr
excute bootcmd


### Stage 3 (linux kernel)

### Stage 4 (initramfs fka. initrd)

### Stage 6 (/sbin/init)

## Understanding u-boot

### disk layout and partitioning

### The u-boot environment

### u-boot commands

### u-boot macros

### Typical boot sequence

## Typical use cases

### boot a non-permanent test kernel image

### boot rootfs from a different partition

### boot rootfs from USB

### boot from network

### all of the above

## Updating the boot loader

if SPL & uboot resides on uSD card the device cannot be bricked by an unsuccselful update attempt

## Boot a different OS (e.g. FreeBSD)