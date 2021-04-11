## Create encrypted LVM
### Shrink RAID1 array
Activate rescue and reset

Enable md and assemble arrays
```shell
cp /etc/mdadm/mdadm.conf /etc/mdadm/mdadm.conf_orig
mdadm --examine --scan >> /etc/mdadm/mdadm.conf
mdadm -A --scan
mdadm --detail /dev/md2
```

Shrink array, FS, partition
```shell
e2fsck -f /dev/md2
# resize fs to 24GB (25GB - 1GB)
resize2fs /dev/md2 24G
# resize array to 25G
mdadm --grow /dev/md2 --size=26214400
# grow fs to max available on md2
resize2fs /dev/md2
# remove one drive from array
mdadm /dev/md2 --fail /dev/nvme0n1p3
# resize underlying partition
parted /dev/nvme0n1
# resizepart 3 62G
```

Restart and re-add drive to array
```shell
mdadm -a /dev/md2 /dev/nvme0n1p3
```