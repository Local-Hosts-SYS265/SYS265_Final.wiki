## DHCP 1 
Redundant DHCP
To ensure DHCP remains available even if one server fails, two DHCP servers have been configured in a failover setup.

#### DHCP Server 1 — 172.16.1.10
This server acts as the primary DHCP server, responsible for leasing IP addresses to clients on the network. It has been configured with the full DHCP scope, including the IP address pool, subnet mask, default gateway, and DNS server settings. In the event that this server becomes unavailable, Server 2 will automatically take over to ensure uninterrupted IP address assignment.



# DHCP 2

### DHCP Server 2 — 172.16.1.11
This server acts as the secondary (failover) DHCP server, configured as a partner to Server 1. It shares the same scope configuration and is kept in sync with the primary server. If Server 1 goes offline, this server seamlessly continues leasing IP addresses to clients, ensuring there is no disruption to network connectivity.