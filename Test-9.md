# Task 13 — Linux Local User

# MGMT02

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
