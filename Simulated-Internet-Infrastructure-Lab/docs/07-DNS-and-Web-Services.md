[Project overview](../README.md)

# DNS and Web Services

On the simulated DNS server enable DNS and add A records for `www.jacksontech.test` → 192.0.2.20 and `www.jacksonstore.test` → 192.0.2.30. Set each server gateway to 192.0.2.1. Enable HTTP on each web server and use distinct index pages to test which site answers.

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

This is the expected application sequence. DNS answers and TCP 80 translations are visible. Browser rendering remains unverified.
