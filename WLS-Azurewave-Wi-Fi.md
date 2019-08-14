# WLS Azurewave Wi-Fi

## Responder

:warning: The predefined Access Point SSID is **WLS_UAP_COMPULAB**

* Start <blockquote><pre>systemctl start wls_responder</pre></blockquote>

* Stop <blockquote><pre>systemctl stop wls_responder</pre></blockquote>

## Initiator

:warning: The initiator looks for an Access Point with **WLS_UAP_COMPULAB** SSID

* Start command line application<blockquote><pre>
**wls_start_initiator.sh**
</pre></blockquote>
  * If the application started successfully, these lines show up:<blockquote><pre>
MWU APPLICATION VERSION [3.33]
Please make sure the station is connected to AP before FTM procedure
Press 'q' to exit application
FTM Update Interval = 2 secs</pre></blockquote>

* Start GUI application

  * Start command line application
  * Login to XFCE as **_compulab/compulab_**
  * Start the GUI application using the **Distance Measurement** desktop icon 
