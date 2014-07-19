##### get PID of process
```bash
pgrep -x ruby
```

##### get number of threads per process
```bash
ps -L -p$(pgrep -x ruby)
```

##### mount USB with write rights
```bash
mount -o gid=users,fmask=113,dmask=002 /dev/sda1 /mnt/usbstick
```

##### ARCH: ignore kernel package when upgrading:
```bash
#/etc/pacman.conf
IgnorePkg   = linux
```
