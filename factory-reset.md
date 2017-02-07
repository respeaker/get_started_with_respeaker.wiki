We can do a factory reset through ssh or serial console. When we are able to access a ssh session or the serial console, just run the following command to do a factory reset:

```
firstboot
```

### Serial console
If you re-program a new Arduino sketch to the ReSpeaker's ATmega32U4, you can get the serial console back by re-programming [the default sketch](https://github.com/respeaker/respeaker_arduino_library/blob/master/examples/pixels_pattern/pixels_pattern.ino)

If you use Windows 10, Linux or macOS, the serial port will be available and no extra driver is required. If you use Windows XP or Windows 7, you can find the drivers from https://github.com/Seeed-Studio/Signed_USB_Serial_Driver and Arduino IDE's drivers.

If, at the worst case, the ATmega32U4 bootloader is broken and the ReSpeaker's OpenWrt can't be accessed through ssh, we can try to recover the bootloader by programming a new bootloader through ICSP interface. See more at https://github.com/respeaker/get_started_with_respeaker/issues/29#issuecomment-277914967

