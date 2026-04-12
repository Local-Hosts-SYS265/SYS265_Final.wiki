# Welcome to the localhosts SYS-265 Final Project!


***

# RVTM

| Requirement | Description | Test |
|---|---|---|
| Redundant AD infrastructure | 2 controller Active Directory, when 1 is down, the other should be able to resolve names | N/A
| Redundant DHCP Servers infrastructure | 2 DHCP servers, when 1 is down, the other should be able to resolve IP request | [Test 1](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/Test-1)
| Util is Domain Joined | util01 is joined to hostmen.local | [Test 2](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/Test-2)
| Ansible-Based Installation and User Management on Linux Infrastructure  | Ansible is installed on MGMT02 with user accounts on all Linux VMs configured for RSA public key authentication. | [Test 3](https://github.com/Local-Hosts-SYS265/SYS265_Final/wiki/Test-3)


![alt](https://github.com/Local-Hosts-SYS265/SYS265_Final/blob/a8e2fa6c5348d9ccb732f6db038d1b2a508d8c7d/network_diagram.png)