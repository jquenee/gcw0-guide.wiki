# Create system and data image backup
TODO
# Create image internal SD backup
* Plug external SD Card
* Create the image
```
ssh root@10.1.1.2
dd if=/dev/mmcblk0 | gzip -c > /media/<SD-external>/gcw0-internal-sd.img.gz
```
Restore the image
```
ssh root@10.1.1.2
cd /media/<SD-external>/
gunzip -c gcw0-internal-sd.img.gz | dd of=/dev/mmcblk0
```