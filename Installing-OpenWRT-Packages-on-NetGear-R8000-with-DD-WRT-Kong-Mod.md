The targeted devices are NetGear R7000/R8000, especially the latter. 
By far there is no official DD-WRT ROM for R8000. The only stable ROM is [Kong Mod](http://www.desipro.de/ddwrt/K3-AC-Arm/). 

Kong has a [simple tutorial](http://tips.desipro.de/2013/04/17/simple-opkg-tutorial/) for installing OPKG on his DD-WRT ROM. However, he deleted his own [package repository](http://www.dd-wrt.com/phpBB2/viewtopic.php?p=940601&sid=cb38b2151628350540ecc9d689d1944d) in late 2014 due to some [reasons](http://n3yang.com/archives/2014/10/30/%E8%A7%A3%E5%86%B3%E5%88%B7dd-wrt-kongac-build%E5%90%8E%E6%97%A0%E6%B3%95%E4%BD%BF%E7%94%A8ipkg-update/). 

Here I found a way to manually install `opkg` on Kong Mod and enable it to install any OpenWRT `.ipk` package: 

1. Prepare a USB drive and plug it into your R8000. 
2. Log in `192.168.1.1`, `Services`--->`USB`, copy the UUID of your USB drive and mount it to `/opt`.
3. Kong Mod has a `bootstrap`script to install opkg, though the addresses in it are not accessible now. You may `vi` to view it. 
4. [This](http://www.dd-wrt.com/wiki/index.php/Optware_on_K3-AC-ARM) is a modified [`optware_setup`](http://debian.keithdunnett.net/ddwrt/optware_setup) that helps resolve the problem. But in Kong Mod, there is a new problem: wget/curl are compiled with no SSL/TLS support. 
5. Find the URL strings start with `https` in [`optware_setup`](http://debian.keithdunnett.net/ddwrt/optware_setup). Use my own web server, I made small modifications, resulting in 2 files [optware_setup](http://pear.ac.cn:8080/r8000/optware_setup) and [functions.sh](http://pear.ac.cn:8080/r8000/functions.sh). SCP them into `/opt/` of your router, then execute... 

6. Install the latest `libc`. Do not forget to specify the path of `opkg.conf`. Like: 
`opkg install libc_1.1.11-1_bcm53xx.ipk -f /opt/etc/opkg.conf`

7. Install the latest `postfix` or `nail` (your packages)...

Here are `mailx` and `postfix` e-mail servers successfully (manually) installed: 

![https://scontent.xx.fbcdn.net/hphotos-xft1/v/t1.0-9/12541157_818951768215457_6586430469098209348_n.jpg?oh=3c4d3b8ac296d49858d9a4c0440ca0bf&oe=5734214D](https://scontent.xx.fbcdn.net/hphotos-xft1/v/t1.0-9/12541157_818951768215457_6586430469098209348_n.jpg?oh=3c4d3b8ac296d49858d9a4c0440ca0bf&oe=5734214D)


References:
[1](http://ganky.vicp.net/?id=4) 
[2](http://www.howtogeek.com/98408/how-to-install-additional-software-on-your-router-dd-wrt/)
[3](https://wiki.openwrt.org/toh/netgear/r7000?s[]=r7000)
[4](https://wiki.openwrt.org/toh/netgear/r8000)