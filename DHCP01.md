The ansible01 
User was created on DHCP01 and added to the sudoers file at /etc/sudoers.d/classes with NOPASSWD:ALL, meaning it can run any command without being prompted for a password. The SSH public key from MGMT02 was also installed for this user, allowing MGMT02 to connect to DHCP02 securely without a password using SSH key authentication. This sets DHCP01 up to be managed and automated by Ansible running from MGMT02.

<img width="941" height="98" alt="image" src="https://github.com/user-attachments/assets/966482fd-e9d2-4463-be43-1d6d6d6ec986" />
