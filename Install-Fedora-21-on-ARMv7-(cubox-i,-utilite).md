
    wget http://download.fedoraproject.org/pub/fedora/linux/releases/21/Images/armhfp/Fedora-Minimal-armhfp-21-5-sda.raw.xz
    unxz Fedora-Minimal-armhfp-21-5-sda.raw.xz
    sudo losetup -r /dev/loop0 Fedora-Minimal-armhfp-21-5-sda.raw
    # lookup the start of the 3rd partition e.g. with fdisk
    sudo losetup -r /dev/loop3 Fedora-Minimal-armhfp-21-5-sda.raw -o $((1251328*512))
    sudo mount /dev/loop3 /mnt
    ( cd /mnt; sudo find * | sudo cpio -dump .../rootfs )
    sudo mount -o bind /dev ./rootfs/dev
    sudo mount -o bind /dev/pts ./rootfs/dev/pts
    sudo mount -t sysfs /sys ./rootfs/sys
    sudo mount -t proc /proc ./rootfs/proc
    sudo cp /proc/mounts ./rootfs/etc/mtab
    sudo chroot ./rootfs

    echo nameserver 8.8.8.8 > /etc/resolv.conf
    yum -y upgrade
    yum -y install gcc make git
    cd /root
    mkdir kernel
    cd kernel
    git clone https://github.com/hardkernel/linux --single-branch -b odroidc-3.10.y
    cd linux
    make odroidc_defconfig
    make -j 4 uImage modules
    make meson8b_odroidc.dtb
    make modules_install headers_install firmware_install
    cp arch/arm/boot/uImage /media/boot
    sudo cp arch/arm/boot/dts/meson8b_odroidc.dtb /media/boot