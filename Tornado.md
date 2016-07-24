[The Tornado package](https://github.com/respeaker/get_started_with_respeaker/tree/master/files/usr/lib/python2.7/site-packages) is from [we-io](https://github.com/nodesign/weio/tree/master/openWrt/files/usr/lib/python2.7/site-packages)

As to install the Tornado through pip requires compile toolchain which is not available on Respeaker, so we use a pre-compiled version. To use it, copy [site-packages](https://github.com/respeaker/get_started_with_respeaker/tree/master/files/usr/lib/python2.7/site-packages) to `/usr/lib/python2.7`

```
cp -R site-packages /usr/lib/python2.7/
```
