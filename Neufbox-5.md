# Hardware information
TODO

# Image generation
Clone the neufbox5 branch.

Configure the following items in the menuconfig :
```
Target System --->
  (X) Cavium Networks Octeon
Target Profile --->
  (X) SFR Neufbox 5
Target Images  --->
  [*] squashfs --->
     (64) Block size (in KiB)
```

# Flash from bootloader
Execute the following commands from the OpenWRT repository to put the rootfs in the /tftpboot directory :
```
tar -xf bin/octeon/openwrt-octeon-neufbox5-squashfs-sysupgrade.tar -C /tmp && mv /tmp/sysupgrade-neufbox5/kernel /tftpboot && mv /tmp/sysupgrade-neufbox5/root /tftpboot
```

Execute the following commands on U-Boot :
Flash the kernel :
```
tftpboot 100000 kernel; protect off 0xbec80000 0xbef7ffff; erase 0xbec80000 0xbef7ffff; cp.b $(fileaddr) 0xbec80000 $(filesize)
```
Flash the rootfs :
```
tftpboot 100000 root; protect off 0xbef80000 0xbfafffff; erase 0xbef80000 0xbfafffff; cp.b $(fileaddr) 0xbef80000 $(filesize)
```

# Flash from Linux
You can either use OpenWRT *sysupgrade* tool to upgrade the router firmware from command line or the Luci web interface *Backup/Flash Firmware* page.

