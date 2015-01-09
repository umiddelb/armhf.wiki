# Synopsis
This How-To describes useful things if you want to run [docker](https://www.docker.com/) on the ARMv7 based devices. I don't aim to compete with existing tutorials, they do all a great job. But you shouldn't expect to run the examples mentioned in these tutorials on you arm device. At the end you should be able to run the examples in a slightly modified way. 

# Before you start

I'm running ubuntu 14.04.1 on my ARMv7 based devices, which makes it easier to install and run docker. If you prefer to run a different linux flavor, you might experience little deviations (package naming, etc.). I've created my ubuntu userland once from scratch and use it among the different devices. Porting ubuntu to a different device means re-using the userland and compiling/replacing the vendor specific kernel and bootloader. I regularly push my install images to my dropbox (<http://utilite.middelberg.de>, <http://cubox.middelberg.de>).

You shouldn't be afraid of compiling a customized linux kernel, since the most vendor specific linux kernels don't include support for the aufs filesystem. Although docker will run on kernels without aufs, but it will speed-up significantly when aufs support is available.

   


