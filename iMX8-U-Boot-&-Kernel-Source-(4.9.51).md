# How to get CompuLab Kernel, U-Boot source

## Download CompuLab BSP
<pre>
git clone -b devel_ga https://github.com/compulab-yokneam/meta-compulab-imx8
export BSP=$(pwd)/meta-compulab-imx8
</pre>

## Prepare Environment
* To get `Kernel` source set these variables:
<pre>
export ORIGIN=https://source.codeaurora.org/external/imx/linux-imx.git
export HEAD=6df74740bec41bc2e17fc76c20f741401985c808
export PATCHES=${BSP}/recipes-kernel/linux/compulab/cl-som-imx8
</pre>
* To get `U-Boot` source set these variables:
<pre>
export ORIGIN=https://source.codeaurora.org/external/imx/uboot-imx.git
export HEAD=25375229c5b40312604c4e21203b9a99ad8b52a6
export PATCHES=${BSP}/recipes-bsp/u-boot/compulab/cl-som-imx8
</pre>

## Apply Patches
<pre>
git clone ${ORIGIN} src
git -C src checkout -b development ${HEAD}
git -C src am ${PATCHES}/*.patch
</pre>