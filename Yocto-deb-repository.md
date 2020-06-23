# Build Machine (Repository Server)
## conf/local.conf changes
<pre>
PACKAGE_CLASSES = "package_rpm package_deb"
EXTRA_IMAGE_FEATURES += " package-management "
PACKAGE_FEED_URIS = "http://10.50.11.180:5678"
</pre>
## bitbake command to issue
<pre>
bitbake package-index
</pre>
## Start http server
<pre>
cd tmp/deploy/deb
python -m SimpleHTTPServer 5678
</pre>
## Create yocto.list
<pre>
ls tmp/deploy/deb |xargs -l | awk '($0="deb [trusted=yes] http://10.50.11.180:5678/"$0" /")' > /tmp/yocto.list
</pre>
# Client Machine
## Copy the yocto.list from the build machine
<pre>
scp user@builhost:/tmp/yocto.list /etc/apt/sources.list.d/
</pre>
## Sample yocto.list
<pre>
deb [trusted=yes] http://10.50.11.180:5678/aarch64 /
deb [trusted=yes] http://10.50.11.180:5678/aarch64-mx8mq /
deb [trusted=yes] http://10.50.11.180:5678/cl_som_imx8 /
</pre>