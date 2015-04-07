```
curl -L http://cdimage.ubuntu.com/ubuntu-core/releases/15.04/beta-2/ubuntu-core-15.04-beta2-core-armhf.tar.gz | sudo tar --numeric-owner -xpzvf -

sudo mount -o bind /dev ./dev
sudo mount -o bind /dev/pts ./dev/pts
sudo mount -t sysfs /sys ./sys
sudo mount -t proc /proc ./proc
sudo cp /proc/mounts ./etc/mtab
sudo chroot ./

localedef -i en_GB -c -f UTF-8 en_GB.UTF-8
localedef -i de_DE -c -f UTF-8 de_DE.UTF-8
update-locale LANG=en_GB.UTF-8 LC_MESSAGES=POSIX
dpkg-reconfigure tzdata

echo qemu-arm > /etc/hostname
echo "127.0.0.1       qemu-arm localhost" >> /etc/hosts

echo "deb http://ports.ubuntu.com/ vivid main restricted universe multiverse" > /etc/apt/sources.list
echo "deb http://ports.ubuntu.com/ vivid-security main restricted universe multiverse" >> /etc/apt/sources.list
echo "deb http://ports.ubuntu.com/ vivid-updates main restricted universe multiverse" >> /etc/apt/sources.list
echo "deb http://ports.ubuntu.com/ vivid-backports main restricted universe multiverse" >> /etc/apt/sources.list
echo "nameserver 8.8.8.8" > /etc/resolv.conf

dpkg-divert --local --rename --add /sbin/initctl
ln -s /bin/true /sbin/initctl

apt-get update
apt-get -y upgrade
apt-get -y install software-properties-common u-boot-tools isc-dhcp-client ubuntu-minimal ssh
apt-get -y install gcc screen curl libncurses5-dev cpufrequtils rcs aptitude make bc lzop man-db ntp usbutils pciutils lsof most sysfsutils linux-firmware linux-firmware-nonfree

apt-get -y install linux-generic-lpae
ln -sf /boot/vmlinuz-3.19.0-12-generic /boot/vmlinuz
cp /lib/firmware/3.19.0-12-generic-lpae/device-tree/vexpress-v2p-ca15-tc1.dtb /boot

rm /sbin/initctl
dpkg-divert --local --rename --remove /sbin/initctl

apt-get clean

# vi /etc/fstab
echo "auto lo" > /etc/network/interfaces.d/lo
echo "iface lo inet loopback" >> /etc/network/interfaces.d/lo
echo "auto eth0" >/etc/network/interfaces.d/eth0
echo "iface eth0 inet dhcp" >>/etc/network/interfaces.d/eth0

echo "# ttyAMA0 - getty" >/etc/init/ttyAMA0.conf
echo "#" >>/etc/init/ttyAMA0.conf
echo "# This service maintains a getty on ttyAMA0" >>/etc/init/ttyAMA0.conf
echo "" >>/etc/init/ttyAMA0.conf
echo 'description     "Get a getty on ttyAMA0"' >>/etc/init/ttyAMA0.conf
echo "" >>/etc/init/ttyAMA0.conf
echo "start on runlevel [2345]" >>/etc/init/ttyAMA0.conf
echo "stop on runlevel [016]" >>/etc/init/ttyAMA0.conf
echo "" >>/etc/init/ttyAMA0.conf
echo "respawn" >>/etc/init/ttyAMA0.conf
echo "" >>/etc/init/ttyAMA0.conf
echo "exec /sbin/getty -L 38400 ttyAMA0" >>/etc/init/ttyAMA0.conf

adduser qemu
usermod -aG adm,cdrom,sudo,plugdev qemu
exit

sudo umount ./dev/pts
sudo umount ./sys
sudo umount ./proc
sudo umount ./dev

sudo tar --numeric-owner -cpjf ../qemu-arm.tar.bz2 *

dd if=/dev/zero of=../qemu-arm.img bs=1 count=0 seek=8192M
/sbin/mkfs.ext4 -O ^has_journal -b 4096 -L rootfs -F ../qemu-arm.img
sudo mount -o loop ../qemu-arm.img /mnt
sudo find . | sudo cpio -dump /mnt/
sudo umount /mnt/

file ../qemu-arm.img

```