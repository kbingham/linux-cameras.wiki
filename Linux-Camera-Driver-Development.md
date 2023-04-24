## Required controls

## Recommended developments to consider in drivers

[media: i2c: imx290: Use V4L2 subdev active state](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/drivers/media/i2c/imx290.c?id=a2514b9a634ac0a2cfbc329822b8fb58ffe23a80)
 demonstrates conversion to the V4L2 subdev active state


## IMX519
Arducam have two different drivers with different speeds (also with and without PDAF support)
 - IMX519 130MHz: https://github.com/raspberrypi/linux/blob/rpi-5.15.y/drivers/media/i2c/imx519.c
 - IMX519 104MHz: https://github.com/raspberrypi/linux/blob/rpi-6.1.y/drivers/media/i2c/imx519.c
 - Patch to update: https://github.com/raspberrypi/linux/commit/642dc9a19adafa282a17ac62888a154976e9752e

## CCS support
