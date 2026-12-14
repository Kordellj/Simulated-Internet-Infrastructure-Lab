# Network Topology

Conceptual flow based on lab addressing. Timing and responses are illustrative.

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
