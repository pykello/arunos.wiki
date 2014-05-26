Welcome to the arunos wiki!

Raspberry Pi Diary
==================

Serial pins: Black-White-Green. Red is not attached.

To connect to serial console:

    [hadi@localhost Downloads]$ sudo setserial /dev/ttyUSB0 spd_normal
    Cannot set serial info: Inappropriate ioctl for device
    [hadi@localhost Downloads]$ sudo gtkterm --port /dev/ttyUSB0 --speed 115200 
