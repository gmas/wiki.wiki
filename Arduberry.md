### Writing compiled sketch
```shell
avrdude -C/usr/share/arduino/hardware/tools/avrdude.conf -v -patmega328p -cgpio \ 
-P/dev/ttyAMA0 -b57600 -Uflash:w:/tmp/build6131642952879015109.tmp/serial_test.cpp.hex
```