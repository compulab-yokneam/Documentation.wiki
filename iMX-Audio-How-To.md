# CompuLab iMX Audio Test
* wm8731 'Output Mixer HiFi Playback Switch' on
<pre>
card=$(aplay -l | awk '(/compulab/)&&(gsub(/:/,""))&&($0=$2)')
amixer -c ${card} cset numid=13 1
</pre>
* Left/Right Channel test
<pre>
card=$(aplay -L | awk '/sysdefault.*compulab/')
speaker-test -D${card} -c 2 -t syn -l 1
</pre>
# CompuLab cl-som-imx8 switch audio sink
## Available audio devices:
<pre>
root@cl-som-imx8:~# aplay -l
**** List of PLAYBACK Hardware Devices ****
card 0: imxaudiohdmi [imx-audio-hdmi], device 0: imx8 hdmi i2s-hifi-0 []
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 1: imxspdif [imx-spdif], device 0: S/PDIF PCM snd-soc-dummy-dai-0 []
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 3: compulabimx8mq [compulab-imx8mq], device 0: 308b0000.sai-wm8731-hifi wm8731-hifi-0 []
  Subdevices: 1/1
  Subdevice #0: subdevice #0
</pre>
## Unmute the `compulabimx8mq` card:
<pre>
systemctl --global stop pulseaudio
systemctl --global stop pulseaudio.socket
amixer -c 3 cset numid=13 1
alsactl store compulabimx8mq
systemctl --global start pulseaudio.socket
systemctl --global start pulseaudio
</pre>
## Configure the `compulabimx8mq` card as the default audio sink:
<pre>
pactl set-default-sink $(pactl list sinks | awk '/wm8731-hifi-0/' RS="" | awk -F":" '(/Name/)&&($0=$NF)')
pact info
</pre>