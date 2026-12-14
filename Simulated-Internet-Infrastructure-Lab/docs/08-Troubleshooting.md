[Project overview](../README.md)

# Troubleshooting

I used staged tests to separate routing from translation. Missing routes describe intermediate states. The captures do not establish whether each omission was accidental.

| Test and symptom | Diagnosis and check | Change, result and lesson |
|---|---|---|
| 1 · HOME-R1 reached both ISP addresses 5/5. A client timed out at the ISP. | Compare `ping 203.0.113.1` from both origins. Router traffic can use the WAN source. | Keep the working link. Test the private source separately. Router success only establishes its own path. |
| 2 · The client reached 203.0.113.2 but received no ISP reply. | ISP `show ip route` had neither 192.168.1.0/24 nor a default. The ISP could not route a reply to the private source. | Use the connected WAN address via PAT. The later ISP ping succeeded. Always check the reply destination. |
| 3 · Two clients needed one WAN address. | Check `show access-lists` and `show ip nat translations` while both generate traffic. | Mark inside and outside, select the LAN with ACL 1 and enable overload. Distinct TCP ports identified each session. |
| 4 · ISP reachable, DNS IP unreachable. | ISP `show ip route` lacked 192.0.2.0/24. A numeric ping bypasses DNS. | Route that prefix via 198.51.100.2. Later server replies confirm the complete path after routing changes. PAT alone cannot choose a route. |
| 5 · Replies from the server LAN needed a route to 203.0.113.2. | Check DC-R1 with `show ip route 203.0.113.2`. The notes identify a missing return path. No isolated DC table capture was available. | Set the default via 198.51.100.1. Final pings confirm two-way reachability, without isolating this change. |
| 6 · First probe to .30 timed out, three replies followed. | ARP learning could delay a first probe. Check `show arp` and watch ARP in Simulation mode to confirm. | No change attributed to ARP. Later hostname test passed 4/4. Repeat before changing routes. |

Compare the early client failures below with the later ISP replies and [final tests](09-Connectivity-Validation.md).

![private client timeouts](../screenshots/08-Troubleshooting/private-client-timeouts.png)

![isp reachable dns unreachable](../screenshots/08-Troubleshooting/isp-reachable-dns-unreachable.png)
