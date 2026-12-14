[Project overview](../README.md)

# NAT and PAT

Both clients selected TCP source port **1025** for the same destination. Reading across the final table on HOME-R1 shows how the router kept the flows separate.

| Inside local | Inside global | Outside local and global |
|---|---|---|
| 192.168.1.10:1025 | 203.0.113.2:1025 | 192.0.2.20:80 |
| 192.168.1.11:1025 | 203.0.113.2:1024 | 192.0.2.20:80 |

A reply from Web 1 to TCP port 1024 on the shared address belongs to Client B. HOME-R1 restores the destination to 192.168.1.11 port 1025. The same capture shows both clients reaching .30 on TCP 80 and querying .10 on UDP 53.

```mermaid
sequenceDiagram
 participant A as Client A
 participant B as Client B
 participant H as HOME-R1
 participant W as Web 1
 A->>H: TCP from .10 port 1025
 H->>W: 203.0.113.2 port 1025
 B->>H: TCP from .11 port 1025
 H->>W: 203.0.113.2 port 1024
 W-->>H: To port 1024
 H-->>B: To .11 port 1025
 W-->>H: To port 1025
 H-->>A: To .10 port 1025
```

The inside local address identifies the original client. Inside global represents it beyond HOME-R1. Outside local is the server address seen from home and outside global is its external address. They match because only the home source changes here.

G0/0 faces clients and G0/1 faces the provider. ACL 1 selects sources for translation. Wildcard zero bits must match and the final 255 ignores the host octet. Overload reuses the WAN address across flows.

```text
interface GigabitEthernet0/0
 ip nat inside
 exit
interface GigabitEthernet0/1
 ip nat outside
 exit
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload
```

Dynamic entries are created on demand. Extended entries include protocol and port or identifier details. ICMP echo uses identifiers such as 35 and 5 instead of transport ports.

One snapshot shows eight dynamic entries, all eight extended, with 28 hits, 28 misses and 20 expired translations. Hits found an existing mapping. Misses required further processing and can lead to a new mapping. Expirations count aged-out entries. These counters do not measure packet loss. ACL 1 recorded 24 matches in a separate view. The final table below shows the TCP and UDP mappings.

![icmp statistics](../screenshots/05-NAT-PAT/icmp-statistics.png)

![tcp udp acl](../screenshots/05-NAT-PAT/tcp-udp-acl.png)
