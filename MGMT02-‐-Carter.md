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

# Task 11 — apt Package Installation

## Requirement
Use Ansible to install an apt package on all applicable Linux hosts.

## Playbook Location
```
/etc/ansible/playbooks/apt_package.yaml
```

## Playbook Contents
```yaml
- name: Install apt package
  hosts: linux
  become: yes

  tasks:
    - name: Install vim via apt
      apt:
        name: vim
        state: present
        update_cache: yes
      when: ansible_pkg_mgr == "apt"

    - name: Install vim via dnf
      dnf:
        name: vim
        state: present
      when: ansible_pkg_mgr == "dnf"

    - name: Install vim via yum
      yum:
        name: vim
        state: present
      when: ansible_pkg_mgr == "yum"
```
## Run Command
```bash
ansible-playbook /etc/ansible/playbooks/apt_package.yaml --ask-pass
```
# Task 12 use yum... 

# Task 13 — Linux Local User

## Requirement
Use Ansible to add a new Linux local user with a password.

## Playbook Location
```
/etc/ansible/playbooks/linux_localuser.yaml
```

## Playbook Contents
```yaml
---
- name: Add linux local user
  hosts: linux
  become: true

  tasks:
    - name: Ensure PIP installed
      apt:
        name: python3-pip
        state: present
        update_cache: true

    - name: Install Passlib via pip
      pip:
        name: passlib
        break_system_packages: true
        executable: pip3

    - name: Create local user with password
      user:
        name: test
        state: present
        shell: /bin/bash
        create_home: true
        password: "{{ 'SYS265!' | password_hash('sha512') }}"
```

## Run Command
```bash
ansible-playbook /etc/ansible/playbooks/linux_localuser.yaml --ask-pass --ask-become-pass
```

## Notes
- `python3-pip` is installed first via apt as it is required for the pip module
- `passlib` is installed via pip with `break_system_packages: true` to allow installation outside a virtual environment
- `password_hash('sha512')` requires passlib to be present on the control node — this playbook handles that automatically
- Password is hashed using SHA512 before being set on the target host

# Task 14 — Windows Domain User

## Requirement
Use Ansible to add a new Windows domain user on the Domain Controller.

## Playbook Location
```
/etc/ansible/playbooks/windows_domainuser.yaml
```

## Playbook Contents
```yaml
---
- name: Add windows domain user
  hosts: DC01-Local_
  gather_facts: false

  tasks:
    - name: Create domain user
      microsoft.ad.user:
        name: testdomain
        firstname: test
        surname: domainuser
        password: "SYS265!"
        state: present
        enabled: yes
```

## Prerequisites
The `microsoft.ad` collection must be installed on the control node:
```bash
ansible-galaxy collection install microsoft.ad
```

## Run Command
```bash
ansible-playbook /etc/ansible/playbooks/windows_domainuser.yaml --user carter-adm@hostmen.local --ask-pass
```