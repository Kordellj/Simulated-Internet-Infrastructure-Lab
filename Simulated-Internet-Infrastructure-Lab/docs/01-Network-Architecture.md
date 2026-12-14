[Project overview](../README.md)

# Network Architecture

Two PCs share a Catalyst 2960. Three Cisco 1941 routers separate the residential LAN, provider and data center. A second 2960 connects the three servers. The switches learn MAC addresses locally. Each router selects a next hop and rebuilds the Ethernet header for its outgoing link.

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

The original workspace below shows the build before router links came up. Device names beneath the PCs were cropped for privacy.

![initial layout](../screenshots/01-Topology/initial-layout.png)
