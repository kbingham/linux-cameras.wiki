## Pipeline negotiation

If your pipeline fails to negotiate, use gst-validate-1.0 in place of gst-launch-1.0 for more information.

## Measure framerate from the camara

`gst-launch-1.0 libcamerasrc ! fpsdisplaysink video-sink=fakesink text-overlay=false -v`



## Multiple streams:
 (Not fully tested/guaranteed)

```
pi@mercury:~ $ cat multistream.sh
#!/bin/sh

export GST_DEBUG=5
export GST_DEBUG_FILE=multistream.log

gst-launch-1.0 \
	libcamerasrc name=src \
		src.src ! queue ! videoconvert ! autovideosink \
		src.src_0 ! queue ! videoconvert ! autovideosink
```


## RTP Streaming

Test with videotestsrc (courtesy of Triodes on #libcamera)
```
gst-launch-1.0 -vvvv \
	videotestsrc pattern=ball ! \
	'video/x-raw,width=1920,height=1080,framerate=30/1,format=NV12' ! \
	v4l2h264enc ! 'video/x-h264,level=(string)4.2,profile=baseline' ! \
	rtph264pay config-interval=-1 aggregate-mode=zero-latency ! \
	udpsink host=127.0.0.1 port=8004
```

And then with libcamerasrc
```
gst-launch-1.0 -vvvv \
	libcamerasrc camera-name="/base/soc/i2c0mux/i2c\@1/imx519\@1a" ! \
	'video/x-raw,width=1920,height=1080,framerate=30/1,format=NV12' ! \
	v4l2convert ! v4l2h264enc ! 'video/x-h264,level=(string)4.2,profile=baseline' ! \
	rtph264pay aggregate-mode=zero-latency config-interval=-1 ! \
	udpsink host=127.0.0.1 port=8004
```