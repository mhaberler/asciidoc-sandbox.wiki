misc scribblings, ignore

# fetch deb.machinekit.io gpg pubkey

`````
gpg --keyserver keyserver.ubuntu.com --recv 499BE968
gpg --export --armor 43DDF224 >omap-image-builder/target/keyring/deb.machinekit.io.pubkey.asc
````


# build kernel package

mah@next:~/src$
git clone https://github.com/RobertCNelson/stable-kernel.git

# machinekit jessie write SD Image
./setup_sdcard.sh --mmc /dev/sdb --dtb beaglebone


# create img file:

`````
mah@cubox-i:~/omap-image-builder/deploy/debian-8.3-machinekit-armhf-2016-03-28$

./setup_sdcard.sh --img-4gb bone-debian-8.3-machinekit-armhf-2016-03-28 --dtb beaglebone --bbb-old-bootloader-in-emmc --rootfs_label rootfs --hostname beaglebone --enable-systemd
`````


#extracting root fs

`	tar --numeric-owner --preserve-permissions --verbose -xf "${DIR}/${ROOTFS}" -C ${TEMPDIR}/disk/`


