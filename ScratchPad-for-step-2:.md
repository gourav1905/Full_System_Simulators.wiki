## Connecting via telnet
* To escape use escape chars ctrl + ] (^]) and then quit

> Exit from m5term $m5 exit

> Use m5term instead of telnet, though a bit similar but functionally m5term is better

#### Running a script automatically
* Add the benchmarks binary to the disk img
* create a .rcS script and pass it

#### Running a script mannually
* To Add Files to the disk image

>  cd full_system_images/disks 

> mkdir tempmountdir 

> sudo /bin/mount -o loop,offset=32256 arm-ubuntu-natty-headless.img tempmountdir

> cd tempmountdir

* Unmount prior to using the modified 