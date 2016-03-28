misc scribblings, ignore

# fetch deb.machinekit.io gpg pubkey

`````
gpg --keyserver keyserver.ubuntu.com --recv 499BE968
gpg --export --armor 43DDF224 >omap-image-builder/target/keyring/deb.machinekit.io.pubkey.asc
````


# build kernel package

mah@next:~/src$
git clone https://github.com/RobertCNelson/stable-kernel.git

# machinekit jessie image
./setup_sdcard.sh --mmc /dev/sdb --dtb beaglebone

