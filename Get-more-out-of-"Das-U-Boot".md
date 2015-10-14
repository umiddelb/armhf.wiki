# Synopsis
The majority of recent ARM based devices use "Das U Boot" (u-boot) to load and start the linux kernel. The ODROID devices use a special enhancement in order to provide an end-user friendly way to customize the boot process. If you need more flexibility it is worth to take a look behind the scenes and to overcome the limitations.

## What is u-boot?

U-boot is a boot loader like [lilo]() or [grub]() designed for embedded devices. U-boot is maintained by [denx]() and published under the GNU XXX licence. Compared to grub u-boot doesn't offer that level of self configuration ability end user friendliness. On the other side u-boot has a much lower footprint.

The most convenient way to interact with u-boot is via serial console. Many ARM devices offer serial access via USB, which makes it easy to manage console access. Just connect the serial console via USB to another Linux box and you have remote serial access to your ARM device. Login to your Linux box via ssh and open the serial connection via [minicom](...)

```
sudo minicom -b 115200 -D /dev/ttyUSB0
```

Press `^A z` to open the interactive help/configuration screen, press `^A x` to exit your minicom session. 

`minicom` isn't the only terminal emulator for serial access, screen(1) and picocom (8) are popular alternatives:

```
sudo picocom -b 115200 /dev/ttyUSB0
```

Press `^A ^X` to exit your picocom session.


## The boot process

When a device gets powered on it has to walk through various initialization stages until you see the first login prompt. 


### Stage 1 (Secondary Program Loader /SPL)
The very first piece of program code to be excuted is responsible for the board initialization, loads the u-boot binary ('secondary program') and handles the control flow over to the u-boot main program.
 
This piece of code is very SoC specific and often provided as closed source / binary blob by the SoC vendor.

The secondary program loader (SPL) and the u-boot binary reside in a special on-board flash memory region or on the first sectors of the uSD/eMMC card. The ODROID devices use uSD/eMMC to store SPL and u-boot binary, the specific uSD/eMMC storage regions are explained here (disk layout and partitioning)


### Stage 2 (U-boot)
In this stange the u-boot main program is executed. U-boot first looks for a custom enviroment stored at a reserved space on the uSD/eMMC/flash memory or falls back to the compile time default enviroment if needed.

At this time you can intercept the automatic boot process by hitting a key on your serial console and start an interactive u-boot shell. The u-boot variable `bootdelay` contains the number of seconds to wait for a keypress before continuing automatic boot.

The automatic boot process executes a special u-boot macro, called `bootcmd`, which loads and executes

1. (opt.) a custom u-boot environment: `uEnv.txt`
- (opt.) a precompiled u-boot macro: `boot.scr`
- the kernel image, e.g. `uImage`
- (opt.) the device tree binary, e. g. `meson8b_odroidc.dtb`
- (opt.) the initial ramdisk, e. g. `uInitrd`


### Stage 3 (linux kernel)
Before the linux kernel takes over control, u-boot passes a "commandline" containing essential parameters to the kernel. This parameters can be viewed later on by

```
cat /proc/cmdline
```

The kernel initializes the hardware, mount the root filesystem (according to the `root=...` kernel parameter) and passes the control flow to `/sbin/init`. 

### HARDKERNEL's extension to u-boot
HARDKERNEL introduced a special u-boot command, called `cfgload` which bypasses the ordinary boot process and provides a simplyfied u-boot configuration facility in one file (`boot.ini`). On the one hand, configuration changes can be done easily by editing the file `boot.ini` (instead of modifying the u-boot environment), on the other hand this extension doesn't provide any access to the interactive u-boot shell. 

You can boot one configuration at a time only. If a particular configuration change causes the system to hang during boot, you have to remove the uSD/eMMC from your device and revert this change by editing `boot.ini` on your notebook / PC. There is no rescue or emergency boot mode you may know from other boards.

## Understanding u-boot

### Disk layout and partitioning
Many ARM boards use the uSD/eMMC device to store the different u-boot components (SPL, u-boot executable, u-boot environment). In contrast to other devices which use flash based memory storage for this purpose (tablets, mobiles, ...), you cannot brick your device by an unsuccessful firmware update. 

The u-boot components are stored on reserved areas of the uSD/eMMC, before the first partitinon starts:

| Area               | ODROID [C1(+)](http://odroid.com/dokuwiki/doku.php?id=en:c1_partition_table) | ODROID [U3](http://odroid.com/dokuwiki/doku.php?id=en:u3_partition_table)/[XU3/XU4](http://odroid.com/dokuwiki/doku.php?id=en:xu3_partition_table) | [CuBox-i](http://wiki.solid-run.com/doku.php?id=products:imx6:software:development:u-boot) |
|                ---     |         ---:|         ---:|         ---:|
| SPL (BL1/BL2)          |    0 -    6 |    1 -   62 |    1 -   83 | 
| U-boot executable      |   64 - 1023 |   63 -  718 |   84 -  767 |
| **U-boot environment** | **1024 - 1087** | **1231 - 1262** |  **768 -  783** |
| 1st partition          | 3072 -  ... | 3072 -  ... | 2048 -  ... |

    

### u-boot environment

### configuration variables

### u-boot commands

### u-boot macros

### userland access to the u-boot environment

### Typical boot sequence


load the working/default environment
excute bootcmd
  (opt) load/eval user specific uEnv
  (opt) load/exec user specific boot.scr
  load kernel image
  (opt) load device tree
  (opt) load initrd
  start kernel

## Typical use cases

### boot a non-permanent test kernel image

### boot rootfs from a different partition

### boot rootfs from USB

### boot from network

### all of the above

## Updating the boot loader

if SPL & uboot resides on uSD card the device cannot be bricked by an unsuccselful update attempt

## Boot a different OS (e.g. FreeBSD)