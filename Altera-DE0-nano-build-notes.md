# u-boot

assumes arm host.

````
apt install device-tree-compiler
git clone git://git.denx.de/u-boot.git
cd u-boot/
git checkout v2016.03 -b tmp

make mrproper
make socfpga_de0_nano_soc_defconfig
make u-boot-with-spl.sfp

root@j1900:/# fdisk /dev/sdb

Welcome to fdisk (util-linux 2.25.2).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.


Command (m for help): p
Disk /dev/sdb: 3.7 GiB, 3997171712 bytes, 7806976 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xd68e23ba

Device     Boot Start     End Sectors  Size Id Type
/dev/sdb1        2048    4095    2048    1M a2 unknown
/dev/sdb2        4096 7806975 7802880  3.7G 83 Linux

dd if=/tmp/xxx/u-boot-with-spl.sfp of=/dev/sdb1 bs=512 conv=notrunc
```