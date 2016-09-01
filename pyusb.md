When using [pyusb](https://github.com/walac/pyusb) on OpenWrt MIPS platforms such as ReSpeaker, it will not work and report a error:

```
  File "/usr/lib/python2.7/site-packages/usb/core.py", line 1263, in find
    raise NoBackendError('No backend available')
usb.core.NoBackendError: No backend available
```

It's because [`ctypes.util.find_library` doesn't work on OpenWrt MIPS platforms](https://dev.openwrt.org/ticket/20123).
Please use [the fixed version of pyusb](https://github.com/respeaker/pyusb).

```
pip install https://github.com/respeaker/pyusb/archive/master.zip
```
