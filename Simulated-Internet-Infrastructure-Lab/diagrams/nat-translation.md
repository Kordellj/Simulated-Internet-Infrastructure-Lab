# Nat Translation

Conceptual flow based on lab addressing. Timing and responses are illustrative.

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
