We can do a factory reset through ssh or serial console. When we are able to access a ssh session or the serial console, just run the following command to do a factory reset:

```
firstboot
```

### Serial console
If you re-program a new Arduino sketch to the ReSpeaker's ATmega32U4, you can get the serial console back by re-programming [the default sketch](https://github.com/respeaker/respeaker_arduino_library/blob/master/examples/pixels_pattern/pixels_pattern.ino)

#### Install drivers
1. Windows 10, Linux or macOS

   the serial port will be available and no extra driver is required.

2. Windows XP/Vista/7

  Get ReSpeaker's drivers from https://github.com/Seeed-Studio/Signed_USB_Serial_Driver and Arduino IDE's drivers.


#### If ATmega32U4 bootloader is broken :(
1. Wi-Fi connection is available

  Get it back through OpenWrt, run:
  ````
  /etc/init.d/mopidy stop  # stop mopidy if it's running, mopidy-hallo plugin will use SPI
  /etc/init.d/alexa stop      # stop alexa if it's running
  mt7688_pinmux set ephy gpio
  cd /etc/arduino
  avrdude -c linuxgpio -p m32u4 -e -U lfuse:w:0xFF:m -U hfuse:w:0xD8:m -U efuse:w:0xCB:m \
  -U flash:w:Caterina-ReSpeaker.hex -u -U lock:w:0xEF:m
  ```

2. the worst case - re-program a new bootloader via ICSP pins

  Go to see https://github.com/respeaker/get_started_with_respeaker/issues/29#issuecomment-277914967

