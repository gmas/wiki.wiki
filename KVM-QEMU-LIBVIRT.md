### Setup bridge on host
```
cat >/etc/netplan/01-netcfg.yaml <<EOF
network:
  version: 2
  ethernets:
    enp5s0:
      dhcp4: no
  bridges:
    br0:
      dhcp4: yes
      interfaces:
        - enp5s0
EOF
```

### Prepare VM disk
```
wget https://cloud-images.ubuntu.com/releases/18.04/release/ubuntu-18.04-server-cloudimg-amd64.img
qemu-img convert -O qcow2 ubuntu-18.04-server-cloudimg-amd64.img \
  ubuntu-18.04-server-VM-disk.qcow2
qemu-img resize ubuntu-18.04-server-VM-disk.qcow2 20G
```

### Generate cloud-config img
```
cat >my-user-data <<EOF
#cloud-config
chpasswd:
  list: |
    ubuntu:passw0rd
  expire: False
users:
  - default
  - name: gmas
    ssh-authorized-keys:
      - ssh-rsa AAAA..... gmas@Georges-MacBook-Pro.local
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: sudo
    shell: /bin/bash
EOF

cloud-localds config.img my-user-data
```

### Boot new VM
```
virt-install --name ubuntu-test --ram 2048 --vcpus=2 \
  --os-type=linux --os-variant=ubuntu18.04 \
  --disk ubuntu-18.04-server-VM-disk.qcow2,bus=virtio \
  --disk config.img,device=cdrom \
  --graphics none --import
```