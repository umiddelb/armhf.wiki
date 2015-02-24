# Synopsis
This How-To describes useful things if you want to run [docker](https://www.docker.com/) on ARMv7 based devices. I don't aim to compete with existing tutorials, they all do a great job. But you shouldn't expect to run the examples mentioned in these tutorials on you ARM device. At the end you should be able to run the examples in a slightly modified way. 


# Before you start

I'm running ubuntu 14.04.1 on my ARMv7 based devices, which makes it easier to install and run docker. If you prefer to run a different linux flavor, you might experience little deviations (package naming, etc., if you run fedora 21 you can continue [here](https://github.com/umiddelb/armhf/wiki/Installing,-running,-using-docker-on-armhf-(ARMv7)-devices#installing-docker-on-fedora-21-armhfp)). I've created my ubuntu userland once from scratch and use it among the different ARMv7 devices. Porting ubuntu to a different device means re-using the userland and compiling/replacing the vendor specific kernel and bootloader. I regularly push my install images to my dropbox (<http://utilite.middelberg.de>, <http://cubox.middelberg.de>, <http://odroid.middelberg.de>).

You shouldn't be afraid of compiling a customized linux kernel, since the most vendor specific linux kernels don't include support for the aufs filesystem. Although docker will run on kernels without aufs, it will love aufs enabled platforms (and you will love them as well). Furthermore some vendors may not include all features needed for docker to run properly with their default kernel configuration.  

# Install Docker from the ubuntu Repository

Ubuntu 14.04.1 includes a docker.io package (which is actually version 1.0.1).

    $ sudo apt-get install lxc aufs-tools cgroup-lite apparmor docker.io

will install the binary, start-up scripts, etc.. But it is very likely that the docker service won't start successfully after installing. Usually there is a specific kernel feature not available which docker relies on.

# See what's missing

Running `/usr/bin/docker -D -d` will give you a clue about the actual reason, why the docker daemon refuses to start. The docker developers provide a (bash-) shell script querying if all docker related requirements are met by a particular kernel config. [check-config.sh](https://github.com/docker/docker/blob/master/contrib/check-config.sh) will either check the config of the running kernel (accessible via `/proc/config.gz`) or will try to read the kernel source's config file specified in the environment variable `CONFIG`. So 

    $ curl -L https://raw.githubusercontent.com/docker/docker/master/contrib/check-config.sh | CONFIG=/path/to/.config /bin/bash

will be your friend.

![output of check-config](https://raw.githubusercontent.com/umiddelb/armhf/master/img/check-config.png)


# Compile your custom linux kernel

Many vendors publish their (slightly) modified kernel sources for their ARM devices and instructions how to install the compiled kernel image. I use the following instructions for compiling the kernel sources. Be careful, this will overwrite the default kernel image. You may consider to take a backup of your actual kernel.

`make menuconfig` gives you a much more user-friendly interface then editing the `.config` with you preferred text editor.

## [Utilite Pro](http://www.compulab.co.il/utilite-computer/wiki/index.php/Utilite_Linux_Kernel)

    $ git clone -b 'utilite/devel' --single-branch https://github.com/utilite-computer/linux-kernel 
    $ make cm_fx6_defconfig

    $ make menuconfig

    $ make clean                                                          
    $ make -j 4 zImage 
    $ make -j 4 modules
    $ make modules_install
    $ make firmware_install
    $ make headers_install
    $ make imx6q-sbc-fx6m.dtb
    $ cat arch/arm/boot/zImage arch/arm/boot/dts/imx6q-sbc-fx6m.dtb > /boot/zImage-cm-fx6
    $ (cd /boot; mkimage -A arm -O linux -T kernel -C none -a 0x10008000 -e 0x10008000 -n 3.10.17-cm-fx6-1-beta2-aufs -d zImage-cm-fx6 uImage-cm-fx6; rm -f zImage-cm-fx6)

## [CuBox-i Pro](http://www.solid-run.com/wiki/index.php?title=Building_the_kernel_and_u-boot_for_the_CuBox-i_and_the_HummingBoard)

    $ git clone https://github.com/SolidRun/linux-imx6-3.14
    $ cd linux-imx6-3.14
    $ make imx_v7_cbi_hb_defconfig

    $ make menuconfig

    $ make clean
    $ make -j 4 zImage
    $ make -j 4 imx6q-cubox-i.dtb imx6dl-cubox-i.dtb imx6dl-hummingboard.dtb imx6q-hummingboard.dtb
    $ make -j 4 modules
    $ sudo cp arch/arm/boot/zImage /boot
    $ sudo cp arch/arm/boot/dts/*.dtb /boot
    $ sudo make modules_install
    $ sudo make headers_install
    $ sudo make firmware_install

## [ODROID-C1](http://odroid.com/dokuwiki/doku.php?id=en:c1_ubuntu_release_note_v1.2)

    $ git clone https://github.com/hardkernel/linux --single-branch -b odroidc-3.10.y
    $ cd linux
    $ make odroidc_defconfig

    $ make menuconfig

    $ make clean
    $ make -j 4 uImage modules
    $ make dtbs
    $ sudo make modules_install
    $ sudo cp arch/arm/boot/uImage /media/boot
    $ sudo cp arch/arm/boot/dts/meson8b_odroidc.dtb /media/boot

## [ODROID-U3](http://odroid.com/dokuwiki/doku.php?id=en:u3_building_kernel)
The ODROID kernel sources für U3 have already integrated aufs support!

    $ git clone --depth 1 https://github.com/hardkernel/linux.git -b odroid-3.8.y
    $ cd linux 
    $ make odroidu_defconfig

    $ make menuconfig

    $ make clean
    $ make -j 4
    $ sudo make modules_install
    $ sudo cp arch/arm/boot/zImage /media/boot

## [ODROID-XU3](http://odroid.com/dokuwiki/doku.php?id=en:xu3_building_kernel)

    $ git clone --depth 1 https://github.com/hardkernel/linux.git -b odroidxu3-3.10.y
    $ cd linux 
    $ make odroidxu3_defconfig

    $ make menuconfig

    $ make clean
    $ make -j 4
    $ sudo make modules_install
    $ sudo cp arch/arm/boot/zImage arch/arm/boot/dts/exynos5422-odroidxu3.dtb /media/boot

## [aufs integration](http://aufs.sourceforge.net/)

As I said before, docker will speed up significantly if the kernel supports the [aufs filesystem](http://aufs.sourceforge.net/). I've used the standalone version (kernel module only) so far. 

### Full integration into the linux kernel sources (3.10.26 and above): 
  
    $ cd <kernel source directory>
    $ git clone git://git.code.sf.net/p/aufs/aufs3-standalone aufs3-standalone.git
    $ cd aufs3-standalone.git
    $ git checkout origin/aufs3.10.x
    $ rm include/uapi/linux/Kbuild # this will keep your kernel sources config management from being damaged 
    $ cp -rp *.patch fs include Documentation ../
    $ cd ..
    $ cat aufs3-kbuild.patch aufs3-base.patch aufs3-mmap.patch aufs3-standalone.patch | patch -p1

### Minimal integration into the linux kernel sources (3.14):
If you experience compiler/make errors, this integration will help you to compile the kernel image at least. 
  
    $ cd <kernel source directory>
    $ git clone git://git.code.sf.net/p/aufs/aufs3-standalone aufs3-standalone.git
    $ cd aufs3-standalone.git
    $ git checkout origin/aufs3.14
    $ rm include/uapi/linux/Kbuild # this will keep your kernel sources config management from being damaged 
    $ cp -rp *.patch fs Documentation ../
    $ cp include/uapi/linux/aufs_type.h ../include/linux/
    $ cd ..
    $ cat aufs3-kbuild.patch aufs3-base.patch aufs3-mmap.patch aufs3-standalone.patch | patch -p1

The aufs release numbering corresponds to the kernel version, so you may checkout `origin/aufs3.14` for a linux 3.14.x kernel source code. The `3.10` aufs comes with two branches, `3.10` and `3.10.x`. Unfortunately, the aufs developers decided to discontinue the support for kernels below 3.14 with the beginning of 2015 and removed the information that `3.10.x` branch has to be used for kernel versions starting with 3.10.26.  

    $ make oldconfig
    ...
      Aufs (Advanced multi layered unification filesystem) support (AUFS_FS) [N/m/y/?] (NEW) m
        Maximum number of branches
        > 1. 127 (AUFS_BRANCH_MAX_127) (NEW)
          2. 511 (AUFS_BRANCH_MAX_511) (NEW)
          3. 1023 (AUFS_BRANCH_MAX_1023) (NEW)
          4. 32767 (AUFS_BRANCH_MAX_32767) (NEW)
        choice[1-4?]: 1
        Detect direct branch access (bypassing aufs) (AUFS_HNOTIFY) [N/y/?] (NEW) y
          method
          > 1. fsnotify (AUFS_HFSNOTIFY) (NEW)
          choice[1]: 1
        NFS-exportable aufs (AUFS_EXPORT) [N/y/?] (NEW) y
        support for XATTR/EA (including Security Labels) (AUFS_XATTR) [N/y/?] (NEW) y
        File-based Hierarchical Storage Management (AUFS_FHSM) [N/y/?] (NEW) y
        Readdir in userspace (AUFS_RDU) [N/y/?] (NEW) y
        Show whiteouts (AUFS_SHWH) [N/y/?] (NEW) y
        Ramfs (initramfs/rootfs) as an aufs branch (AUFS_BR_RAMFS) [N/y/?] (NEW) y
        Fuse fs as an aufs branch (AUFS_BR_FUSE) [N/y/?] (NEW) y
        Hfsplus as an aufs branch (AUFS_BR_HFSPLUS) [Y/n/?] (NEW) y
        Debug aufs (AUFS_DEBUG) [N/y/?] (NEW) n
    
    $ configuration written to .config

This will add the aufs related kernel configuration items to your existing config. Please choose 'm' for the aufs support.

### What if you get compiler/make errors

I've experienced in two of four kernel integrations that not all of the make targets can be build successfully with the [complete integration](https://github.com/umiddelb/armhf/wiki/Installing,-running,-using-docker-on-armhf-(ARMv7)-devices#full-integration-into-the-linux-kernel-sources-310x) of the aufs sources. In this case you may step ahead in the following order:

Start with an unpatched kernel

    $ make clean
    $ make zImage
    $ make modules
    $ make <model>.dtb
    $ sudo make headers_install
    $ sudo make firmware_install
    $ sudo cp <model>.dtb /boot (or /media/boot)
    $ make clean

Continue with the [minimal aufs integration] (https://github.com/umiddelb/armhf/wiki/Installing,-running,-using-docker-on-armhf-(ARMv7)-devices#minimal-integration-into-the-linux-kernel-sources-314x) and build the kernel image.

    $ make clean
    $ make [uz]Image
    $ sudo cp [uz]Image /boot (or /media/boot)

Copy the missing include files and build the modules

    $ (cd aufs3-standalone.git; cp -rp include ../)
    $ make modules
    $ sudo make modules_install

## OverlayFS

Nowadays docker also supports OverlayFS introduced with the 3.18 linux kernel. So if you've managed to run linux 3.18 on your arm device OverlayFS could be a replacement for aufs. 

Now it's time to recompile and install the new kernel.

# First steps with docker

## Try docker with your customized kernel

If everything went well the docker service will run on your device and listens for service requests. 

    $ sudo docker info
    Containers: 0
    Images: 0
    Storage Driver: aufs
     Root Dir: /var/lib/docker/aufs
     Backing Filesystem: extfs
     Dirs: 0
    Execution Driver: native-0.2
    Kernel Version: 3.10.66-aufs
    Operating System: Ubuntu 14.04.1 LTS
    CPUs: 4
    Total Memory: 983.4 MiB
    Name: odroid-c1
    ID: 324D:YXY2:2XQP:CATB:KIQD:AFXA:UZBQ:IEPO:WSB5:3Y2R:O5QU:FRDU

## Which docker base image to take?

Most of the docker images are made for the x86 platform and docker itself isn't platform aware, although the docker images know on which platform they have been created:

    $ sudo docker images
    REPOSITORY                TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
    <none>                    <none>              d8115ff9b785        22 hours ago        301.5 MB
    armv7/armhf-ubuntu_core   14.04               c11f1521cacf        2 weeks ago         159 MB
    $ sudo docker inspect d8115ff9b785 | jq '.[] | .Architecture'
    "arm"


So running

    $ sudo docker run ubuntu /bin/echo 'Hello world'

will yield

    FATA[0205] Error response from daemon: Cannot start container 9b55520a44ad4c069cc577afa51983713afb8e96ebe55a736e0819706b94f10b: exec format error 

Most of the docker images for ARMv7 devices in the docker registry have a name starting with `armhf-...`. You may search for them:

```
$ sudo docker search armhf-
NAME                          DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
mazzolino/armhf-debian        Debian Wheezy base image for armhf devices      4                    
mazzolino/armhf-ubuntu        Ubuntu-Core images for armhf (ARMv7) devices    4                    
armv7/armhf-archlinux         archlinux arm docker image for the ARMv7(a...   2                    
armbuild/ubuntu-debootstrap   ARMHF port of ubuntu-debootstrap                1                    [OK]
armv7/armhf-ubuntu_core       ubuntu core docker images for the ARMv7(ar...   1                    
hominidae/armhf-ubuntu        ubuntu trusty/14.04 image (minbase) for ar...   1                    
dehy/armhf-couchdb            ARMHF port of klaemo/couchdb                    0                    
mazzolino/armhf-tiddlywiki    Tiddywiki5 on NodeJS for armhf (ARMv7) dev...   0                    
hominidae/armhf-wheezy        armhf image of Debian Wheezy, made with de...   0                    
dpniel/dekko-armhf            armhf utopic image to build dekko click pa...   0                    
hominidae/armhf-supervisord   ubuntu trusty/14.04 for armhf architecure ...   0                    
chanwit/fedora-armhf          Fedora for the armhf architecture               0                    
mazzolino/armhf-twister       Twister for armhf / armv7 devices               0                    
jalessio/armhf-ubuntu         Cloned from mazzolino/armhf-ubuntu              0                    
hominidae/armhf-archlinux     ArchLinux base image for armhf architectur...   0                    
pshouse/armhf-guacamole       armhf-ubuntu version of hall/guacamole          0                    
hominidae/armhf-cupsd         armhf image Wheezy, with sshd and cups pri...   0                    
onlinelabs/armhf-ubuntu                                                       0                    
mazzolino/armhf-butterfly     Butterfly for armhf (ARMv7) devices             0                    
moul/armhf-busybox                                                            0                    [OK]
armv7/armhf-ubuntu            'official' ubuntu docker images for the AR...   0                    
armv7/armhf-baseimage         ubuntu docker images for the ARMv7(armhf) ...   0                    
zsoltm/ubuntu-armhf           Ubuntu 14.04.1 minimal install, latest upd...   0                    
armv7/armhf-fedora            minimal fedora docker images for the ARMv7...   0                    
mazzolino/armhf-prosody       Secured Prosody XMPP server for armhf (ARM...   0      
```
I publish my docker images using the armv7 profile on [dockerhub](https://registry.hub.docker.com/repos/armv7/) . So let's try the same with `armv7/armhf-ubuntu_core`:

    $ sudo docker run armv7/armhf-ubuntu_core /bin/echo 'Hello world'
    Unable to find image 'armv7/armhf-ubuntu_core:latest' locally
    Pulling repository armv7/armhf-ubuntu_core
    c3802ac1b0ad: Download complete 
    Status: Downloaded newer image for armv7/armhf-ubuntu_core:latest
    Hello world

This time I've used a different device which hasn't downloaded the image before. It will be part of the local image cache now:

    $ sudo docker images
    REPOSITORY                TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
    armv7/armhf-ubuntu_core   latest              c3802ac1b0ad        About an hour ago   163.5 MB

## Become more familiar with docker

There are lots of excellent resources helping you to get a better understanding of docker. You may visit

* <http://docs.docker.com/userguide/>
* <http://kencochrane.net/blog/2013/08/the-docker-guidebook/>
* ...

and subscribe to the weekly docker [newsletter](https://www.docker.com/subscribe_newsletter/).

# Updating from docker version 1.0.1

You may have experienced a tedious bug in docker 1.0.1 which will from time to time prevent containers from starting:

    $ sudo docker run armv7/armhf-ubuntu_core /bin/echo 'Hello world'
    2015/01/15 17:57:10 finalize namespace drop capabilities operation not permitted

This [bug](https://github.com/docker/docker/issues/4556) seems to be fixed in docker version 1.4.0. You can build docker 1.4.0 from source with docker 1.0.1 but you need [patched sources](https://github.com/resin-io/docker), otherwise the build-in fuse will prevent docker from starting:

    FATA[0000] The Docker runtime currently only supports amd64 (not arm). This will change in the future. Aborting.

The docker [wiki pages](https://docs.docker.com/contributing/devenvironment/) will guide you how to build the docker binary from source.

Starting with [release 1.5.0](http://blog.docker.com/2015/02/docker-1-5-ipv6-support-read-only-containers-stats-named-dockerfiles-and-more/) the docker developers [removed](https://github.com/docker/docker/commit/7d7a002e51a1a1172f09741896f0a6c001438a49) the 'fuse' which explicitly requires the amd64 platform and integrated most of the [patches](https://github.com/resin-io/docker/compare/docker:master...master) making docker 32 bit safe. You can build docker for ARMv7 with the latest original sources now. The only thing you still need is a slightly modified Dockerfile for the armhf/ARMv7 platform and then:

    $ git clone -b 'v1.5.0' --single-branch https://github.com/docker/docker.git
    $ cd docker
    $ curl -L https://github.com/umiddelb/armhf/raw/master/Dockerfile.armv7 > Dockerfile
    $ make build
    $ make binary
    $ sudo service docker.io stop
    $ sudo cp bundles/1.5.0/binary/docker-1.5.0 /usr/bin
    $ (cd /usr/bin; sudo mv docker _docker; sudo ln -s docker-1.5.0 docker) 
    $ sudo service docker.io start
    ...

It is very likely that the bug mentioned above will interrupt the build process. In this case you have to issue the `sudo make build` more than once. You may download the final docker binary [here](https://github.com/umiddelb/armhf/raw/master/bin/docker-1.5.0), if you start feeling tired.  

The binary itself is linked statically, it will run on other linux flavours as well (e.g. fedora or archlinux):

    $ file /usr/bin/docker-1.5.0 
    /usr/bin/docker-1.5.0: ELF 32-bit LSB  executable, ARM, EABI5 version 1 (SYSV), statically linked, for GNU/Linux 2.6.32, BuildID[sha1]=eef157201c4e1d888d09770a8187edf956605176, not stripped


Just replace the existing docker binary in `/usr/bin` with the new one and you're done:

    $ sudo docker version
    [sudo] password for umiddelb: 
    Client version: 1.5.0
    Client API version: 1.17
    Go version (client): go1.4.1
    Git commit (client): a8a31ef-dirty
    OS/Arch (client): linux/arm
    Server version: 1.5.0
    Server API version: 1.17
    Go version (server): go1.4.1
    Git commit (server): a8a31ef-dirty

# Installing docker on fedora 21 (armhfp)

Unfortunately there is no rpm package for docker available on armhfp, you can start with. So the installation procedure is a little bit longer (most of the steps can be derived from the source package `docker-io-1.4.1-7.fc22.src.rpm`):

    $ sudo yum install rpm-build
    $ sudo yum install glibc-static
    $ sudo rpmbuild --rebuild http://copr-be.cloud.fedoraproject.org/results/gipawu/kernel-aufs/fedora-21-x86_64/aufs-util-3.9-1.fc20/aufs-util-3.9-1.fc21.src.rpm
    $ sudo rpm -i /root/rpmbuild/RPMS/armv7hl/aufs-util-3.9-1.fc21.armv7hl.rpm 
    $ sudo yum install lxc bridge-utils device-mapper device-mapper-libs libsqlite3x docker-registry docker-storage-setup
    $ mkdir docker
    $ cd docker
    $ wget ftp://fr2.rpmfind.net/linux/fedora/linux/development/rawhide/source/SRPMS/d/docker-io-1.4.1-7.fc22.src.rpm
    $ rpm2cpio docker-io-1.4.1-7.fc22.src.rpm | cpio -idmv
    $ tar -xzf v1.4.1.tar.gz
    $ curl -L https://github.com/umiddelb/armhf/raw/master/bin/docker-1.5.0 > docker

The installation procedure is derived from `docker-io-1.4.1-7.fc22.src.rpm::docker-io.spec`

    # install the docker binary
    $ sudo install -p -m 755 docker /usr/bin/docker

    # install bash completion
    $ sudo install -p -m 644 docker-1.4.1/contrib/completion/bash/docker /usr/share/bash-completion/completions

    # install container logrotate cron script
    $ sudo install -p -m 755 docker-logrotate.sh /etc/cron.daily/docker-logrotate

    # install vim syntax highlighting
    $ sudo install -p -m 644 docker-1.4.1/contrib/syntax/vim/doc/dockerfile.txt /usr/share/vim/vimfiles/doc
    $ sudo install -p -m 644 docker-1.4.1/contrib/syntax/vim/ftdetect/dockerfile.vim /usr/share/vim/vimfiles/ftdetect
    $ sudo install -p -m 644 docker-1.4.1/contrib/syntax/vim/syntax/dockerfile.vim /usr/share/vim/vimfiles/syntax

    # install udev rules
    $ sudo install -p docker-1.4.1/contrib/udev/80-docker.rules /etc/udev/rules.d

    # install systemd/init scripts
    $ sudo install -p -m 644 docker.service /usr/lib/systemd/system

    # for additional args
    $ sudo install -p -m 644 docker.sysconfig /etc/sysconfig/docker
    $ sudo install -p -m 644 docker-network.sysconfig /etc/sysconfig/docker-network
    $ sudo install -p -m 644 docker-storage.sysconfig /etc/sysconfig/docker-storage

    # install docker config directory
    $ sudo install -dp /etc/docker

    $ getent passwd dockerroot > /dev/null || sudo /usr/sbin/useradd -r -d /var/lib/docker -s /sbin/nologin -c "Docker User" dockerroot
    $ sudo /bin/systemctl enable docker.service