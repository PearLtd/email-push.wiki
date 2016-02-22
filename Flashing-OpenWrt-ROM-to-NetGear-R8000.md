#### ssh to the router: 
``` Bash
ssh root@192.168.1.1
```
#### Download the official OpenWrt ROM 
``` Bash
wget https://downloads.openwrt.org/snapshots/trunk/bcm53xx/generic/openwrt-bcm53xx-netgear-r8000-squashfs.chk
```

#### Using a Hex/Binary Editor, like `vim`, `PilotEdit`, to delete the beginning 58 bytes of the .chk file. 
The modified file should start with `HDR0`

#### Flash the ROM
``` Bash
mtd -r write openwrt-bcm53xx-netgear-r8000-squashfs.chk firmware
```

#### Reboot

#### [Optional] Change/Clone Mac Address if necessary
http://www.8devices.com/wiki/openwrt:recipes:change_mac_address

#### ssh to the router, install LuCI. 
``` Bash
opkg update
opkg install luci
```
You may also want to install a language pack:
``` Bash
opkg list | grep luci-i18n-
opkg install luci-i18n-xxx-zh-cn
```
Start and enable the built-in web server
``` Bash
/etc/init.d/uhttpd start
/etc/init.d/uhttpd enable
```

#### Browse `http://192.168.1.1`, set anything you want...