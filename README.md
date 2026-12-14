![Simulated Internet — Kordell Jackson](Simulated-Internet.png)

# Simulated Internet Infrastructure and NAT/PAT Lab

**Kordell Jackson · Independent Cisco Packet Tracer project · December 2026**

Why could my home router reach the provider while the computers behind it timed out? I built a simulated home network, ISP and data center to follow a request in both directions.

[**Explore the complete lab →**](Simulated-Internet-Infrastructure-Lab/)

## Three things I learned

- A successful router ping only confirms the path for that source. The client can have a different return path.
- Two computers can contact the same web server using the same source port. PAT lets the router distinguish their replies.
- A shared address alone cannot identify a user. That matters when investigating sign-ins in identity and access management.
