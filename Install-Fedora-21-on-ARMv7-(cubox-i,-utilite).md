
    wget http://download.fedoraproject.org/pub/fedora/linux/releases/21/Images/armhfp/Fedora-Minimal-armhfp-21-5-sda.raw.xz
    unxz Fedora-Minimal-armhfp-21-5-sda.raw.xz
    sudo losetup -r /dev/loop0 Fedora-Minimal-armhfp-21-5-sda.raw
    # lookup the start of the 3rd partition e.g. with fdisk
    sudo losetup -r /dev/loop3 Fedora-Minimal-armhfp-21-5-sda.raw -o $((1251328*512))
    mount /dev/loop3 /mnt
    cd /mnt
    find * | cpio -dump ./rootfs
    mount -o bind /dev ./rootfs/dev
    mount -o bind /dev/pts ./rootfs/dev/pts
    mount -t sysfs /sys ./rootfs/sys
    mount -t proc /proc ./rootfs/proc
    cp /proc/mounts ./rootfs/etc/mtab
    chroot ./rootfs
    
    