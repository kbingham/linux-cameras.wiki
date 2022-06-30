# Gstreamer with libcamera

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
