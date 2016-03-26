# Preparing the SD image

The layout is:
- a 1MB size partition with ID A2 which contains u-boot-with-spl.sfp . The primary boot loader looks for a
partition with ID A2 and transfers control there.
- the root partition (ext4).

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
git clone -b v2016.03-terasic-de0-nano-machinekit --single-branch https://github.com/mhaberler/u-boot
cd u-boot/

make mrproper
make socfpga_de0_nano_soc_defconfig
make
# this leaves u-boot-with-spl.sfp in the current directory
````

# Installing u-boot

DD u-boot to the partition with ID A2:

````
dd if=<u-boot-build-directory>/u-boot-with-spl.sfp of=/dev/sdb1 bs=512 conv=notrunc
````

# Root filesystem
Install as desired to the second partition.

# Files in /boot
By default u-boot will load from boot:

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
