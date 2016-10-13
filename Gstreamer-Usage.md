+ playbin
```
gst-launch-1.0 playbin uri=https://www.sounddogs.com/sound-effects/2220/mp3/403100_SOUNDDOGS__tr.mp3
gst-launch-1.0 playbin uri=file:///path/to/music.mp3
```

+ filesrc
```
gst-launch-1.0 filesrc location=/path/to/music.mp3 ! decodebin ! alsasink
gst-launch-1.0 filesrc location=/path/to/music.mp3 ! mad ! alsasink
```

+ souphttpsrc
```
gst-launch-1.0 souphttpsrc location="http://www.sounddogs.com/sound-effects/2220/mp3/403100_SOUNDDOGS__tr.mp3" ! decodebin ! alsasink
```

+ alsasink
```
gst-launch-1.0 filesrc location=/path/to/music.mp3 ! decodebin ! alsasink device=plughw:1,0
```

