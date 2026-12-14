# Packet Flow

Conceptual flow based on lab addressing. Timing and responses are illustrative.

```mermaid
flowchart TD
 A["192.168.1.11"] -->|Gateway 192.168.1.1| H["HOME-R1"]
 H -->|Source becomes 203.0.113.2| I["ISP-R1"]
 I -->|Next hop 198.51.100.2| D["DC-R1"]
 D -->|Connected LAN| W["192.0.2.20 TCP 80"]
```
