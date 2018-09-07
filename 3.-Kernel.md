Clone my linux repository:<br>
`git clone https://github.com/petit-miner/linux.git` <br>
<br>
Enter the new folder called linux:<br>
`cd linux`<br>
<br>
Configure linux:<br>
`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- blueberrypi_defconfig`<br>
<br>
If you want to configure more in linux, type in this command:<br>
`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig`<br>
<br>
After configuring, build linux:<br>
`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf-`<br>
<br>
After building you can find the kernel in:<br>
`arch/arm/boot/zImage`<br>
<br>
The devicetree files can be found in:<br>
`arch/arm/boot/dts/sun8i-v3s-blueberrypi.dtb`(example with the MCP2515 CAN Controller)<br>
`arch/arm/boot/dts/sun8i-v3s-blueberrypi-csi.dtb`(example with the OV7670 camera)<br>
`arch/arm/boot/dts/sun8i-v3s-blueberrypi-rgb.dtb`(example of a VGA output)<br>
Gratulations! You succesfully build the linux kernel for the V3s.<br>
