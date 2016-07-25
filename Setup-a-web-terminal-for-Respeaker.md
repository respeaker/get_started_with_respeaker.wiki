We use [pyxterm](https://github.com/respeaker/pyxterm) to get a web terminal for Respeaker.

### Requirements
+ [Tornado](https://github.com/respeaker/get_started_with_respeaker/tree/master/files/usr/lib/python2.7/site-packages) - copy `site-packages` folder to `/usr/lib/python2.7`

### Get started
```
git clone https://github.com/respeaker/pyxterm /tmp/pyxterm  # files in /tmp will be lost after reboot, copy to sdcard to save it
cd /tmp/pyxterm/pyxterm
python pyxterm.py --auth_type=none --host=192.168.100.1 /bin/sh  # replace the ip with yours

```