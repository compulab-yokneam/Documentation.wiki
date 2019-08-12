# Intro

Development of Qt based applications for Embedded Linux systems often needs to be done on a host machine with a different architecture. The following document outlines the configuration steps required in order to prepare the host machine for cross-compiling.

Document contents:
* [Setting up Yocto SDK with Qt5 support](https://github.com/compulab-yokneam/meta-compulab/blob/devel/recipes-bsp/images/README.adoc#yocto-sdk-with-qt5-support-for-compulab-boards)
* [Qt Development Environment Prerequisites](#Qt-Development-Environment-Prerequisites)
* [Using Yocto SDK without QtCreator](#Using-Yocto-SDK-without-QtCreator)
* Using Yocto SDK with QtCreator:
  - [Configuring QtCreator for use with Yocto SDK](#Configuring-QtCreator-for-use-with-Yocto-SDK)
  - [Building a project using QtCreator](#building-a-project-using-qtcreator)

# Qt Development Environment Prerequisites
## Assumptions
* SDK install path is `/opt/fsl-imx-xwayland/4.14-sumo`
## Requirements
* Linux Debian/Ubuntu desktop
* Install **build-essential**:
   <pre>sudo apt-get install build-essential</pre>
* Install **QtCreator**:
   <pre>sudo apt-get install qtcreator</pre>
* Yocto SDK with Qt5 support
   - Make sure that the SDK is installed:
   <pre>[[ -f /opt/fsl-imx-xwayland/4.14-sumo/environment-setup-aarch64-poky-linux ]] && echo "Installed" || echo "Not Installed"</pre>
   - Make sure that the Qt5 support is enabled:
   <pre>[[ -f /opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/qt5/qmake ]] && echo "enabled" || echo "off"</pre>

# Using Yocto SDK without QtCreator

* open a terminal window and source the cross compiling environment setup:
<pre>. /opt/fsl-imx-xwayland/4.14-sumo/environment-setup-aarch64-poky-linux</pre>
* make the Qt5 SDK examples available for the developer:
<pre>sudo chown ${USER}:${GROUPS} -R /opt/fsl-imx-xwayland/4.14-sumo/sysroots/aarch64-poky-linux/usr/share/qt5/examples</pre>
* go to `opengl/hellogl2` project directory:
<pre>cd /opt/fsl-imx-xwayland/4.14-sumo/sysroots/aarch64-poky-linux/usr/share/qt5/examples/opengl/hellogl2</pre>
* issue the following sequence:
<pre>qmake -config release
make -j 8</pre>

* issue `file` command and make sure that the produced binary is a valid ARM64 executable:
<pre>file hellogl2 | grep -q aarch64 && echo "good" || echo "bad"</pre>
* if the file is `good`, copy this binary file to the `target` device and run it.
* if the file is `bad`, re-issue the [entire procedure](#using-the-SDK-without-QtCreator).

# Configuring QtCreator for use with Yocto SDK

The following example shows how to setup QtCreator with Yocto Project SDK built using Sumo distribution for a Linux x86_64 host:
          
* open a terminal application and source the cross compiling environment setup with:<pre>. /opt/fsl-imx-xwayland/4.14-sumo/environment-setup-aarch64-poky-linux</pre>
* in the same terminal window start QtCreator:<pre>qtcreator</pre>

* open the `Tools`, `Options...` menu and select the `Kits` section
* use the following line as qmake location in `Qt versions` tab:<pre>/opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/qt5/qmake</pre>
![](https://github.com/compulab-yokneam/Documentation/blob/master/qtcreator/qtc_qmake.png)
* use the following line as C compiler path and select ABI `arm-linux-generic-elf-64bit` in the `Compilers` tab:<pre>/opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/aarch64-poky-linux/aarch64-poky-linux-gcc</pre>
![](https://github.com/compulab-yokneam/Documentation/blob/master/qtcreator/qtc_gcc.png)
* use the following line as C++ compiler path and select ABI `arm-linux-generic-elf-64bit` in the `Compilers` tab:<pre>/opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/aarch64-poky-linux/aarch64-poky-linux-g++</pre>
![](https://github.com/compulab-yokneam/Documentation/blob/master/qtcreator/qtc_g__.png)
* use the following line as debugger path in `Debuggers` tab:<pre>/opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/aarch64-poky-linux/aarch64-poky-linux-gdb</pre>
![](https://github.com/compulab-yokneam/Documentation/blob/master/qtcreator/qtc_gdb.png)
* open the `Devices` section
* in the `Devices` tab create a new device of type `Generic Linux Device`, specify IP address and authentication details:

![](https://github.com/compulab-yokneam/Documentation/blob/master/qtcreator/qtc_target.png)
* return to the `Kits` section
* create a new kit with name `X-compile ARM 64bit` selecting the configurations we just created
<br>use the following line as sysroot path:<pre>/opt/fsl-imx-xwayland/4.14-sumo/sysroots/aarch64-poky-linux</pre>
![](https://github.com/compulab-yokneam/Documentation/blob/master/qtcreator/qtc_kit.png)
* click `Apply` and exit Qt Creator

## Building a project using QtCreator
:information_source: Make sure that the [how to configure and use the SDK inside `QtCreator`](#qtcreator-set-up)  :arrow_heading_up: was carried out first.

* open a terminal window and source the cross compiling environment setup:
<pre>. /opt/fsl-imx-xwayland/4.14-sumo/environment-setup-aarch64-poky-linux</pre>
* start `QtCreator` in the same terminal window:
<pre>qtcreator</pre>
* create a new example project using the `Qt Widgets Application` template       
* name the project `hello-qt`
* select the `X-compile ARM 64bit` kit we just created and finish            
* edit the `hello-qt.pro` adding:                                                  
<pre>
# install
target.path=/home/root/
INSTALLS += target
</pre>
* build the project
