Welcome to the ATF wiki!
Where to get source code?
The ARM Trusted Firmware for Faraday A600 Platform is maintained in the Git repository at github.com/FaradayA600Platform, and you can browse it online at here.

Toolchian
Download from: gcc-linaro-6.5.0-2018.12-i686_aarch64-linux-gnu

How to build the ATF images
# cd ./arm_trusted_firmware

# export CROSS_COMPILE=aarch64-linux-gnu-

# make PLAT=a600 ARCH=aarch64 ARM_ARCH_MAJOR=8 SPD=opteed DEBUG=1 USE_PRELOADED_IMAGE=0 V=1

How to create a FIP image
# cd ./arm_trusted_firmware

# make DEBUG=1 V=1 fiptool

# ./tools/fiptool/fiptool create --soc-fw build/a600/debug/bl31.bin --tos-fw ../optee/out/arm-plat-a600/core/tee-pager_v2.bin --nt-fw ../../U-boot_202104/u-boot.bin fip.bin

Boot the ATF on the A600
First of all, the Soteria Boot ROM(BL1) will load BL2 from SPI Flash to secure SRAM when authentication completed, and jump to entry point of BL2. Then, it will parse FIP header and find out the image location of each images. Finally, BL2 will based on these information to load BL31(secure monitor), BL32(OPTEE) and BL33(UBoot) from SPI Flash to DDR sequentially.


 

 


