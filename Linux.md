##### get PID of process
```bash
pgrep -x ruby
```

##### get exit code of last command
```shell
echo $?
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

##### Output redirection
* stdout 2 file
```shell
#This will cause the ouput of a program to be written to a file.
ls -l > ls-l.txt
```

* stderr 2 file
```shell
#This will cause the stderr ouput of a program to be written to a file.
#A file called 'grep-errors.txt' will be created and it will contain the stderr of the 'grep da *' command.
grep da * 2> grep-errors.txt
```

* stdout 2 stderr
```shell
grep da * 1>&2 
```

* stderr 2 stdout
```shell
grep * 2>&1
```    

* stderr and stdout 2 file
*This will redirect every output of a program to a file. suitable sometimes for cron entries
```shell
rm -f $(find / -name core) &> /dev/null 
```


##### Set default file permissions/ownership
```shell
#set group for directory
chgrp <group> <directory>

#Set setUID bit on directory
#This will ensure that files created in the directory are owned by the group
chmod g+rwxs <directory>

#get ACL 
getfacl /<directory>

#set default permissions ACL
setfacl -d -m g::rwx /<directory>  //set group to rwx default 
```

