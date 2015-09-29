# Synopsis
The majority of recent ARM based devices use "Das U-Boot" to load and start the linux kernel. The ODROID devices use a special enhancement in order to provide an end-user friendly way to customize the boot process. If you need more flexibility it is worth to take a look behind the scene and to overcome the limitations.

## What is "Das U-Boot"?

## The boot process
### Stage 0 (power off)

### Stage 1 (PBL)

### Stage 2 (SPL)

### Stage 3 (u-boot)

### Stage 4 (linux kernel)

### Stage 5 (initramfs fka. initrd)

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

## Boot a different OS (e.g. FreeBSD)