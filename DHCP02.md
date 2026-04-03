## The ansible01
User was created on DHCP02 and added to the sudoers file at /etc/sudoers.d/classes with NOPASSWD:ALL, meaning it can run any command without being prompted for a password. The SSH public key from MGMT02 was also installed for this user, allowing MGMT02 to connect to DHCP02 securely without a password using SSH key authentication. This sets DHCP02 up to be managed and automated by Ansible running from MGMT02.


<img width="497" height="56" alt="image" src="https://github.com/user-attachments/assets/9f7e2418-93fc-4099-94bd-0ff3d384090f" />


## The DHCP02 
server has been set up on Ubuntu and configured to serve the 172.16.1.0/24 network. It hands out IP addresses in the range of 172.16.1.151 to 172.16.1.201 to any device that connects to the network. Every device that gets an IP address from this server will also automatically receive the default gateway of 172.16.1.2 which is the pfSense router, both domain controllers AD01 and AD02 as DNS servers at 172.16.1.12 and 172.16.1.13, and the domain name hostmen.local. This means any device that joins the network will automatically have everything it needs to communicate, resolve DNS and join the domain without any manual configuration. The server is listening on the ens18 network interface for any devices requesting an IP address.

<img width="1033" height="567" alt="image" src="https://github.com/user-attachments/assets/f6ebc917-60b8-489f-bfbb-3179d85a330d" />
