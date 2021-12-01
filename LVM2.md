### Add LVM cache pool
```
vgextend ipfs /dev/nvme0n1
vgextend ipfs /dev/nvme1n1
vgextend ipfs /dev/sdb

lvcreate -L 1368G -n cache ipfs /dev/nvme0n1 /dev/nvme1n1 /dev/sdb

# chunksize depends on size
# potential problem un-caching logical volumes when the cache data chunk size is over 1MiB 
# https://marc.info/?l=linux-lvm&m=152948734523317&w=2
lvconvert --type cache --cachepool ipfs/cache --chunksize 1440k ipfs/data

lvchange --cachemode writeback ipfs/data
```