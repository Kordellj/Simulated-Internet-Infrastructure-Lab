# Dns Http

Conceptual flow based on lab addressing. Timing and responses are illustrative.

```mermaid
sequenceDiagram
 participant C as Client
 participant N as DNS
 participant W as Web 1
 C->>N: UDP 53 lookup www.jacksontech.test
 N-->>C: A record 192.0.2.20
 C->>W: TCP 80 connection
 W-->>C: Expected HTTP response after request
```
