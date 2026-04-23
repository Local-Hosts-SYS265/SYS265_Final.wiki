# Task 11 — apt Package Installation

# MGMT02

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