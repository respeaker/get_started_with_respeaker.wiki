If SD card is not mounted automatically on OpenWrt of ReSpeaker, please try to reload the `mtk_sd` kernel module by running:

```
rmmod mtk_sd
insmod mtk_sd
```