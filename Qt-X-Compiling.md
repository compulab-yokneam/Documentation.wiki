# Intro

It is a quite common case when developing a QT based application for an Embedded Linux system is carried out on an host machine with a different architecture.

This is a brief manual that shows:
* how to use the already compiled Yocto Qt5 SDK, command line approach;
* how to configure and use it inside Qt Creator, GUI approach.

# Including Qt cross-compiling support in Yocto Project standard SDK

[See: Prepare SDK Image](https://github.com/compulab-yokneam/meta-compulab/tree/devel/recipes-bsp/images)

# Sumo distribution for ARM 64-bit target                                         
                                                                                
The following is an example on how to setup a Yocto Project standard SDK built using Sumo distribution for a Linux x86_64 host in Qt Creator 5.x:
                                                                                   
1. open the "Tools", "Options..." menu and select the Build & Run section       
2. use \<sdk-install-path\>/sysroots/x86_64-pokysdk-linux/usr/bin/qt5/qmake as qmake location in Qt versions tab
3. use \<sdk-install-path\>/sysroots/x86_64-pokysdk-linux/usr/bin/aarch64-poky-linux/aarch64-poky-linux-gcc as C compiler path and select ABI arm-linux-generic-elf-32bit in the Compilers tab
4. use \<sdk-install-path\>/sysroots/x86_64-pokysdk-linux/usr/bin/aarch64-poky-linux/aarch64-poky-linux-g++ as C++ compiler path and select ABI arm-linux-generic-elf-32bit in the Compilers tab
5. use \<sdk-install-path\>/sysroots/x86_64-pokysdk-linux/usr/bin/aarch64-poky-linux/aarch64-poky-linux-gdb as debugger path in Debuggers tab
6. open the Devices section                                                     
7. in the Devices tab create a new device of type "Generic Linux Device", specify IP address and authentication details
8. return to the Build & Run section                                            
9. create a new kit with name "Cross-compile ARM 64bit" selecting the configurations we just created use \<sdk-install-path\>/sysroots/aarch64-poky-linux as sysroot path
10. press Apply and exit Qt Creator                                              
11. open a terminal application and source the cross compiling environment setup with . /\<sdk-install-path\>/environment-setup-\<target-arch\>-angstrom-linux-gnueabi
12. start Qt Creator from the current command line (e.g. $HOME/Qt/Tools/QtCreator/bin/qtcreator)
13. create a new example project using the "Qt Widgets Application" template       
14. name the project "hello-qt"                                                    
15. select the "Cross-compile ARM 34bit" kit we just created and finish            
16. edit the hello-qt.pro adding:                                                  
                                                                                   
# install                                                                          
target.path=/home/root/                                                            
INSTALLS += target                                                                 
17. build the project                                                              
18. run                                                                         
19. the hello-qt application should now start on the target embedded Linux device. Success!
