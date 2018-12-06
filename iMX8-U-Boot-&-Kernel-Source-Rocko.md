# How to get CompuLab Kernel, U-Boot source w/out Yocto

## 4.9.88 (Rocko)
### Download CompuLab BSP
<pre>
git clone -b devel https://github.com/compulab-yokneam/meta-compulab-bsp.git
export BSP=$(pwd)/meta-compulab-bsp
</pre>

### Prepare Environment
* Kernel
<pre>
export ORIGIN=https://source.codeaurora.org/external/imx/linux-imx.git
export HEAD=5e23f9d6114784d77fd4ed5848953356c3575532
export PATCHES=${BSP}/meta-bsp/recipes-kernel/linux/compulab/imx8mq
</pre>

* U-Boot
<pre>
export ORIGIN=https://source.codeaurora.org/external/imx/uboot-imx.git
export HEAD=b76bb1bf9fd21e21006d79552e28855ac43ad43c
export PATCHES=${BSP}/meta-bsp/recipes-bsp/u-boot/compulab/imx8mq
</pre>

## 4.9.51 (Morty)
### Download CompuLab BSP
<pre>
git clone -b devel_ga https://github.com/compulab-yokneam/meta-compulab-imx8
export BSP=$(pwd)/meta-compulab-imx8
</pre>
### Prepare Environment
* Kernel
<pre>
export ORIGIN=https://source.codeaurora.org/external/imx/linux-imx.git
export HEAD=6df74740bec41bc2e17fc76c20f741401985c808
export PATCHES=${BSP}/recipes-kernel/linux/compulab/cl-som-imx8
</pre>
* U-Boot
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