== make the BB work with Realtek USB WiFi sticks

I have three Wifi USB sticks, and got them all to work; I just tried one in Access Point mode:

- TL-WN725N Ver 2.0 (label at bottom of carton), recommended
- Edimax EW-7811Un
- a TP-Link http://www.patriotmemory.com/product/detail.jsp?prodline=6&catid=97&prodgroupid=163&id=1198&type=24[PCUSBW1150]

The stock kernel drivers are useless, we need to build our own; the TL-WN725N needs a 8188eu.ko module, whereas the other twoo need a 8192cu.ko module. 

For the 8188eu.ko module, I found this to work: 

 mah@mah2:~$  git clone https://github.com/lwfinger/rtl8188eu.git
 mah@mah2:~$  cd rtl8188eu/
 mah@mah2:~/rtl8188eu$  make KSRC=/home/cdsteinkuehler/linux-dev/KERNEL/ CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm
 mah@mah2:~/rtl8188eu$ ls -l 8188eu.ko
 -rw-r--r-- 1 mah mah 857799 Mar 12 07:40 8188eu.ko

Transferred this 8188eu.ko file back to the BB. 

For the 8192cu.ko module, I followed instructions from: http://www.codealpha.net/864/how-to-set-up-a-rtl8192cu-on-the-beaglebone-black-bbb/ ; the driver needs to be compiled with an unpacked kernel source, so I did this on mah.priv.at and refer to /home/cdsteinkuehler/linux-dev/KERNEL/ which right now has the 3.8.13xenomai-bone41 build in it. So:

 mah@mah2:~ git clone git://github.com/cmicali/rtl8192cu_beaglebone.git
 mah@mah2:~ cd rtl8192cu_beaglebone/

 mah@mah2:~/rtl8192cu_beaglebone$ make KSRC=/home/cdsteinkuehler/linux-dev/KERNEL/ CROSS_COMPILE=arm-linux-gnueabihf-
 make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -C /home/cdsteinkuehler/linux-dev/KERNEL/ M=/home/mah/rtl8192cu_beaglebone modules
 make[1]: Entering directory `/home/cdsteinkuehler/linux-dev/KERNEL'
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_cmd.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_security.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_debug.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_io.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_ioctl_query.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_ioctl_set.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_ieee80211.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_mlme.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_mlme_ext.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_wlan_util.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_pwrctrl.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_rf.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_recv.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_sta_mgt.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_xmit.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_p2p.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_br_ext.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/rtw_iol.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/core/efuse/rtw_efuse.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/hal_init.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/rtl8192c_hal_init.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/rtl8192c_phycfg.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/rtl8192c_rf6052.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/rtl8192c_dm.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/rtl8192c_rxdesc.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/rtl8192c_cmd.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/rtl8192c_mp.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/usb/usb_ops_linux.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/usb/usb_halinit.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/usb/rtl8192cu_led.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/usb/rtl8192cu_xmit.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/usb/rtl8192cu_recv.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/rtl8192c_sreset.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/hal/rtl8192c/usb/Hal8192CUHWImg.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/os_dep/osdep_service.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/os_dep/linux/os_intfs.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/os_dep/linux/usb_intf.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/os_dep/linux/ioctl_linux.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/os_dep/linux/xmit_linux.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/os_dep/linux/mlme_linux.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/os_dep/linux/recv_linux.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/os_dep/linux/ioctl_cfg80211.o
 CC [M]  /home/mah/rtl8192cu_beaglebone/os_dep/linux/rtw_android.o
 LD [M]  /home/mah/rtl8192cu_beaglebone/8192cu.o
 Building modules, stage 2.
 MODPOST 1 modules
 CC      /home/mah/rtl8192cu_beaglebone/8192cu.mod.o
 LD [M]  /home/mah/rtl8192cu_beaglebone/8192cu.ko
 make[1]: Leaving directory `/home/cdsteinkuehler/linux-dev/KERNEL'
 mah@mah2:~/rtl8192cu_beaglebone$ ls -l 8192cu.ko
 -rw-r--r-- 1 mah mah 554550 Mar 11 23:48 8192cu.ko

Transferred this 8192cu.ko file back to the BB. 

On the BB, move both drivers to destination:

 linuxcnc@arm:~$ sudo mv 8188eu.ko 8192cu.ko /lib/modules/3.8.13xenomai-bone41/kernel/drivers/net/wireless/

 linuxcnc@arm:~$ cd /lib/modules/3.8.13xenomai-bone41/kernel/drivers/net/wireless/
 linuxcnc@arm:/lib/modules/3.8.13xenomai-bone41/kernel/drivers/net/wireless$ ls -l
total 1592
 -rw-r--r-- 1 root root 857799 Mar 12 06:43 8188eu.ko
 -rw-r--r-- 1 root root 554550 Mar 12 05:33 8192cu.ko

Next, blacklisted the native drivers:

  $ cat /etc/modprobe.d/blacklist.conf 
  # Blacklist native RealTek 8188CUs drivers
  blacklist rtl8192cu
  blacklist rtl8192c_common
  blacklist rtlwifi

