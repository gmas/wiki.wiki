#### Processes
* get PID of process
```bash
pgrep -x ruby
```

* get exit code of last command
```shell
echo $?
```

* get number of threads per process
```bash
ps -L -p$(pgrep -x ruby)
```

##### USB 
* mount USB with write rights
```bash
mount -o gid=users,fmask=113,dmask=002 /dev/sda1 /mnt/usbstick
```

##### Redirection to file
* stdout 2 file
```shell
#This will cause the output of a program to be written to a file.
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

##### Decompress/compress on the fly
```shell
# unzip -p outputs uncompressed data to pipe(stdout)
# gzip -c takes data from stdin and outputs compressed data to stdout
unzip -p original.sql.zip | head -n 20 | gzip -c  > test.sql.gz
```

### Environment 
* print environment
    `printenv`

* Run program in custom environment    
    ```shell
    #start with empty env
    env -i <CMD>
    # or simply
    env - <CMD>
    #remove var from env
    env -u <ENV_VAR> <CMD>
    ```

### SSH tunneling
```
$ cat .ssh/config

Host host-a
  User your_username
  Hostname 10.0.0.5

Host host_b
  User your_username
  Hostname 192.168.0.1
  Port 22
  ProxyCommand ssh -q -W %h:%p host-a
```
`ssh host_b` will first connect to host-a in the background (through ProxyCommand) and start the SSH session to host-b

### clone SD card
```
sudo dd if=/dev/mmcblk0 of=./kodi.img bs=1024 status=progress
# get partition size (could be smaller than total SD capacity)
sudo parted -s kodi.img -- unit KiB print
# count == partition size
dd if=./kodi.img of=kodi-4gb.img bs=1024 count=3721216 status=progress
```