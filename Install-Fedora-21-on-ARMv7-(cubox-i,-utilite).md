
    wget http://download.fedoraproject.org/pub/fedora/linux/releases/21/Images/armhfp/Fedora-Minimal-armhfp-21-5-sda.raw.xz
    unxz Fedora-Minimal-armhfp-21-5-sda.raw.xz
    losetup -r /dev/loop0 Fedora-Minimal-armhfp-21-5-sda.raw
    fdisk /dev/loo0p
    ...
    losetup -r /dev/loop3 Fedora-Minimal-armhfp-21-5-sda.raw -o $((1251328*512))
    mount /dev/loop3 rootfs/
    cd rootfs
    find * | cpio -dump /mnt
    
    