# WILD

## Responder

:warning: The predefined Access Point SSID is **WLS_UAP_COMPULAB**

* Start
`systemctl start wls_responder`

* Stop
`systemctl stop wls_responder`

## Initiator

:warning: The initiator looks for an Access Point with **WLS_UAP_COMPULAB** SSID

* Start
`wls_start_initiator.sh &`

* Stop
`pkill -9 wls_start_initiator`