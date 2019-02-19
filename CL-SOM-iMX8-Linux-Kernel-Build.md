# CL-SOM-iMX8 Linux Kernel Build

Supported machines:

* `cl-som-imx8`
* `ucm-imx8`

Define a `MACHINE` environment variable with respect to a required macine:
<pre>
export MACHINE=cl-som-imx8
</pre>

## Prerequisites
It is up to developer to setup arm64 build environment:
* Download a tool chain from [Linaro](https://releases.linaro.org/components/toolchain/binaries/7.3-2018.05/aarch64-linux-gnu/)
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

* Download CompuLab BSP with respect to the board revision.

|revision#|branch
|---|---|
|`1.0`|`BRANCH=devel`
|`1.1`|`BRANCH=devel-rev1.1`

<pre>
git clone -b ${BRANCH} https://github.com/compulab-yokneam/meta-compulab-bsp.git
export BSP=$(pwd)/meta-compulab-bsp
export PATCHES=${BSP}/meta-bsp/recipes-kernel/linux/compulab/imx8mq
</pre>

# CompuLab Linux Kernel setup
<pre>
git clone https://source.codeaurora.org/external/imx/linux-imx.git
git -C linux-imx checkout rel_imx_4.9.88_2.0.0_ga
git -C linux-imx am ${PATCHES}/*.patch
</pre>

# Compile the Kernel
<pre>
make -C linux-imx ${MACHINE}_defconfig
make -C linux-imx
</pre>