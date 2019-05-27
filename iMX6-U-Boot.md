# How to build iMX6 U-Boot

* Download the original CompuLab U-Boot & Yocto meta-layer
<pre>
mkdir ~/development
git clone -b v2015.07-cm-fx6-3 https://github.com/utilite-computer/u-boot.git
git clone https://github.com/compulab-yokneam/meta-compulab
</pre>

* Apply patches
<pre>
cd u-boot
git am ../meta-compulab/recipes-bsp/u-boot/u-boot-compulab-2015.07/*.patch
</pre>

* Building the U-Boot binary
<pre>
make cl_som_imx6_defconfig
make -j8 u-boot.imx
</pre>

* Create a U-Boot bootable media for an alternate boot
<pre>
dd if=u-boot.imx of=/dev/sdX bs=512 seek=2
</pre>