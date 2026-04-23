# Task 14 — Windows Domain User

# MGMT02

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