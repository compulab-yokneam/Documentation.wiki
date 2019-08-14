# WILD

## Responder

:warning: The predefined Access Point SSID is **WLS_UAP_COMPULAB**

* Start <blockquote><pre>systemctl start wls_responder</pre></blockquote>

* Stop <blockquote><pre>systemctl stop wls_responder</pre></blockquote>

## Initiator

:warning: The initiator looks for an Access Point with **WLS_UAP_COMPULAB** SSID

* Start <blockquote><pre>wls_start_initiator.sh</pre></blockquote>

* Stop <blockquote><pre>pkill -9 wls_start_initiator</pre></blockquote>