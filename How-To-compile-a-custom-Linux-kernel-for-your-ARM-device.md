How-To compile a custom Linux kernel for your ARM device

# What makes the ARM world so different then the x86 world? 

# Why compile a custom kernel
## Include support for a certain device / feature
## Adapt to a specific enhancement (patchset)
### Security(https://grsecurity.net/)
### Realtime(https://rt.wiki.kernel.org/index.php/Main_Page)
## Adapt to a special purpose
### tiny kernel
### monolitic kernel
 
# Kernel parts
## Kernel image
## Kernel modules
## Device tree binary

# Download Kernel sources
## Mainline Linux kernel sources
## Vendor specific kernel sources
### Long Term Support
### Manufacturer specific patchesets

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
## Rebooting into the test kernel
## Make the test kernel your default kernel
Always keep a well known kernel aside

# Device specific steps
## kernel sources
## default config
## device tree binary
## installation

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