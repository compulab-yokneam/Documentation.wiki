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
## Video Parameter
The format is: 
<pre>
video=<conn>:<xres>x<yres>[M][R][-<bpp>][@<refresh>][i][m][eDd]
</pre>
* <conn>: Connector, e.g. DVI-I-1, see /sys/class/drm/ for available connectors
* <xres> x <yres>: resolution
* M: compute a CVT mode?
* R: reduced blanking?
* -<bpp>: color depth
* @<refresh>: refresh rate
* i: interlaced (non-CVT mode)
* m: margins?
* e: output forced to on
* d: output forced to off
* D: digital output forced to on (e.g. DVI-I connector)

Here is an example `video` mode parameter to force `HDMI-A-1` to `720x576 interlaced` mode at `50Hz`:
<pre>
video=HDMI-A-1:720x576@50i
</pre>

## Custom Panels
* ADA 1024x60@50
<pre>
Section "Monitor"
	Identifier "Configured ADA Monitor"
	ModelName "ADA Monitor"
	VendorName "ADA"
	# Monitor Manufactured week 1 of 2007
	# EDID version 1.3
	# Digital Display
	DisplaySize 150 100
	Gamma 1.00
	Option "DPMS" "false"
	Modeline 	"Mode 0" 50.00 1024 1064 1112 1152 600 613 616 645 -hsync -vsync 
EndSection
</pre>
* Video parameter for the 4.9.51 kernel is:
<pre>
video=disp.screen0_output_mode=EDID:0 video=HDMI-A-1:1280x720@60
</pre>
:warning: This is the only option that makes this this panel work on imx8mq CompuLab environment.

The EDID defined resolution does not work yet.