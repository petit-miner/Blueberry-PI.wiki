Clone my u-boot repository:<br>
`git clone https://github.com/petit-miner/u-boot.git -b v3s-current` <br>
<br>
Enter the new folder called u-boot:<br>
`cd u-boot`<br>
<br>
Configure u-boot:<br>
`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- BlueberryPI-vga_defconfig`<br>
or<br>
`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- BlueberryPI-lcd_defconfig`<br>
<br>
If you want to configure more in u-boot, type in this command:<br>
`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig`<br>
<br>
After configuring, build u-boot:<br>
`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf-`<br>
<br>
After building you should see the file:<br>
`u-boot-sunxi-with-spl.bin`<br>
<br>
Gratulations! You succesfully build u-boot for the V3s.<br>

