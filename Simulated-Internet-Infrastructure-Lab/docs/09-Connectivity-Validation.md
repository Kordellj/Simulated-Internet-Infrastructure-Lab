[Project overview](../README.md)

# Connectivity Validation

The trace to 192.0.2.20 returned **192.168.1.1 → 203.0.113.1 → 198.51.100.2 → 192.0.2.20**. Three routers forward the packet. The fourth entry is the destination. Both switches forward frames without decrementing IP TTL.

Both names resolved to the expected addresses. Each final hostname ping received **4 of 4 replies, 0% loss**. TTL 125 is consistent with replies starting at 128 and crossing three routers. The received value alone cannot establish the starting TTL.

```text
tracert 192.0.2.20
nslookup www.jacksontech.test
nslookup www.jacksonstore.test
ping www.jacksontech.test
ping www.jacksonstore.test
```

Run these on a home PC. A successful lookup checks the record. Echo replies check IP reachability. Test HTTP separately in the browser.

![web server trace](../screenshots/07-Validation/web-server-trace.png)

![lookups and final pings](../screenshots/06-DNS/lookups-and-final-pings.png)
