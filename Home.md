Welcome to Respeaker wiki!

##Hardware
![top view](https://github.com/respeaker/get_started_with_respeaker/raw/master/top.png)
![bottom view](https://github.com/respeaker/get_started_with_respeaker/raw/master/bottom.png)
###Schematic
[Respeaker Core v1.0 alpha1 sch](https://github.com/respeaker/get_started_with_respeaker/raw/master/Respeaker%20Core%20v1.0%20alpha1%20sch.pdf)
###Component Layout
[Top Layer](https://github.com/respeaker/get_started_with_respeaker/raw/master/Respeaker%20Core%20v1.0%20alpha1_component%20TOP.pdf)


[Bottom Layer](https://github.com/respeaker/get_started_with_respeaker/raw/master/Respeaker%20Core%20v1.0%20alpha1_component%20BOTTOM.pdf)
## Serial console
+ baudrate: 57600
+ [driver for windows xp/7/8](https://github.com/respeaker/get_started_with_respeaker/raw/master/serial.inf)
+ terminal app - on windows, [putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) is recommended. on linux/mac, use `screen /dev/xxx 57600`


## Record & play
```
arecord -M -f S16_LE -r 16000 -c 1 /tmp/sample.wav   # record audio with 16000 sample rate, 16 bit width, 1 channel
aplay -M /tmp/sample.wav  # play wav audio
madplay music.mp3         # play mp3 audio
```

