# How to get CompuLab Kernel, U-Boot source

## Download CompuLab BSP
<pre>
git clone -b devel-imx8mq-4.14.78 https://github.com/compulab-yokneam/meta-compulab-bsp.git
export BSP=$(pwd)/meta-compulab-bsp
</pre>

## Prepare Environment
* To get `Kernel` source set these variables:
<pre>
export ORIGIN=https://source.codeaurora.org/external/imx/linux-imx.git
export HEAD=rel_imx_4.14.78_1.0.0_ga
export PATCHES=${BSP}/meta-bsp-imx8mq/recipes-kernel/linux/compulab/imx8mq
</pre>
* To get `U-Boot` source set these variables:
<pre>
export ORIGIN=https://source.codeaurora.org/external/imx/uboot-imx.git
export HEAD=rel_imx_4.14.78_1.0.0_ga
export PATCHES=${BSP}/meta-bsp-imx8mq/recipes-bsp/u-boot/compulab/imx8mq
</pre>

## Apply Patches
<pre>
git clone ${ORIGIN} src
git -C src checkout -b development ${HEAD}
git -C src am ${PATCHES}/*.patch
</pre>