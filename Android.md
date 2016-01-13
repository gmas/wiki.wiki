## Fastboot flash&boot recovery
```
#boot into bootloader
adb reboot-bootloader

#boot recovery img
fastboot boot twrp-shamu.img

#flash original imgs
fastboot flash bootloader bootloader.img
fastboot flash radio radio.img
fastboot flash recovery recovery.img
fastboot flash boot boot.img
fastboot flash system system.img
#maybe
fastboot flash cache cache.img
fastboot flash userdata userdata.img
```

