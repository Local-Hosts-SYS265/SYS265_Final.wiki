The ansible01
User was created on DHCP02 and added to the sudoers file at /etc/sudoers.d/classes with NOPASSWD:ALL, meaning it can run any command without being prompted for a password. The SSH public key from MGMT02 was also installed for this user, allowing MGMT02 to connect to DHCP02 securely without a password using SSH key authentication. This sets DHCP02 up to be managed and automated by Ansible running from MGMT02.


<img width="497" height="56" alt="image" src="https://github.com/user-attachments/assets/9f7e2418-93fc-4099-94bd-0ff3d384090f" />
