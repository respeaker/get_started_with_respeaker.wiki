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

## Connect to the Internet
+ Connect your smart phone/laptop to a Wi-Fi named LinkIt_Smart _xxxxxx and visit 192.168.100.1. After setting a password of respeaker and logining in, you need to select station mode, select a Wi-Fi network and enter the password as the following picture.


![Station mode setting.jpg](http://upload-images.jianshu.io/upload_images/2520252-f777eb4996096c91.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## Record & play
```
arecord -M -f S16_LE -r 16000 -c 1 --buffer-size=204800 -v /tmp/sample.wav   # record audio with 16000 sample rate, 16 bit width, 1 channel
aplay -M /tmp/sample.wav --buffer-size=204800 -v  # play wav audio
madplay music.mp3         # play mp3 audio
```


## Play music with Airplay/DLNA
+ With Airplay/DLNA, you can stream music to respeaker. 
+ To use Airplay/DLNA, you need to connect respeaker and your smart phone to the same Wi-Fi network.


###Use Airplay
+ On your iOS device, swipe up from the bottom of your screen to open Control Center.
+ Tap AirPlay.
+ Select "Shairport Sync on mylinkit", and play music on your iOS device.

![](http://upload-images.jianshu.io/upload_images/2520252-0ce6392d67e529a8.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
+ Connect your headphone to respeaker,  then you can enjoy the music now. 


##Speech to text
+ [This](https://github.com/respeaker/microsoft_cognitive_services) is a python example to use Microsoft cognitive services, you can copy it to respeaker. 

`$ git clone https://github.com/respeaker/microsoft_cognitive_services.git`
+ Get a API key from [Microsoft](https://www.microsoft.com/cognitive-services/en-us/speech-api) and add it to those scripts.
![](http://upload-images.jianshu.io/upload_images/2520252-2c390cb73fa789f2.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
+ Install required package.

`$ pip install monotonic`
+ Read audio from microphone.

`$ python bing_stt_with_vad.py`

![](http://upload-images.jianshu.io/upload_images/2520252-ec3c85ffa796ec64.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
+ Recognize audio from file (16000 sample rate, 1 channel).

`$ python bing_recognizer.py`

![](http://upload-images.jianshu.io/upload_images/2520252-f994108c185df1d1.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)