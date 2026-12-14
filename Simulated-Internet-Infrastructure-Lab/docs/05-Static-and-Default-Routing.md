[Project overview](../README.md)

# Static and Default Routing

The home default sends unknown destinations to the provider. The ISP needs a specific route because neither attached WAN contains the servers. DC-R1 sends replies for the translated source back to the ISP. The provider already has a connected route to the home WAN. Each next hop belongs to an adjacent subnet.
**HOME-R1**

```text
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```


**ISP-R1**

```text
ip route 192.0.2.0 255.255.255.0 198.51.100.2
```


**DC-R1**

```text
ip route 0.0.0.0 0.0.0.0 198.51.100.1
```



```mermaid
flowchart TD
 A["192.168.1.11"] -->|Gateway 192.168.1.1| H["HOME-R1"]
 H -->|Source becomes 203.0.113.2| I["ISP-R1"]
 I -->|Next hop 198.51.100.2| D["DC-R1"]
 D -->|Connected LAN| W["192.0.2.20 TCP 80"]
```

Check `show ip route` in both directions. The first capture shows the ISP before its server route. The second shows the home default and successful provider tests.

![isp connected only](../screenshots/04-Routing/isp-connected-only.png)

![home default and tests](../screenshots/04-Routing/home-default-and-tests.png)
