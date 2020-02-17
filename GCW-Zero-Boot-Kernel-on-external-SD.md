TODO: Step by step

- build jzboot (https://github.com/opendingux/jzboot)
- build UBIBoot in STAGE1 mode (STAGE1_ONLY=y CONFIG=gcw0 make)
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