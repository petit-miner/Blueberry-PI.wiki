Welcome to the Blueberry-PI wiki!

This wiki is intended to be used to completely build your own image for the Blueberry PI.<br>
Since the Allwinner V3s has only 64Mb of RAM, it is very smart to customize your image to fit your needs.<br>
To build your own image you will need a running Ubuntu / Debian (or other distros).<br>
To build the image you will need to complete these steps:<br>
<br>
1. Install a cross compiler toolchain and all needed packages
2. U-boot mainline or U-boot with VGA LCD support
3. Kernel
4. Buildroot
5. Imagepacker

This is the first time I wrote a tutorial, so if you spot a mistake just send me an email to let me know.<br>
<br>
I also created a prebuilt image to easily get started with your Blueberry PI.<br>
You can download this image [here](https://drive.google.com/drive/folders/1GIm1OjY2lM_PxxdrHHVd2gWKwr01NvFa?usp=sharing)<br>
This image comes with the new 4.18 kernel and mainline U-boot.<br>
Following interfaces are enabled in this image:<br>
Uart0 (PB8, PB9)<br>
Uart2 (PB0, PB1)<br>
I2C0 (PB6, PB7)<br>
I2C1 (PE21, PE22)<br>
SPI0 (PC0, PC1, PC2, PC3)<br>
MMC0 and MMC1 (RTL8723BS), USB, Ethernet and audio.<br>
Password for root: root <br>
please change this password immediately!




 