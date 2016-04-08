# The plan for producing initial machinekit SD images

- build all non-stock debian packages and add them to http://debian.machinekit.io
- use https://github.com/RobertCNelson/omap-image-builder
- all binaries needed for that build process but not available in package repos are put up in github repos (u-boot, dtb/dts, FPGA images), the omap-image-builder scripts pull these together to finalize the image

# Preparing the SD image

The layout is:
- a 1MB size partition with ID A2 which contains u-boot-with-spl.sfp . The primary boot loader looks for a
partition with ID A2 and transfers control there. 
- the root partition (ext4).

Read up on a good [overview of the socfpga boot process](http://xillybus.com/tutorials/u-boot-image-altera-soc).
````
root@j1900:/# fdisk /dev/sdb
..
Device     Boot Start     End Sectors  Size Id Type
/dev/sdb1        2048    4095    2048    1M a2 unknown
/dev/sdb2        4096 7806975 7802880  3.7G 83 Linux
````

# Building u-boot

Stock v2016.03 u-boot with environment settings in `include/configs/socfpga_de0_nano_soc.h``
.

This assumes the build happens on an arm host.

````
apt install device-tree-compiler
git clone -b v2016.03-terasic-de0-nano-machinekit-squashed --single-branch https://github.com/mhaberler/u-boot
cd u-boot/

make mrproper
make socfpga_de0_nano_soc_defconfig
make   # -j4
# this leaves u-boot-with-spl.sfp in the current directory
# Size is ca 700kB so a 1MB partition A2 is fine
````

# Installing u-boot

DD u-boot to the partition with ID A2:

`partition_name` would be typically `/dev/sdb1` if the SD card is mounted on say an USB SD adapter on a PC,
and `/dev/mmcblk0p1` if doing on the running target
````
dd if=<u-boot-build-directory>/u-boot-with-spl.sfp of=partition_name bs=512 conv=notrunc
````

# Root filesystem
Install as desired to the second partition. I formatted as ext4. NB: debian stretch introduced default options for mkfs.ext4 which the current u-boot ext4 source cannot handle: https://github.com/RobertCNelson/omap-image-builder/commit/333ac2d31558f144e87e99cf93514997baf5684a

I used https://rcn-ee.com/rootfs/eewiki/minfs/debian-8.3-minimal-armhf-2016-01-25.tar.xz as a starting point - contents:

`````

mah@j1900:~/sd$ tar Jtvf debian-8.3-minimal-armhf-2016-01-25.tar.xz
drwxr-xr-x jenkins/jenkins   0 2016-01-25 17:01 ./debian-8.3-minimal-armhf-2016-01-25/
-rw-r--r-- jenkins/jenkins  15 2016-01-25 17:01 ./debian-8.3-minimal-armhf-2016-01-25/user_password.list
-rw-r--r-- jenkins/jenkins 1675 2016-01-25 17:01 ./debian-8.3-minimal-armhf-2016-01-25/image-builder.project
-rw-r--r-- jenkins/jenkins 369920000 2016-01-25 17:01 ./debian-8.3-minimal-armhf-2016-01-25/armhf-rootfs-debian-jessie.tar
`````
Extract, and extract armhf-rootfs-debian-jessie.tar onto partition 2.

This image does not have a kernel; for a start I manually copied over zImage from Michael's beta image. Once booted, add the machinekit deb repo and install the proper kernel:

`````
cat /etc/apt/sources.list.d/debmk.list
deb http://deb.machinekit.io/debian jessie main

apt-get update
apt-get install linux-headers-3.10.37-ltsi-rt37-05841-g81c6be3 linux-image-3.10.37-ltsi-rt37-05841-g81c6be3
`````

Also, install the DKMS packages for the hm2reg_uio and adcreg kernel drivers:

`apt-get install  hm2reg-uio-dkms   adcreg-dkms`

# Files in /boot
By default u-boot will load from /boot:

- `socfpga.rbf` - the FPGA bit file
- `socfpga.dtb` - device tree blob
- `zImage` - the kernel

These defaults can be changed by editing `/boot/uEnv.txt` - example:

`````
boot@arm:/home/debian# cat /boot/uEnv.txt 


# compiled-in u-boot defaults:
#fdtimage=socfpga.dtb
#fpgaimage=socfpga.rbf
#bootimage=zImage

# Alternatives
#fdtimage=socfpga_cyclone5.dtb
#fpgaimage=socfpga.rbf
#bootimage=vmlinuz-3.10.37-ltsi-rt37-05841-g81c6be3
 
#fdtimage=socfpga.dtb
#fpgaimage=socfpga.rbf
#bootimage=vmlinuz-4.4.4-rt11-ga161eb3
`````

# uenvcmd - overriding the boot command from uEnv.txt

This u-boot handles `uenvcmd` like the Beaglebone u-boot - if this macro is present, it is executed after consulting the environment. Can be used to completely override the boot command from uEnv.txt - no fiddling with the u-boot environment necessary.

see also: https://gist.github.com/17twenty/2718613 

`````
# exercise uenvcmd - just demonstrating it's executed; could be an arbitrary boot command
uenvcmd=echo "testing uenvcmd..."; 
`````

boot log with above line:
`````
[ 1129.589509] reboot: Restarting system
 
U-Boot SPL 2016.03-00004-g02e456f (Mar 26 2016 - 15:48:59)
drivers/ddr/altera/sequencer.c: Preparing to start memory calibration
drivers/ddr/altera/sequencer.c: CALIBRATION PASSED
drivers/ddr/altera/sequencer.c: Calibration complete
Trying to boot from MMC
 
 
U-Boot 2016.03-00004-g02e456f (Mar 26 2016 - 15:48:59 +0100)
 
CPU:   Altera SoCFPGA Platform
FPGA:  Altera Cyclone V, SE/A4 or SX/C4, version 0x0
BOOT:  SD/MMC Internal Transceiver (3.0V)
       Watchdog enabled
I2C:   ready
DRAM:  1 GiB
MMC:   dwmmc0@ff704000: 0
In:    serial
Out:   serial
Err:   serial
Model: Terasic DE0-Nano(Atlas)
Net:   eth0: ethernet@ff702000
Hit any key to stop autoboot:  0 
1555496 bytes read in 164 ms (9 MiB/s)
245 bytes read in 36 ms (5.9 KiB/s)
Loaded environment from uEnv.txt
Importing environment from /boot/uEnv.txt ...
Running uenvcmd: echo testing uenvcmd...; ...
testing uenvcmd...
1555496 bytes read in 165 ms (9 MiB/s)
3490144 bytes read in 347 ms (9.6 MiB/s)
19446 bytes read in 19 ms (999 KiB/s)
Kernel image @ 0x1000000 [ 0x000000 - 0x354160 ]
## Flattened Device Tree blob at 00000100
   Booting using the fdt blob at 0x000100
   reserving fdt memory region: addr=0 size=1000
   Loading Device Tree to 03ff8000, end 03fffbf5 ... OK
 
Starting kernel ...

`````


# Things to do on first boot

This assumes a serial console is connected.

Break into the uboot prompt by hitting return during startup.

First erase any environment settings with `env default -a` .

Running `printenv` should now show the compiled-in defaults.

Next, set the MAC address: `setenv ethaddr fc:aa:14:7d:03:f6`   
(when making up a MAC address, make sure bits 0 and 1 of the third byte are zero).

Run `saveenv` to store the MAC address permanently.

`````
 
U-Boot SPL 2016.03-00004-g02e456f (Mar 26 2016 - 15:48:59)
drivers/ddr/altera/sequencer.c: Preparing to start memory calibration
drivers/ddr/altera/sequencer.c: CALIBRATION PASSED
drivers/ddr/altera/sequencer.c: Calibration complete
Trying to boot from MMC
 
 
U-Boot 2016.03-00004-g02e456f (Mar 26 2016 - 15:48:59 +0100)
 
CPU:   Altera SoCFPGA Platform
FPGA:  Altera Cyclone V, SE/A4 or SX/C4, version 0x0
BOOT:  SD/MMC Internal Transceiver (3.0V)
       Watchdog enabled
I2C:   ready
DRAM:  1 GiB
MMC:   dwmmc0@ff704000: 0
In:    serial
Out:   serial
Err:   serial
Model: Terasic DE0-Nano(Atlas)
Net:   eth0: ethernet@ff702000
Hit any key to stop autoboot:  0 
=> 
=> env default -a
## Resetting to default environment
=> setenv ethaddr  fc:aa:14:7f:e6:8d
=> saveenv
Saving Environment to MMC...
Writing to MMC(0)... done
=> 
`````

# Listing the contents of /boot
`````
=> run lsboot
<DIR>       4096 .
<DIR>       4096 ..
<DIR>       4096 uboot
         3490144 zImage
           42061 socfpga.dts
           19446 socfpga.dtb
         1555496 socfpga.rbf
         3490144 vmlinuz-4.4.4-rt11-ga161eb3
           66308 config-4.4.4-rt11-ga161eb3
         3437784 zImage.44-mib
           19446 socfpga_cyclone5_de0_sockit.dtb
            2227 socfpga_cyclone5_de0_sockit.dts
           62404 config-3.10.37-ltsi-rt37-05841-g81c6be3
           21547 socfpga.dtb.44-mib
           19742 socfpga_cyclone5.dtb
         1548685 System.map-4.4.4-rt11-ga161eb3
         3552688 vmlinuz-3.10.37-ltsi-rt37-05841-g81c6be3
            3681 socfpga_cyclone5.dts
         2584418 initrd.img-3.10.37-ltsi-rt37-05841-g81c6be3
         1413694 System.map-3.10.37-ltsi-rt37-05841-g81c6be3
             245 uEnv.txt
``````


# Merge in contents of /boot/uEnv.txt to see the changes:

`run loadbootenv`

`run importbootenv`

`````

=> print uenvcmd
## Error: "uenvcmd" not defined  <--------------- no compiled-in default
=> run loadbootenv 
245 bytes read in 36 ms (5.9 KiB/s)
=> run importbootenv
Importing environment from /boot/uEnv.txt ...
=> print uenvcmd    
uenvcmd=echo "testing uenvcmd..."; <--------------- now set from /boot/uEnv.txt
=> 
````

# Altera Software Installation

Quartus Prime Lite Edition, v15.1 currently QuartusSetup-15.1.2.193-linux.run
SoC Embedded Design Suite, v15.1, currently SoCEDSSetup-15.1.0.185-linux.run


hints: http://www.alterawiki.com/wiki/SoCEDSGettingStarted
http://www.armadeus.com/wiki/index.php?title=Quartus_installation_on_Linux
