[Project overview](../README.md)

# DHCP Administration

HOME-R1 serves its local LAN. Excluding .1 through .9 protects the gateway and reserves room for static devices. The pool supplies the mask, first hop and remote resolver. A lease can be valid before the path to that resolver works.

```text
ip dhcp excluded-address 192.168.1.1 192.168.1.9
ip dhcp pool HOME-NETWORK
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 192.0.2.10
 exit
```

Select DHCP on each PC. Compare `ipconfig /all` with `show ip dhcp binding` and `show ip dhcp pool`. The two client panels confirm distinct leases with the same gateway and DNS settings.

![pool and exclusions](../screenshots/03-DHCP/pool-and-exclusions.png)

![client a](../screenshots/03-DHCP/client-a.png)

![client b](../screenshots/03-DHCP/client-b.png)
