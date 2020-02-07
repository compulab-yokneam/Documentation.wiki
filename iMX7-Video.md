# Table of Contents
1. [Rotation](#imx7-console-rotation)
2. [Reported Modes](#Reported-Modes)
3. [Current resolution](#Current-resolution)
4. [Boot Parameters](#Boot-parameters-for-supported-display-modes)

## `imx7` console rotation
* kernel config
<pre>
CONFIG_FRAMEBUFFER_CONSOLE_ROTATION=y
</pre>
* kernel boot parameter must have this: 
<pre>
fbcon=rotate:1
</pre>
For more details about the fbcon parameters refer to:
[https://www.kernel.org/doc/Documentation/fb/fbcon.txt](https://www.kernel.org/doc/Documentation/fb/fbcon.txt)

* xorg.conf
<pre>
Section "Device"
    Identifier  "Kernel Framebuffer Device"
    Driver      "fbdev"
    Option      "fbdev" "/dev/fb0"
    Option      "Rotate" "CW"
EndSection

Section "ServerFlags"
    Option "BlankTime"  "0"
    Option "StandbyTime"  "0"
    Option "SuspendTime"  "0"
    Option "OffTime"  "0"
EndSection
</pre>
* weston.ini
<pre>
...
[output]
name=fbdev
transform=90
...
</pre>
## Reported Modes
<pre>
cat /sys/class/graphics/fb0/modes
</pre>
## Current resolution
<pre>
fbset
</pre>
## Boot parameters for supported display modes
### Supported display modes:
* **dvi1280x720** - 1280X720 DVI.
* **dvi1280x1024** - 1280X1024 DVI.
* **dvi1920x1080** - 1920X1080 DVI.
* **dvi1024x768** or dvi (default) - 1024X768 DVI.
### Follow this procedure in order to set a supported mode, for instance a maximum available 1920x1080:
1. Reboot the device & stop in U-Boot.<br>
2. Issue:<br>
<pre>
env default -a
setenv displaytype dvi1920x1080
saveenv
</pre>