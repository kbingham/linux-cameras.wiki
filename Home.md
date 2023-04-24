Welcome to the linux-cameras wiki!

## I2C based Sensors supported in Linux / Supportable by libcamera

```
ov5647 : RPi Camera V1
imx219 : RPi Camera V2
imx477 : RPi HQ Camera
imx708 : RPi Camera V3

ov7251 (VGA mono global shutter) Arducam
ov9281 (1280x800 mono global shutter) Arducam, Innomaker, Vision Components
ov2311 (1600x1300 mono global shutter. Arducam.
imx258 (12MPix rolling shutter) Soho Enterprises
imx378 (sibling to imx477) Soho Enterprises
imx290/imx327/imx462 (1080p60 10 or 12bit 60fps rolling shutter). Arducam, Innomaker, Vision Components.
imx519 (16MPix rolling shutter quad Bayer) Arducam
Arducam64 (64MPix rolling shutter quad Bayer) Arducam

Likely any of these : https://www.vision-components.com/wp-content/uploads/2022/04/Flyer_mipi_en_2022_april_web.pdf

```

| Sensor |Resolution| Size (mm, ") | Pixel Size | Total Pixels | Active Pixels | Chip Size (mm) | Framerates      | Pixel rate | Features |
|--------|---------:|:------------:|:----------:|:------------:|:-------------:|:--------------:|:---------------:|:----------:|:---:|
| IMX214 | 13 MP    | 5.867 1/3.06"|  1.12 µm   |              |               |                |                 |            | HDR |
| IMX219 | 8.08 MP  | 4.6,  1/4.0" |  1.12 µm   | 3296 x 2512  | 3280 x 2464   | 5.095 x 4.930  | 1080p60 720p180 | 280 MPix/s |     |
| IMX477 | 12.3 MP  | 7.857, 1/2.3"|  1.55 µm   | 4072 x 3176  | 4056 x 3040   | 7.564 x 5.476  | 4k60 1080p240   |            | DOL-HDR |
| IMX492 | 47 MP    |
| IMX519 | 16 MP    |              | 1.22 µm    |              |               |                |                 |            |     |
| AC:64MP| 64MP     | 9.25, 1/1.7" |            |              | 9152 x 6944   |                | 4k20 1080p60 720p120 | |
| AR0230 | 2MP      | 6.6, 1/2.7"  | 3.0 µm     |              |  1928 x 1088  |                | 1080p60         | 148.5MPix/s    |     |
| ov2685 | 2MP      | .., 1/5"     | 1.75 µm    | 1600 x 1200  |               |  4.454 x 4.014 | 2MP@30FPS, 720p60|    |     |


## Known Devices / Supported Devices

| Sensor | libipa (IPU3/RKISP) | Raspberry Pi | Simple Pipeline  |
|:------:|:-------------------:|:------------:|:----------------:|
| OV5640 |                     |              |                  |
| IMX219 |         ✅          |      ✅      |                  |
| IMX258 |         ✅          |      ✅      |                  |
| IMX283 |         ✅          |      ✅      |                  |
| IMX477 |                     |      ✅      |                  |
| IMX519 |                     |      ✅      |                  |
| IMX708 |                     |      ✅      |                  |

