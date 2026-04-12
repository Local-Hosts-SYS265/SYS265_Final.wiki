## DHCP 1 
Redundant DHCP
To ensure DHCP remains available even if one server fails, two DHCP servers have been configured in a failover setup.

### DHCP Server 1 — 172.16.1.10 Offers 172.16.1.100 to 172.16.1.150
This server acts as the primary DHCP server, responsible for leasing IP addresses to clients on the network. It has been configured with the full DHCP scope, including the IP address pool, subnet mask, default gateway, and DNS server settings. In the event that this server becomes unavailable, Server 2 will automatically take over to ensure uninterrupted IP address assignment.

# Testing DHCP 1 or redundancy 

To verify redundancy, DHCP Server 2 (172.16.1.11) will be powered off. An ipconfig /release followed by an ipconfig /renew will then be run on a client machine to confirm that Server 1 successfully handles the DHCP request and assigns a valid IP address lease on its own.

### DHCP 2 OFF
<img width="312" height="378" alt="image" src="https://github.com/user-attachments/assets/9bbce100-08c6-4144-8a6e-664937acec2c" />

### Previous DHCP Config
<img width="682" height="465" alt="image" src="https://github.com/user-attachments/assets/93258be8-ec6e-4d37-838a-c0bbd9aa19e9" />

### DHCP release and renew
<img width="434" height="231" alt="image" src="https://github.com/user-attachments/assets/f86fa2b7-e0fd-4498-bf15-366a80a89dee" />

### New Config

<img width="679" height="489" alt="image" src="https://github.com/user-attachments/assets/918c5487-4185-482e-850e-c9fd11bd0390" />


# DHCP 2

### DHCP Server 2 — 172.16.1.11 Offers 172.16.1.151 to 172.16.1.200
This server acts as the secondary (failover) DHCP server, configured as a partner to Server 1. It shares the same scope configuration and is kept in sync with the primary server. If Server 1 goes offline, this server seamlessly continues leasing IP addresses to clients, ensuring there is no disruption to network connectivity.

### DHCP 1 off
<img width="304" height="375" alt="image" src="https://github.com/user-attachments/assets/2af7e369-ff9d-4167-b830-7434e214f5f4" />

### Previous Config

<img width="679" height="489" alt="image" src="https://github.com/user-attachments/assets/918c5487-4185-482e-850e-c9fd11bd0390" />

### DHCP release and renew
<img width="434" height="231" alt="image" src="https://github.com/user-attachments/assets/f86fa2b7-e0fd-4498-bf15-366a80a89dee" />

### New Config
<img width="703" height="486" alt="image" src="https://github.com/user-attachments/assets/0f55a923-8799-4cf6-aca2-6bc48a5adb6e" />
