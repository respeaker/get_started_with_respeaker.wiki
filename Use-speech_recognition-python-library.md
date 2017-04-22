> Please use a sd card as extroot to provide enough storage, see https://github.com/respeaker/get_started_with_respeaker/blob/master/QuickStart.md#use-sd-card-to-extend-storage

[Speech recognition module for Python](https://github.com/Uberi/speech_recognition) is a very useful library to test a variety of Speech To Text (STT) engines:

* [CMU Sphinx](http://cmusphinx.sourceforge.net/wiki/) (works offline)
* Google Speech Recognition
* [Wit.ai](https://wit.ai/)
* [Microsoft Bing Voice Recognition](https://www.microsoft.com/cognitive-services/en-us/speech-api)
* [api.ai](https://api.ai/)
* [Houndify API](https://houndify.com/)
* [IBM Speech to Text](http://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/speech-to-text.html)

For ReSpeaker, you can install it by typing

```
pip install https://github.com/xiongyihui/speech_recognition/archive/respeaker-lite.zip
```

The package removed some unused files and is fit for ReSpeaker's limited storage.
