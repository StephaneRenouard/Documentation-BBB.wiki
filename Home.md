Welcome to the Documentation-BBB


# Snappy Ubuntu Core installation onto a BeagleBone Black's eMMC

1. First of all, download the latest Debian image provided by the beaglebone.org (https://beagleboard.org/latest-images). 
I picked up Debian 8.7 2017-03-19 4GN SD IoT (headless) version for this. If you are running a 2GB version of BBB, try to download an alternative image, such as Debian 7.5-2015-05-14. 

Under linux:
`wget https://debian.beagleboard.org/images/bone-debian-8.6-iot-armhf-2016-11-06-4gb.img.xz`

2. Mount SD card and unpack the debian image to your SD card. 
`unxz -c bone-debian-7.8-lxde-4gb-armhf-2015-03-01-4gb.img.xz | sudo dd of=/dev/sdX bs=32M `

then sync
`sync`

https://askubuntu.com/questions/721495/how-do-i-flash-snappy-ubuntu-core-onto-a-beaglebone-blacks-emmc




