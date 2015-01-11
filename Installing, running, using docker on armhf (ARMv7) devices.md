# Synopsis
This How-To describes useful things if you want to run [docker](https://www.docker.com/) on the ARMv7 based devices. I don't aim to compete with existing tutorials, they do all a great job. But you shouldn't expect to run the examples mentioned in these tutorials on you arm device. At the end you should be able to run the examples in a slightly modified way. 

# Before you start

I'm running ubuntu 14.04.1 on my ARMv7 based devices, which makes it easier to install and run docker. If you prefer to run a different linux flavor, you might experience little deviations (package naming, etc.). I've created my ubuntu userland once from scratch and use it among the different ARMv7 devices. Porting ubuntu to a different device means re-using the userland and compiling/replacing the vendor specific kernel and bootloader. I regularly push my install images to my dropbox (<http://utilite.middelberg.de>, <http://cubox.middelberg.de>).

You shouldn't be afraid of compiling a customized linux kernel, since the most vendor specific linux kernels don't include support for the aufs filesystem. Although docker will run on kernels without aufs, but it will speed-up significantly when aufs support is available.

# Install Docker form the ubuntu Repository

Ubuntu 14.04.1 includes a docker.io package (which is actually version 1.0.1).

    sudo apt-get install lxc aufs-tools cgroup-lite apparmor docker.io

will install the binary, start-up scripts, etc.. But it very likely that the docker service won't start successfully after installing. Usually there is a specific kernel feature not available on which docker depends on.

# See what's missing

Running `/usr/bin/docker -D -d` will give you a clue about the actual reason, why docker refuses to start, but most of the requirements are covered by `lxc-checkconfig`. `lxc-checkconfig` will either check the config of the running kernel accessible via `/proc/config.gz` or will try to read the kernel source's config file form the environment variable `CONFIG`. So 

    CONFIG=/path/to/config /usr/bin/lxc-checkconfig

will be you friend.

# Compile your custom linux kernel

Many vendors publish their (slightly) modified kernel sources for their ARM devices, usually on github and instructions how to install the compiled kernel image.   

   


