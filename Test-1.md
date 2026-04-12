## DHCP 1 
Redundant DHCP
To ensure DHCP remains available even if one server fails, two DHCP servers have been configured in a failover setup.

## DHCP Server 1 — 172.16.1.10
This server acts as the primary DHCP server, responsible for leasing IP addresses to clients on the network. It has been configured with the full DHCP scope, including the IP address pool, subnet mask, default gateway, and DNS server settings. In the event that this server becomes unavailable, Server 2 will automatically take over to ensure uninterrupted IP address assignment.



## DHCP 2