![Illustrative banner](Simulated-Internet.png)

# Simulated Internet Infrastructure and NAT/PAT Lab

**Kordell Jackson** · Independent Cisco Packet Tracer lab · December 2026

![IOS](https://img.shields.io/badge/Cisco-IOS-006488) ![IPv4](https://img.shields.io/badge/IPv4-NAT%2FPAT-064575) ![Services](https://img.shields.io/badge/Services-DHCP%20%2B%20DNS-007675)

**Why could my router reach the ISP while the PCs behind it timed out?** I built a residential network, a simulated ISP and a small data center to follow a request in both directions. The ISP knew the home WAN, but had no route back to the private LAN. I configured PAT at the edge and completed the routes between the provider and server network.

## Two clients, one address

Both clients selected TCP source port **1025** for the same destination. Reading across the final table on HOME-R1 shows how the router kept the flows separate.

| Inside local | Inside global | Outside local and global |
|---|---|---|
| 192.168.1.10:1025 | 203.0.113.2:1025 | 192.0.2.20:80 |
| 192.168.1.11:1025 | 203.0.113.2:1024 | 192.0.2.20:80 |

A reply from Web 1 to TCP port 1024 on the shared address belongs to Client B. HOME-R1 restores the destination to 192.168.1.11 port 1025. The same capture shows both clients reaching .30 on TCP 80 and querying .10 on UDP 53.

![tcp udp acl](screenshots/05-NAT-PAT/tcp-udp-acl.png)

## Network layout


```mermaid
flowchart TD
 A["Client A · .10"] --- S["Home 2960"]
 B["Client B · .11"] --- S
 S --- H["HOME-R1 · PAT"]
 H ---|203.0.113.0/30| I["ISP-R1"]
 I ---|198.51.100.0/30| D["DC-R1"]
 D --- T["Data center 2960"]
 T --- N["DNS · 192.0.2.10"]
 T --- W["HTTP · 192.0.2.20"]
 T --- Z["HTTP · 192.0.2.30"]
```

| Device | G0/0 or host address | G0/1 | Next hop or gateway |
|---|---|---|---|
| Clients A and B | 192.168.1.10 and .11 /24 | — | 192.168.1.1 |
| HOME-R1 | 192.168.1.1/24 | 203.0.113.2/30 | 203.0.113.1 |
| ISP-R1 | 203.0.113.1/30 | 198.51.100.1/30 | 198.51.100.2 for server LAN |
| DC-R1 | 198.51.100.2/30 | 192.0.2.1/24 | 198.51.100.1 |
| DNS and HTTP servers | 192.0.2.10, .20 and .30 /24 | — | 192.0.2.1 |

[Original topology during assembly](screenshots/01-Topology/initial-layout.png) · [Router configurations](docs/03-Router-Configuration.md) · [Troubleshooting log](docs/08-Troubleshooting.md)

## Before and after

The PC could reach the home router’s outside address. Its next test, one hop farther, failed. Comparing source addresses exposed the missing return route.

![private client timeouts](screenshots/08-Troubleshooting/private-client-timeouts.png)

I used ACL 1 to select home addresses for translation and overloaded the outside interface. The ISP also needed a route to the server LAN and DC-R1 needed a path back.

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

The trace to 192.0.2.20 returned **192.168.1.1 → 203.0.113.1 → 198.51.100.2 → 192.0.2.20**. Three routers forward the packet. The fourth entry is the destination. Both switches forward frames without decrementing IP TTL.

Both names resolved to the expected addresses. Each final hostname ping received **4 of 4 replies, 0% loss**. TTL 125 is consistent with replies starting at 128 and crossing three routers. The received value alone cannot establish the starting TTL.

![lookups and final pings](screenshots/06-DNS/lookups-and-final-pings.png)

## Lab guide

- [Network Architecture](docs/01-Network-Architecture.md)
- [IP Addressing and Subnetting](docs/02-IP-Addressing-and-Subnetting.md)
- [Router Configuration](docs/03-Router-Configuration.md)
- [DHCP Administration](docs/04-DHCP-Administration.md)
- [Static and Default Routing](docs/05-Static-and-Default-Routing.md)
- [NAT and PAT](docs/06-NAT-and-PAT.md)
- [DNS and Web Services](docs/07-DNS-and-Web-Services.md)
- [Troubleshooting](docs/08-Troubleshooting.md)
- [Connectivity Validation](docs/09-Connectivity-Validation.md)
- [Security Considerations](docs/10-Security-Considerations.md)

## What I took away

A router ping and a workstation ping can test different return paths. I now check the source, destination and next hop in each direction before changing a service. For identity investigations, two clients sharing a WAN address also shows why an IP alone cannot identify a user.

ACL 1 selects NAT traffic. A firewall requires its own policy. My next test would separate DNS and web traffic with VLANs and compare allowed and denied connections before adding redundant routes.

**Evidence scope** · Original Packet Tracer captures cropped for privacy. IOS files are reconstructions. External addresses use documentation ranges. The original simulation file, browser rendering and inbound tests are outside this evidence set.
