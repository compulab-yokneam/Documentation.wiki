# Intro

It is a quite common case when developing Qt based applications for an Embedded Linux system is carried out on a host machine with a different architecture. In order to prepare the host machine for X-compiling some manual configuration steps required.

This is a brief manual that shows:
* [how to setup Yocto ARM64 SDK with Qt5 support (external links)](https://github.com/compulab-yokneam/meta-compulab/blob/devel/recipes-bsp/images/README.adoc#yocto-sdk-with-qt5-support-for-compulab-boards)
* how to use the SDK with `QtCreator`:
  - [configure and use the SDK inside `QtCreator`](#qtcreator-set-up)
  - [build a sample project using `QtCreator`](#gui-build-method)
* how to use the SDK w/out `QtCreator`:
  - [command line method](#command-line-build-method)

# Assumptions
* SDK install path is `/opt/fsl-imx-xwayland/4.14-sumo`

# Requirements
* Linux Debian/Ubuntu desktop
* build-essential
   - Install it this way:
   <pre>sudo apt-get install build-essential</pre>
* QtCreator
   - Install it this way:
   <pre>sudo apt-get install qtcreator</pre>
* Yocto ARM64 SDK with Qt5 support
   - Make sure that the SDK is `installed`:
   <pre>[[ -f /opt/fsl-imx-xwayland/4.14-sumo/environment-setup-aarch64-poky-linux ]] && echo "Installed" || echo "Not Installed"</pre>
   - Make sure that the Qt5 support is `on`:
   <pre>[[ -f /opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/qt5/qmake ]] && echo "On" || echo "Off"</pre>
# QtCreator Set Up

The following is an example on how to setup a Yocto Project standard SDK built using Sumo distribution for a Linux x86_64 host in Qt Creator 4.8.2:
          
* open a terminal application and source the cross compiling environment setup with:<pre>. /opt/fsl-imx-xwayland/4.14-sumo/environment-setup-aarch64-poky-linux
qtcreator &</pre>

* open the `Tools`, `Options...` menu and select the `Kits` section
* use:<pre>/opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/qt5/qmake</pre>
as qmake location in `Qt versions` tab:
![](https://github.com/compulab-yokneam/Documentation/blob/master/qtcreator/qtc_qmake.png)
* use:<pre>/opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/aarch64-poky-linux/aarch64-poky-linux-gcc</pre>
as C compiler path and select ABI `arm-linux-generic-elf-64bit` in the `Compilers` tab:
![](https://github.com/compulab-yokneam/Documentation/blob/master/qtcreator/qtc_gcc.png)
* use:<pre>/opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/aarch64-poky-linux/aarch64-poky-linux-g++</pre>
as C++ compiler path and select ABI `arm-linux-generic-elf-64bit` in the `Compilers` tab:
![](https://github.com/compulab-yokneam/Documentation/blob/master/qtcreator/qtc_g__.png)
* use:<pre>/opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/aarch64-poky-linux/aarch64-poky-linux-gdb</pre>
as debugger path in `Debuggers` tab:
![](https://github.com/compulab-yokneam/Documentation/blob/master/qtcreator/qtc_gdb.png)
* open the `Devices` section
* in the `Devices` tab create a new device of type `Generic Linux Device`, specify IP address and authentication details:
![](https://github.com/compulab-yokneam/Documentation/blob/master/qtcreator/qtc_target.png)
* return to the `Kits` section
* create a new kit with name `X-compile ARM 64bit` selecting the configurations we just created use:<pre>/opt/fsl-imx-xwayland/4.14-sumo/sysroots/aarch64-poky-linux</pre>
as sysroot path:
![](https://github.com/compulab-yokneam/Documentation/blob/master/qtcreator/qtc_kit.png)
* press `Apply` and exit Qt Creator

## GUI Build Method
:information_source: Make sure that the [how to configure and use the SDK inside `QtCreator`](#qtcreator-set-up)  :arrow_heading_up: was carried out first.

* open a terminal application and source the cross compiling environment setup with:
<pre>. /opt/fsl-imx-xwayland/4.14-sumo/environment-setup-aarch64-poky-linux</pre>
* start `QtCreator` from the current command line:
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
* Build the project
* Run
* the `hello-qt` application should now start on the target embedded Linux device. Success!

## Command Line Build Method

* open a terminal application and source the cross compiling environment setup with:
<pre>. /opt/fsl-imx-xwayland/4.14-sumo/environment-setup-aarch64-poky-linux</pre>
* make the Qt5 SDK examples available for the developer:
<pre>sudo chown ${USER}:${GROUPS} -R /opt/fsl-imx-xwayland/4.14-sumo/sysroots/aarch64-poky-linux/usr/share/qt5/examples</pre>
* goto the `opengl/hellogl2` project directory:
<pre>cd /opt/fsl-imx-xwayland/4.14-sumo/sysroots/aarch64-poky-linux/usr/share/qt5/examples/opengl/hellogl2</pre>
* issue this sequence:
<pre>qmake -config release
make -j 8</pre>

* issue `file` command and make sure that the produced binary is an ARM64 executable file:
<pre>file hellogl2 | grep -q aarch64 && echo "good" || echo "bad"</pre>
* if it is a `good`, then copy this binary file to the `target` device and run it.
* if it is a `bad`, then re-issue the entire procedure [command line method](#command-line-build-method).
