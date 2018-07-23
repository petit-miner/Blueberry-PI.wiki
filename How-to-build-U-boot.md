Clone my u-boot repository:
`git clone https://github.com/petit-miner/u-boot.git -b v3s-current` <br>
Enter the new folder called u-boot:
`cd u-boot`
Configure u-boot:
`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- BlueberryPI-vga_defconfig`
or
`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- BlueberryPI-lcd_defconfig`
If you want to configure more in u-boot, type in this command:
`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig`
After configuring, build u-boot:
`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf-`
After building you should see the file:
`u-boot-sunxi-with-spl.bin`

Gratulations! You succesfully build u-boot for the V3s.
***

***
