Cross compiling with pmbootstrap is easy, but requires obtaining the apk build from alpine using aportgen.

```
$ pmbootstrap init
```

Follow prompts accordingly.

```
$ git clone https://git.libcamera.org/libcamera/libcamera.git/
$ cd libcamera
$ pmbootstrap aportgen --fork-alpine libcamera
$ pmbootstrap build --src=$PWD libcamera --arch armv7 ##(or arm64, or such)
```

And then install the updates with
```
$ pmboostrap sideload --install-key libcamera
```
(--install-key can be dropped after the first installation on the device)
