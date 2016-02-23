# Configure Postfix on OpenWRT
 
[postfix-on-openwrt](http://openwrt-devel.openwrt.narkive.com/uOHcPQ5r/postfix-on-openwrt)
```Bash
#!/bin/sh
if [ `grep -c postfix /etc/passwd` -eq 0 ]
then
echo "postfix:x:34:" >> /etc/group
echo "postdrop:x:35:" >> /etc/group
echo "postfix:!:34:34::/var:/bin/false" >> /etc/passwd
fi
```

`
swaks -t "service@pear.hk" --header "Subject: RADICA-Pear Fog Email Delivery Test" --body "RADICA-Pear Fog Email Delivery Test \n\n\nFrom: NetGear R8000 in UST." --from "ust@ust.supear.cn" --ehlo "ust.supear.cn"
`


# Tips: 
1. `97.199.89.143.in-addr.arpa` this form of EHLO might bypass some filters;
2. to be added