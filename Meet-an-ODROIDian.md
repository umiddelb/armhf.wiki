### Please tell me a little about yourself.
I'm living in Hamburg, Germany together with my wife and my two children. I'm 45 and working for a german newspaper publisher. 

### How did you get started with computers?
My first computer was an AtariST 1040, where I learned programming (Pascal, MODULA 2, C, M86k Assembler). I was lucky to work with an Acron Archimedes A3000, which was lightyears ahead of everything else I had access to at that time. On university, I was really happy finding a bunch of brand new NeXT Cubes and NeXT Stations the computer science department has bought recently.

### What attracted you to the ODROID platform?
The ODROID C1 wasn't the first ARM device I've tried. Compared to the Raspberry Pi, you'll get a much better performance. Compared to the imx6 based devices, you'll experience a vivid user community and a very responsive support. The HARDKERNEL developers are open minded to contributions coming from the community, which makes it easy to integrate custom projects like Docker into the mainstream. And I'm curious to see what ODROID device will be announced next. 

### How do you use your ODROIDs?

Currently I have a C1 only. I'm using it for developing and for things like home automation with openHAB. I want to use it as a private syncing device together with OwnCloud in the future (first I need to enable cryptodev support for offloading TLS/AES). I'm about to buy a C1+ and the audio board as a replacement for my CD player and a XU4 for developing purposes as well. Tools like Docker help you to move workload between different devices easily, so may be I'll move the OwnCloud service to the XU4, once I've managed to get Docker up and running there.

### You are very knowledgeable about Linux, especially kernels. How did you become so proficient?
I've started to use Linux in 1994, two years later I worked as a system administrator at our university research group and started system administration by reading [this book](http://shop.oreilly.com/product/9780596003432.do). At that time compiling your own Linux kernel was quite a usual task. I continued to work as an admin for a couple of years, but today I run Linux for my private purposes only. On the PC platform, there is almost no need to compile a custom Linux kernel anymore, the distribution maintainers/vendors are doing this job for you. When I started to work with ARM based Linux devices in 2013, I remembered the time when I had my first lessons in Linux. Today there is a lot of helpful resources available online (it's very likely that someone else has raised your specific question before). 

### Which ODROID is your favourite?
Hm, I haven't worked with the U3 which most of the people will name as their favourite ODROID board. The XU4 has a very interesting price/performance ratio, but I'd love to see a 64bit ARMv8 ODROID board (see question #9). 

### Are you involved with any other computer projects unrelated to the ODROID?
I discovered Docker as a very fascinating way how to develop, deploy and operate applications, but saw the lack of support for ARM based devices. So I started among others to port Docker on ARM and I wrote down all the necessary steps to do this in my [github wiki](https://github.com/umiddelb/armhf/wiki). This gives other interested people the chance to repeat these steps with their own boards which I prefer in favour of issuing (and maintaining!) custom images. I really like the idea of running Linux on this small ARM boxes due to the power consumption vs performance ratio. Especially in small environments, an ARM based Linux Server will offer more then enough performance. So I will continue writing down interesting things about Linux on ARM (just in case I need to remember how I did this particular thing :). 

### What hobbies and interests do you have aside from computers?
Sports: I'm really keen on doing windsurfing, like my whole family. I like riding my bicycle (instead of using a car) and I love to go for jogging.
 
### What type of hardware innovations would you like to see for future Hardkernel boards?
I'm certainly not the first one asking for this, but a fanless ARMv8/AArch64 board supporting more then 2 GB of RAM, SATA port or independent USB3 ports and mainline linux kernel hardware support would be really cool.

### What advice do you have for someone want to learn more about programming and/or hardware?
Start reading good books, set-up up your own Linux box, start learning python or java, start your own project by modifying/extending existing ones, get familiar with github, ...  There is a lot of [excellent MOOCs](https://www.google.de/webhp?ion=1&espv=2&ie=UTF-8#q=mooc%20programming) covering a vast variety of different topics.