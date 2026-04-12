## DHCP 1 
Redundant DHCP
To ensure DHCP remains available even if one server fails, two DHCP servers have been configured in a failover setup.

### DHCP Server 1 — 172.16.1.10 Offers 172.16.1.100 to 172.16.1.150
This server acts as the primary DHCP server, responsible for leasing IP addresses to clients on the network. It has been configured with the full DHCP scope, including the IP address pool, subnet mask, default gateway, and DNS server settings. In the event that this server becomes unavailable, Server 2 will automatically take over to ensure uninterrupted IP address assignment.

# Testing DHCP 1 or redundancy 

To verify redundancy, DHCP Server 2 (172.16.1.11) will be powered off. An ipconfig /release followed by an ipconfig /renew will then be run on a client machine to confirm that Server 1 successfully handles the DHCP request and assigns a valid IP address lease on its own.




# DHCP 2

### DHCP Server 2 — 172.16.1.11 Offers 172.16.1.151 to 172.16.1.200
This server acts as the secondary (failover) DHCP server, configured as a partner to Server 1. It shares the same scope configuration and is kept in sync with the primary server. If Server 1 goes offline, this server seamlessly continues leasing IP addresses to clients, ensuring there is no disruption to network connectivity.