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