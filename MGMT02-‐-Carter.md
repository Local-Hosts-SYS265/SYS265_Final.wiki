## System information


| **Hostname** | mgmt02.hostmen.local |
|---|---|
| **IP address** | 172.16.1.16 |
| **Operating system** | Ubuntu Linux |
| **Primary role** | Ansible controller |
| **Secondary role** | Domain-joined management server |

---

## Installation

### Ansible installation

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y software-properties-common
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible
ansible --version
```

### DNS configuration

Pointed the control node at AD DNS so hostnames resolve across the domain. Edited `/etc/resolv.conf`:

```
nameserver 172.16.1.12
nameserver 172.16.1.13
options edns0 trust-ad
search hostmen.local
```

Linux hosts were added to `/etc/hosts` as they do not auto-register with AD DNS:

```
172.16.1.5    docker01
172.16.1.10   DHCP01
172.16.1.11   DHCP02
172.16.1.15   util01
```

### SSH host keys

Accepted SSH host keys on first connection to each Linux node before running any playbooks:

```bash
ssh docker01
ssh DHCP01
ssh DHCP02
ssh util01
```

## Inventory

Inventory file located at `/etc/ansible/hosts`.

<img width="435" height="236" alt="image" src="https://github.com/user-attachments/assets/303ae724-5af1-4581-8f77-92cb78b33729" />

## Verification

### Linux nodes

```bash
ansible linux -m ping
ansible dhcp_servers -m ping
```

`docker01`, `util01`, `DHCP01`, and `DHCP02` returned `ping: pong`.