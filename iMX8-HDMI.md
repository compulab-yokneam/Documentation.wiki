# HDMI
This manual shows how to get HDMI parameters using the CompuLab Yocto Linux:
## Status
<pre>
cat /sys/class/drm/card1-HDMI-A-1/status
</pre>
## Reported Modes
<pre>
cat /sys/class/drm/card1-HDMI-A-1/modes
</pre>
## EDID
<pre>
hexdump -C /sys/class/drm/card1-HDMI-A-1/edid
</pre>
## Current resolution
<pre>
fbset
</pre>
## Boot parameters for a custom HDMI resolution
Follow this instruction:
1. Reboot the device & stop in U-Boot.<br>
2. Issue:<br>
<pre>
env default -a
setenv mmcargs ${mmcargs} '${video}'
setenv video 'video=HDMI-A-1:1280x800@60'
saveenv
boot
</pre>