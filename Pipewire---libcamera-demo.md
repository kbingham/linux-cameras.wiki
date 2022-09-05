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