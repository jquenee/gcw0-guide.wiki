# TODO: Step by step
Build jzboot
```
git clone https://github.com/opendingux/jzboot
cd jzboot
make 
```
Build UIBoot in STAGE1 mode
```
export PATH=/opt/gcw0-toolchain/usr/bin/:$PATH
git clone https://github.com/gcwnow/UBIBoot.git
cd UBIBoot
make ARCH=mips CROSS_COMPILE=mipsel-gcw0-linux-uclibc- CONFIG=gcw0 STAGE1_ONLY=y
```
- Hardcode the kernel's command line in the kernel menuconfig: Kernel
hacking -> mips Debugging -> Built-in kernel command line, and set the
command line to "root=/dev/mmcblk0p1 rootfstype=vfat rootwait ro
init=/mininit-syspart". (for external SD replace mmcblk0p1 with
mmcblk1p1)
- When all of that is built, you can boot the kernel from USB by
running "sudo jzboot ubiboot-stage1.bin vmlinuz.bin devicetree.dtb".
Note that sometimes it doesn't work and you need to retry the command.
If the devicetree is built-in you don't need to append the DTB file to
the command line.