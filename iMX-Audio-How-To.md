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
eval $(aplay -l | awk '/wm8731/&&(gsub(/:/,""))&&($0="C="$2)')
amixer -c ${C} cset numid=13 1
alsactl store ${C}
</pre>
## Configure the `compulabimx8mq` card as the default audio sink:
<pre>
pactl set-default-sink $(pactl list sinks | awk '/wm8731-hifi/' RS="" | awk -F":" '(/Name/)&&($0=$NF)')
pact info
</pre>
## Configure the `imx-audio-hdmi` card as the default audio sink:
<pre>
pactl set-default-sink $(pactl list sinks | awk '/imx-audio-hdmi/' RS="" | awk -F":" '(/Name/)&&($0=$NF)')
pact info
</pre>
## IA script for switching between available audio sinks:
[IA Script](https://raw.githubusercontent.com/compulab-yokneam/Documentation/master/audio/sink-switch.sh)
<pre>
#!/bin/bash

SINK=$(pactl info | awk '/Default Sink/&&($0=$NF)')
CARD=$(pactl list sinks | awk -v SINK=${SINK} '($0~SINK)' RS="" | awk -F"\"" '/long_card_name/&&($0=$2)')
PS3="Please select a card [ default: ${CARD} ] ] (Ctrl^C -- exit) : "

select_string=$(pactl list sinks | awk -F"\"" '(/long_card_name/)&&($0=$2)' ORS=" ")

select i in $select_string;do
[[ -z ${i} ]] && echo "Invalid option -(" || case $i in
  *)
    CARD=${i};
    break;
    ;;
  esac;
done
pactl set-default-sink $(pactl list sinks | awk -v CARD=${CARD} '($0~CARD)' RS="" | awk -F":" '(/Name/)&&($0=$NF)')
</pre>