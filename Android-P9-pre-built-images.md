# Android P9 pre-built images #

## Pre-built image  ##
* [`ucm-imx8m-mini`](https://drive.google.com/drive/folders/1KZTYyjUsCO0yiH4JMUylS3OS1AZhTpGX)

## Create Android P9 SD-Card ##
From now we assume the device name of the SD card on your Linux PC is `/dev/sdX`.

:warning: It is up to the user to figure out what the real device node name is.

* Clean up the uSD card:
<pre>
sudo dd if=/dev/zero of=/dev/sdX bs=1M count=16
sudo partprobe /dev/sdX
</pre>

* Deploy the image onto the uSD card:
<pre>
xz -dc /path/to/android.p9.8G.img.xz | sudo dd of=/dev/sdX bs=1M status=progress
</pre>

## Boot from the SD-card ##
* `ucm-imx8m-mini`
1. Insert the prepared SD card into micro-SD socket P23
2. Power on the board
3. Press and hold SW6 (RESET) and SW7 (ALT_BOOT) buttons
4. Release SW6 and then SW7