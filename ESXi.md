#### fix VMDK exported from VBox desktop 
```
# ssh into ESXi
vmkfstools -i "/vmfs/volumes/datastore1/PIAF/PIAF*.vmdk" "/vmfs/volumes/datastore1/PIAF/PIAF_vmware.vmdk" -d thin
```