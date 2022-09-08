These are /my/ notes for building the Pi/IPU3 Pipewire<->libcamera demo at ELCE Dublin 2022.
If you're reading these, then they are really raw, and require various bits of machinery and patches that aren't yet easy to document.

## Raspberry Pi:

### Install libcamera

Detailed elsewhere, make sure this is done before pipewire

### Install pipewire

* Build and install the latest pipewire, with a systemd service to run on boot.
```
meson builddir -Dsystemd-system-service=enabled
ninja -C builddir
sudo ninja -C builddir install
sudo reboot
```


### Build chromium (not on the RPi)

Start a clean checkout of Chromium to be sure. (What's a few 'more' gigabytes anyway)

(This relies upon internal scripts provided by RPi).
`sudo apt-get install libarchive-tools` (Needed for bsdtar) ?

Hack out the google api keys for the genargs scripts

* Check gn args : "rtc_use_pipewire=true rtc_link_pipewire=true" (and also use_glib=true, enable_nacl=false)
  - is_debug=false --- Prevents building a 100GB output directory.

`patchmake.sh --builddeps v104.0.5112.27_libcamera_1.3.patch`

`autoninja -C out/armv7-bullseye-ozone-rel chrome`

 ... wait 1.5 hours ...

`autoninja -C out/armv7-bullseye-ozone-rel "chrome/installer/linux:beta_deb"`



### Pipewire testing

`gst-launch-1.0 pipewiresink`

`builddir/src/examples/video-play`


