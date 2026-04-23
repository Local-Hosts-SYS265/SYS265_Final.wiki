# Welcome to the localhosts SYS-265 Final Project!


***

# RVTM

| Requirement | Description | Test |
|---|---|---|
| Redundant AD infrastructure | 2 controller Active Directory, when 1 is down, the other should be able to resolve names | N/A
| Redundant DHCP Servers infrastructure | 2 DHCP servers, when 1 is down, the other should be able to resolve IP request | [1](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/Test-1)
| Util is Domain Joined | util01 is joined to hostmen.local | [2](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/Test-2)
| Ansible-Based Installation and User Management on Linux Infrastructure  | Ansible is installed on MGMT02 with user accounts on all Linux VMs configured for RSA public key authentication. | [3](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/Test-3)
| Group Sudo | Create an AD security group called linux-admins with root access | [4](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/Sudoer-linux)
| Docker Wiki | Install docker and a wiki/application of your choice on docker | [5](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/Docker-%E2%80%90-Trevor)
| GPO Wallpaper | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1 | [6](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/Test-Wallpaper)
| Profiles and Shares on DFS | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | [7](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/DFS-Redundant)
| Apt | Use Ansible to install an apt-package. | [8](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/Test-8)
| Linux Local | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [9](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/Test-9)
| Domain User | Use Ansible to add a new Windows domain user. | [10](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/Test-10)


![alt](https://github.com/Local-Hosts-SYS265/SYS265_Final/blob/a8e2fa6c5348d9ccb732f6db038d1b2a508d8c7d/network_diagram.png)