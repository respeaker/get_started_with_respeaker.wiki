+ Factory reset

  open the serial console or a ssh session and run `firstboot`. [More detail](https://github.com/respeaker/get_started_with_respeaker/wiki/factory-reset)

+ Failed to run Alexa with error `IOError: [Errno -9998] Invalid number of channels`

  There is another application or alexa instance using the audio input device. Run `/etc/init.d/alexa stop` and `/etc/init.d/mopidy stop` to stop them. To disable mopidy to startup, run `/etc/init.d/mopidy disable`.

+ Got SD card warning message `Volume was not properly unmounted. Some data may be corrupt. Please run fsck`

  If the files on the SD card are fine, ignore it. Otherwise, try to format it with [sd card formatter](https://www.sdcard.org/downloads/formatter_4/).
