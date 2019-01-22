* `git clone https://github.com/gmotux/void.OC-note-9.git`
* `cd void.OC-note-9`
* `make clean && make mrproper && make exynos9810-crownlte_defconfig`
* `make xconfig` or `make menuconfig` or whatever you prefer to config the kernel
* `make -j $(nproc --all)`

* If all went well you should have an "Image" file in the ./arch/arm64/boot directory
* Use anykernel2 to make a flashable zip or image or whatnot
Enjoy!!!