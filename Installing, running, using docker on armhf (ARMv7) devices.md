# Synopsis
This How-To describes useful things if you want to run [docker](https://www.docker.com/) on the ARMv7 based devices. I don't aim to compete with existing tutorials, they do all a great job. But you shouldn't expect to run the examples mentioned in these tutorials on you arm device. At the end you should be able to run the examples in a slightly modified way. 

# Before you start

I'm running ubuntu 14.04.1 on my ARMv7 based devices, which makes it easier to install and run docker. If you prefer to run a different linux flavor, you might experience little deviations (package naming, etc.). I've created my ubuntu userland once from scratch and use it among the different ARMv7 devices. Porting ubuntu to a different device means re-using the userland and compiling/replacing the vendor specific kernel and bootloader. I regularly push my install images to my dropbox (<http://utilite.middelberg.de>, <http://cubox.middelberg.de>).

You shouldn't be afraid of compiling a customized linux kernel, since the most vendor specific linux kernels don't include support for the aufs filesystem. Although docker will run on kernels without aufs, but it will speed-up significantly when aufs support is available. Furthermore some vendors may not include all features needed for docker to run properly in their default kernel configuration.  

# Install Docker form the ubuntu Repository

Ubuntu 14.04.1 includes a docker.io package (which is actually version 1.0.1).

    sudo apt-get install lxc aufs-tools cgroup-lite apparmor docker.io

will install the binary, start-up scripts, etc.. But it very likely that the docker service won't start successfully after installing. Usually there is a specific kernel feature not available on which docker relies on.

# See what's missing

Running `/usr/bin/docker -D -d` will give you a clue about the actual reason, why docker refuses to start. The docker developers provide a (bash-) shell script querying if all docker related requirements are met by a particular kernel config. [check-config.sh](https://github.com/docker/docker/blob/master/contrib/check-config.sh) will either check the config of the running kernel (accessible via `/proc/config.gz`) or will try to read the kernel source's config file specified in the environment variable `CONFIG`. So 

    curl -L https://raw.githubusercontent.com/docker/docker/master/contrib/check-config.sh | CONFIG=/path/to/.config /bin/bash

will be you friend.

# Compile your custom linux kernel

Many vendors publish their (slightly) modified kernel sources for their ARM devices and instructions how to install the compiled kernel image. I use the following instructions for compiling the kernel sources. Be careful, this will overwrite the default kernel image. You may consider to take a backup of your actual kernel. 
`make menuconfig` gives you a much more user-friendly interface then editing the `.config` with you preferred text editor.

## [Utilite Pro](http://www.compulab.co.il/utilite-computer/web/utilite-overview)

    git clone -b 'utilite/devel' --single-branch https://github.com/utilite-computer/linux-kernel 
    make cm_fx6_defconfig

    make menuconfig

    make clean                                                          
    make -j 4 zImage 
    make -j 4 modules
    make modules_install
    make firmware_install
    make headers_install
    make imx6q-sbc-fx6m.dtb
    cat arch/arm/boot/zImage arch/arm/boot/dts/imx6q-sbc-fx6m.dtb > /boot/zImage-cm-fx6
    (cd /boot; mkimage -A arm -O linux -T kernel -C none -a 0x10008000 -e 0x10008000 -n 3.10.17-cm-fx6-1-beta2-aufs -d zImage-cm-fx6 uImage-cm-fx6; rm -f zImage-cm-fx6)

## [CuBox-i Pro](http://www.solid-run.com/products/cubox-i-mini-computer/)

    git clone -b 'linux-linaro-lsk-3.10.42-mx6' --single-branch https://github.com/linux4kix/linux-linaro-stable-mx6.git
    git pull origin
    cd linux-linaro-stable-mx6
    make imx_v7_defconfig

    make menuconfig

    make clean
    make -j 4 zImage
    make -j 4 modules
    make -j 4 imx6q-cubox-i.dtb imx6dl-cubox-i.dtb imx6dl-hummingboard.dtb
    sudo make modules_install
    sudo make headers_install
    sudo make firmware_install
    sudo cp arch/arm/boot/zImage arch/arm/boot/dts/*.dtb /boot

## [aufs integration](http://aufs.sourceforge.net/)

As I sad before, docker will speed up significantly if the kernel supports the [aufs filesystem](http://aufs.sourceforge.net/). I've used the standalone version (kernel module only) so far. 

Integration into the linux kernel sources: 
  
    cd <kernel source directory>
    git clone git://git.code.sf.net/p/aufs/aufs3-standalone aufs3-standalone.git
    cd aufs3-standalone.git
    git checkout origin/aufs3.10
    cp -rp *.patch fs include Documentation ../
    cd ..
    cat ./aufs3-kbuild.patch ./aufs3-base.patch ./aufs3-mmap.patch ./aufs3-standalone.patch | patch -p1

The aufs release numbering corresponds to the kernel version, so you may checkout `origin/aufs3.14` for a linux 3.14.x kernel source code. The `3.10` aufs comes with two branches, `3.10` and `3.10.x`. Unfortunately, the aufs developers decided to discontinue the support for kernels below 3.14 with the beginning of 2015 and removed the information that `3.10.x` is to be used with kernel versions starting with 3.10.26.  

    # make oldconfig

This will add the aufs related kernel configuration items to your existing config. Please choose 'yes' for the aufs support and the accept the default settings for the subsequent questions.

Now it's time to recompile and install the new kernel.

   