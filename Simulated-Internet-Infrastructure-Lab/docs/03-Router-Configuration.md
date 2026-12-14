[Project overview](../README.md)

# Router Configuration

These are reconstructions from the lab notes and captures. On fresh simulated routers, enter privileged mode, then global configuration. Assign each interface its local address and enable it with `no shutdown`. Check both status columns with `show ip interface brief`. Accept the default destination when saving. The captures show intermediate work.
## [HOME-R1](../configs/HOME-R1.txt)

```text
enable
configure terminal
hostname HOME-R1
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
interface GigabitEthernet0/1
 ip address 203.0.113.2 255.255.255.252
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip dhcp excluded-address 192.168.1.1 192.168.1.9
ip dhcp pool HOME-NETWORK
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 192.0.2.10
 exit
interface GigabitEthernet0/0
 ip nat inside
 exit
interface GigabitEthernet0/1
 ip nat outside
 exit
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload
end
copy running-config startup-config
```


## [ISP-R1](../configs/ISP-R1.txt)

```text
enable
configure terminal
hostname ISP-R1
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.252
 no shutdown
 exit
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.252
 no shutdown
 exit
ip route 192.0.2.0 255.255.255.0 198.51.100.2
end
copy running-config startup-config
```


## [DC-R1](../configs/DC-R1.txt)

```text
enable
configure terminal
hostname DC-R1
interface GigabitEthernet0/0
 ip address 198.51.100.2 255.255.255.252
 no shutdown
 exit
interface GigabitEthernet0/1
 ip address 192.0.2.1 255.255.255.0
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 198.51.100.1
end
copy running-config startup-config
```



![home interfaces](../screenshots/02-Router-Configuration/home-interfaces.png)

![isp interfaces](../screenshots/02-Router-Configuration/isp-interfaces.png)
