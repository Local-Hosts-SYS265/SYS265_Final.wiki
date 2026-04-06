## The ansible01 user
User was created on DHCP01 and added to the sudoers file at /etc/sudoers.d/classes with NOPASSWD:ALL, meaning it can run any command without being prompted for a password. The SSH public key from MGMT02 was also installed for this user, allowing MGMT02 to connect to DHCP02 securely without a password using SSH key authentication. This sets DHCP01 up to be managed and automated by Ansible running from MGMT02.

<img width="941" height="98" alt="image" src="https://github.com/user-attachments/assets/966482fd-e9d2-4463-be43-1d6d6d6ec986" />

## The DHCP01 server
Has been set up on Ubuntu and configured to serve the 172.16.1.0/24 network. It hands out IP addresses in the range of 172.16.1.100 to 172.16.1.150 to any device that connects to the network. Every device that gets an IP address from this server will also automatically receive the default gateway of 172.16.1.2 which is the pfSense router, both domain controllers AD01 and AD02 as DNS servers at 172.16.1.12 and 172.16.1.13, and the domain name hostmen.local. This means any device that joins the network will automatically have everything it needs to communicate, resolve DNS and join the domain without any manual configuration. The server is listening on the ens18 network interface for any devices requesting an IP address.

<img width="683" height="416" alt="image" src="https://github.com/user-attachments/assets/a42265d9-4ed0-4164-a904-bb5b96e03140" />