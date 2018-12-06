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
export PATCHES=${BSP}/meta-bsp/recipes-kernel/linux/compulab/imx8mq
export ORIGIN=https://source.codeaurora.org/external/imx/linux-imx.git
export HEAD=5e23f9d6114784d77fd4ed5848953356c3575532
</pre>

* U-Boot
<pre>
export PATCHES=${BSP}/meta-bsp/recipes-bsp/u-boot/compulab/imx8mq
export ORIGIN=https://source.codeaurora.org/external/imx/uboot-imx.git
export HEAD=b76bb1bf9fd21e21006d79552e28855ac43ad43c
</pre>

## 4.9.51 (Morty)
### Download CompuLab BSP
<pre>
git clone -b devel https://github.com/compulab-yokneam/meta-compulab-bsp.git
export BSP=$(pwd)/meta-compulab-bsp
</pre>


### Apply Patches
<pre>
git clone ${ORIGIN} src
git -C src checkout -b development ${HEAD}
git -C src am ${PATCHES}/*.patch
</pre>