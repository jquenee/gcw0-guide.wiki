# Create mbr, system and data image backup
* Plug external SD Card (named GCW0 in our example)
* Log in ssh to gcw0 device
```
ssh root@10.1.1.2
```
* Check the partition structure
```
fdisk -l /dev/mmcblk0
fdisk -l /dev/mmcblk0p1
fdisk -l /dev/mmcblk0p2
```
* Check how the partitions are mounted
```
mount
```
* Create mbr image (boot sector)
```
dd if=/dev/mmcblk0 of=/media/GCW0/mbr.bin bs=512 count=1
```
* Create system image (kernel + drivers + root file system)
```
du -h /boot # to figure out what must be the count value in dd command
rm /media/GCW0/system.bin
dd if=/dev/mmcblk0p1 of=/media/GCW0/system.bin bs=1M count=72
```
* Create data image (user space storage)
```
du -h /media/data # to figure out what must be the count value in dd command
rm /media/GCW0/data.bin
dd if=/dev/mmcblk0p2 of=/media/GCW0/data.bin bs=1M count=189
```
* Check metadata info
```
file /media/GCW0/mbr.bin
file /media/GCW0/system.bin
file /media/GCW0/data.bin
```
# Create full image internal SD backup
* Plug external SD Card (named GCW0 in our example)
* Create the image
```
ssh root@10.1.1.2
dd if=/dev/mmcblk0 | gzip -c > /media/GCW0/gcw0-internal-sd.img.gz
```
Restore the image
```
ssh root@10.1.1.2
cd /media/GCW0/
gunzip -c gcw0-internal-sd.img.gz | dd of=/dev/mmcblk0
```