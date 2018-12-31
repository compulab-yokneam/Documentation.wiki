# iMX8M imx-boot image build

Supported machines:

* `cl-som-imx8`
* `ucm-imx8`

Define a `MACHINE` environment variable with respect to a required macine:
<pre>
export MACHINE=cl-som-imx8
</pre>

## Prerequisites
It is up to the developer to setup arm64 build environment:
* Download a tool chain from [Linaro](https://releases.linaro.org/components/toolchain/binaries/latest/aarch64-linux-gnu/)
* Set environment variables:
<pre>
export ARCH=arm64
export CROSS_COMPILE=/usr/bin/aarch64-linux-gnu-
</pre>
* Create a folder to organize the files:
<pre>
mkdir imx8
cd imx8
export SRC_ROOT=$(pwd)
</pre>

* Download CompuLab BSP
<pre>
git clone -b devel https://github.com/compulab-yokneam/meta-compulab-bsp.git
export BSP=$(pwd)/meta-compulab-bsp
</pre>

## Mkimage Setup
* Download ithe mkimage from:
<pre>
git clone https://source.codeaurora.org/external/imx/imx-mkimage.git
git -C imx-mkimage checkout rel_imx_4.9.51_8mq_ga
</pre>

## Arm Trusted Firmware Setup
Download the ATF from:
<pre>
git clone https://source.codeaurora.org/external/imx/imx-atf.git
git -C imx-atf checkout rel_imx_4.9.51_8mq_ga
</pre>
* Make bl31.bin
<pre>
make -C imx-atf PLAT=imx8mq bl31
cp -v imx-atf/build/imx8mq/release/bl31.bin ${SRC_ROOT}/imx-mkimage/iMX8M/
</pre>

## Firmware iMX setup
Download the firmware-imx file from:
<pre>
wget http://www.freescale.com/lgfiles/NMG/MAD/YOCTO/firmware-imx-7.5.bin
bash firmware-imx-7.5.bin --auto-accept
cp -v $(find firmware* | awk '/train|hdmi_imx8/' ORS=" ") ${SRC_ROOT}/imx-mkimage/iMX8M/
</pre>

## U-Boot
* To get `U-Boot` source set these variables:
<pre>
export ORIGIN=https://source.codeaurora.org/external/imx/uboot-imx.git
export HEAD=rel_imx_4.9.88_2.0.0_ga
export PATCHES=${BSP}/meta-bsp/recipes-bsp/u-boot/compulab/imx8mq
</pre>

* Apply Patches
<pre>
git clone ${ORIGIN}
git -C uboot-imx checkout -b development ${HEAD}
git -C uboot-imx am ${PATCHES}/*.patch
</pre>

* Compile the U-Boot
<pre>
make -C uboot-imx ${MACHINE}_defconfig
make -C uboot-imx
</pre>

* Copy files to the mkimage directory:
<pre>
cp -v $(find uboot-imx | awk '/u-boot-spl.bin$|u-boot.bin$|u-boot-nodtb.bin$|cl-som-imx8.dtb$|mkimage$/' ORS=" ") ${SRC_ROOT}/imx-mkimage/iMX8M/
</pre>

## Compiling the **flash.bin** imx-boot image:
* First unset these variables:
<pre>
unset ARCH CROSS_COMPILE
</pre>
* Issue build this way:
<pre>
cd ${SRC_ROOT}/imx-mkimage/iMX8M
sed -i "s/\(^dtbs = \).*/\1${MACHINE}.dtb/" imx-mkimage/iMX8M/soc.mak
make -f soc.mak clean
make -f soc.mak flash_evk
</pre>

## Flashing
<pre>
dd if=flash.bin of=/dev/<your device> bs=1K seek=33 status=progress
</pre>