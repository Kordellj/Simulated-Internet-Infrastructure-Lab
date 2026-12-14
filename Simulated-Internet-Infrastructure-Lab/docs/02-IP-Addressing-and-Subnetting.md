[Project overview](../README.md)

# IP Addressing and Subnetting

| Device | G0/0 or host address | G0/1 | Next hop or gateway |
|---|---|---|---|
| Clients A and B | 192.168.1.10 and .11 /24 | — | 192.168.1.1 |
| HOME-R1 | 192.168.1.1/24 | 203.0.113.2/30 | 203.0.113.1 |
| ISP-R1 | 203.0.113.1/30 | 198.51.100.1/30 | 198.51.100.2 for server LAN |
| DC-R1 | 198.51.100.2/30 | 192.0.2.1/24 | 198.51.100.1 |
| DNS and HTTP servers | 192.0.2.10, .20 and .30 /24 | — | 192.0.2.1 |

CIDR counts fixed network bits. Each LAN (192.168.1.0/24 and 192.0.2.0/24) uses 255.255.255.0 and leaves eight host bits, giving 254 conventional host addresses after network and broadcast.

203.0.113.0/30 and 198.51.100.0/30 use 255.255.255.252. Two host bits give four addresses on each link. The .0 identifies the subnet, .1 and .2 are neighbors and .3 is broadcast. The three external ranges come from RFC 5737 documentation space. All traffic stayed inside Packet Tracer.
