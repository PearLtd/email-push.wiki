

```Bash
swaks -t "service@pear.hk" --header "Subject: RADICA-Pear Fog Email Delivery Test" --body "RADICA-Pear Fog Email Delivery Test \n\n\nFrom: NetGear R8000 in UST." --from "ust@ust.supear.cn" --ehlo "ust.supear.cn"
```

`swaks -t "francis.kwok@radicasys.com" --header "Subject: RADICA-Pear Fog Email Delivery Test" --body "RADICA-Pear Fog Email Delivery Test \r\nFrom: NetGear R8000 in UST." --from "ust@ust.supear.cn" --ehlo "97.199.89.143.in-addr.arpa"`

# Tips: 
1. `97.199.89.143.in-addr.arpa` this form of EHLO might bypass some filters;
2. to be added