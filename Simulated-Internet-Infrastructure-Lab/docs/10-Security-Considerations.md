[Project overview](../README.md)

# Security Considerations

ACL 1 classifies NAT sources. It applies no interface filtering policy. Translation state alone cannot enforce a firewall policy or identify a signed-in user. No unsolicited inbound test is claimed.

For an IAM investigation, a shared WAN IP is ambiguous. Correlate timestamp, protocol, translated port and destination with NAT records, then compare the private address with the DHCP lease and authentication logs. The lab did not implement identity logging.

Next experiments could separate servers with VLANs, enforce an explicit access policy and monitor denied connections. Keep HTTP in the isolated lab.
