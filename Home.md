Welcome to the Documentation wiki!

# Intro
The purpose of these Wiki pages is to show how to get kernel and imx-boot binaries for the CompuLab devices.
<br>In addition covered the supported BSP releases and provided links to.

# Covered Platforms
* [cl-som-imx8](https://www.compulab.com/products/computer-on-modules/cl-som-imx8-nxp-i-mx-8-system-on-module-computer/)
* [ucm-imx8m-mini](https://www.compulab.com/products/computer-on-modules/ucm-imx8m-mini-nxp-i-mx-8m-mini-som-system-on-module-computer/)

# cl-som-imx8
* [[Kernel|CL-SOM-iMX8-Linux-Kernel-Build]]
* [[imx-boot|CL-SOM-iMX8-imx-boot-image-build]]
* Supported BSP

|SOM revision#|Kernel 4.9.51|Kernel 4.9.88|Kernel 4.14.78|
|---|---|---|---|
|`1.0`|[[yocto-morty\|https://github.com/compulab-yokneam/meta-compulab-imx8/tree/devel_ga]]|[[yocto-rocko\|https://github.com/compulab-yokneam/meta-compulab-bsp/tree/devel]]
|`1.1`|[[yocto-morty\|https://github.com/compulab-yokneam/meta-compulab-imx8/tree/devel_ga-rev1.1]]|[[yocto-rocko\|https://github.com/compulab-yokneam/meta-compulab-bsp/tree/devel-rev1.1]]|[[yocto-sumo\|https://github.com/compulab-yokneam/meta-compulab-bsp/tree/devel-imx8mq-4.14.78]]

:warning: SOM rev1.1: All jumpers on the SB-iMX8 P20 header must be removed

# ucm-imx8m-mini
* [[Kernel|UCM-iMX8M-Mini-Linux-Kernel-Build]]
* [[imx-boot|UCM-iMX8M-Mini-imx-boot-image-build]]
* Supported BSP

|SOM revision#|BSP
|---|---|
|`1.0`|[[yocto-sumo 4.14.78 rev1.0 \|https://github.com/compulab-yokneam/meta-compulab-bsp/tree/devel-imx8mm-4.14.78]]