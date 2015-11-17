This tutorial covers some aspects about compiling your own Linux kernel for your ARM device. Most Linux distributions for the PC/x86 platform maintain a Linux kernel which supports a broad range of hardware devices, so it has become very unlikely that you need to compile your own kernel from source. For the ARM platform the linux kernel is provided by the board/SoC manufacturer. In some cases these kernels include a minimal set of features and device drivers only.

Beside of this you may want to include a specific feature set which is provided as a patchset to the kernel sources only, like [enhanced security](https://grsecurity.net/) or [realtime capabilities](https://rt.wiki.kernel.org/index.php/Main_Page).

Some use cases impose special requirements, e.g. you prefer to switch off loadable kernel modules support in security relevant environments and build a monolitic kernel instead. Or you have to cope with restricted resources and need to build a very tiny kernel image.

Recent ARM devices have become quite powerful, so I prefer to compile the kernel on the target device directly instead of cross compiling (which adds some extra level of comlexity).
 
# Kernel components
The Linux kernel consits of the following components:
 
- Kernel image
- Device tree binary
- Kernel modules
- Device firmware
- C header files

Theses components are build out of the kernel sources with the help of the `make` utility.  

# Download kernel sources

The site [www.kernel.org](www.kernel.org) offers the mainline Linux kernel sources for download, e.g.:

    curl -sSL https://cdn.kernel.org/pub/linux/kernel/v4.x/linux-4.3.tar.xz | unxz | tar -xvf -

You can get the most recent releases there, but only a few ARM devices are able to boot a mainline kernel out of the box, and even if they have successfully started linux, it is very likely that some devices still lack of support, e.g. graphics acceleration. 

To get a kernel with extensive support for your ARM board, you need to fetch the kernel sources provided by the board vendor. In most cases these sources contain additional patches to a kernel with long term support. Today many vendors use [github](https://github.com/) to provide and manage their kernel sources, which makes it very easy to add back own contributions. 
Ususally the vendors organize the kernel sources for specific boards in designated github branches:

|   Board | 3.0 | 3.8 | 3.10 | 3.14 | 4.2 | 4.3 |
| -------:|----:|----:|-----:|-----:|----:|----:|
| Utilite | [master](https://github.com/utilite-computer/linux-kernel-3.0/) |     | [utilite/devel](https://github.com/utilite-computer/linux-kernel) | [3.14-1.0.x-mx6-sr](https://github.com/umiddelb/linux-fslc) |     |     |
| CuBox-i |     |     |[linux-linaro-lsk-3.10.42-mx6](https://github.com/SolidRun/linux-imx6-3.14)      | [3.14-1.0.x-mx6-sr](https://github.com/SolidRun/linux-fslc.git) | mainline | mainline |
RaspberryPi
RaspberryPi2
ODROID C1(+)
ODROID U3
ODROID XU3/4   


creates a copy of the sources code repository and checks out a specific banch.       

git clone --depth 1 ----single-branch -b <branch> <URL to the repository>


# Prepare your build environment
## make gcc-5 your default compiler
## Become familiar with u-boot
## Use docker to manage your build environment 

# Build your custom kernel
## Download sources
## Generate a default configuration 
## modify kernel configuration
### .config file
### /proc/config.gz
### make savedefconfig
## make
## install
u-boot
## Rebooting into the test kernel
## Make the test kernel your default kernel
Always keep a well known kernel aside

# Board / SoC Device specific steps
## kernel sources
## default config
## device tree binary
## installation

# Advanced

# Mix in your custom kernel to a board specific ARM image/distribution 
# openwrt
# ipfire

# Contributing to a project
## Introduction to git
## Fork a repository
## Clone a branch
## Apply your modifications
## Patching kernel sources
### aufs
## Commit your changes
## Push your changes
## Composing a pull request
### sign

# common pitfalls
## unable to load modules / forgot to run make clean / local extension / naming confilcts
## Where has eth0 gone?