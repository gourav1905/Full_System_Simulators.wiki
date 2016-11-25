## Connecting via telnet
* To escape use escape chars ctrl + ] (^]) and then quit

#### Running a script automatically

#### Running a script mannually
* To Add Files to the disk image

>  cd full_system_images/disks 

> mkdir tempmountdir 

> sudo /bin/mount -o loop,offset=32256 arm-ubuntu-natty-headless.img tempmountdir

> cd tempmountdir

* Unmount prior to using the modified 