Reboot with wifi stick in, depending on the wifi stick either driver should be now visible (this is with the TL-WN725N active):


 linuxcnc@arm:~$ lsmod 
 Module                  Size  Used by
 cpufreq_userspace       2002  0 
 g_multi                47408  0 
 libcomposite           13888  1 g_multi
 nfsd                  187593  2 
 8188eu                663614  0   <------------------
 evdev                   6814  1 

 linuxcnc@arm:~$ lsusb 
 Bus 001 Device 002: ID 0bda:8179 Realtek Semiconductor Corp.  <------------------
 Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
 Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub

To enable the BB to connect via wifi to an existing access point, go from here:

 /etc/network/interfaces :

 # WiFi Example
 auto wlan0
 iface wlan0 inet dhcp
     wpa-ssid "essid"
     wpa-psk  "password"

 run 'ifdown wlan0', then 'ifup wlan0'. With some luck the BB connects and gets an IP address for wlan0.

== make the BB work with Realtek USB Wifi sticks as Access Point

We'll configure interface wlan0 to 'NAT through eth0'. This means if the beaglebone has Internet connectivity through eth0, so will have the WiFi clients. The config files below will configure your AP to use:

  SSID machinekit
  password beaglebone 
  encryption WPA2 PSK

The setup requires 'hostapd', however the hostapd binary from debian dont work and segfaults. But to get the config files, install the hostapd package nevertheless:

  $ sudo apt-get install hostapd

That leaves a binary /usr/sbin/hostapd which is broken. Remove it:
 
  $ sudo rm -f /usr/sbin/hostapd

Now we build a working hostapd. Fortunately there is one in the https://github.com/lwfinger/rtl8188eu repo which we built the driver from on mah.priv.at; however we need to build this on the BB now:

On the BB, do this:

 linuxcnc@arm:~$ mkdir src; cd src
 linuxcnc@arm:~/src$ git clone https://github.com/lwfinger/rtl8188eu
 linuxcnc@arm:~/src$ cd rtl8188eu/hostapd-0.8/
 linuxcnc@arm:rtl8188eu/hostapd-0.8$ cp defconfig .config
 linuxcnc@arm:rtl8188eu/hostapd-0.8$ make
 linuxcnc@arm:rtl8188eu/hostapd-0.8$ sudo make install

This will install our new hostapd in /usr/local/bin/hostapd.

Adapt /etc/init.d/hostapd to refer to the proper path - change DAEMON_SBIN to read:

 DAEMON_SBIN=/usr/local/bin/hostapd

next, enable hostapd on startup, so edit /etc/default/hostapd to read:

linuxcnc@arm:~/src$ cat /etc/default/hostapd 

 ...
 DAEMON_CONF="/etc/hostapd-bone.conf"
 ...
 DAEMON_OPTS="-d"

create a /etc/hostapd-bone.conf like so:

 #logger_syslog_level=0
 # Wifi device
 interface=wlan0
 # netlink driver not present/needed
 #driver=nl80211
 # AP-Name
 ssid=machinekit
 # frequency
 channel=1
 # up to 54Mbit, also 802.11 and 802.11b
 hw_mode=g
 # auth mode "Open System Authentication" 
 auth_algs=1
 # accept only WPA2
 wpa=2
 # Pre-Shared-Key (PSK) , cleartext
 # <my-super-secret-password, 8chars min>
 wpa_passphrase=beaglebone 

Now we need DHCP service on wlan0, so we edit /etc/udhcpd.conf to read:

 # see http://sssg1.whoi.edu/swap2/sources/build/etc/udhcpd/udhcpd.conf.sample
 interface  wlan0
 start      172.29.0.2
 end        172.29.255.254
 max_leases 100
 opt dns 	172.29.0.1 8.8.8.8  8.8.4.4
 opt router	172.29.0.1
 opt subnet 	255.255.0.0
 opt domain	local
 opt lease	864000		# 10 days of seconds

We use an 'exotic' 172.x subnet to avoid collisions with first-level NAT in front of eth0. This makes it more likely Internet connectivity works with Wifi clients if eth0 already has an Internet connection using NAT.

We need two more shell scripts to configure the NAT:

/etc/init-wlan-ap is for starting the NAT and reads:

 #!/bin/bash
 # Enable NAT
 iptables --flush
 iptables --table nat --flush
 iptables --delete-chain
 iptables --table nat --delete-chain
 iptables --table nat --append POSTROUTING --out-interface $2 -j MASQUERADE
 iptables --append FORWARD --in-interface $1 -j ACCEPT
 sysctl -w net.ipv4.ip_forward=1
 service udhcpd restart
 

The other file /etc/stop-wlan-ap is for stopping the NAT and reads:

 #!/bin/bash
 iptables --flush
 iptables --delete-chain
 service udhcpd stop

make these files executable:

 chmod +x /etc/init-wlan-ap /etc/stop-wlan-ap

Finally we need to enable wlan0 in /etc/network/interfaces, so add:

 auto wlan0
	iface wlan0 inet static
	address 172.29.0.1
	netmask 255.255.0.0
	broadcast 172.29.255.255
	up /etc/init-wlan-ap wlan0 eth0 up
	up service hostapd restart
	down /etc/stop-wlan-ap
	down service hostapd stop

that's all! just 237 or so easy steps! Reboot and you should be in business - the AP should now be visible and a client connected should get an IP address in the 172.29.0.x range.
