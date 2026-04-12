# Ansible controller and nodes configured

**Inventory**
```
/etc/ansible/hosts
```
<img width="284" height="469" alt="image" src="https://github.com/user-attachments/assets/f1b1ec76-bbd6-4020-bab7-f5530c7237a0" />



**Linux Hosts**
```
ansible linux -m ping
```
<img width="1051" height="611" alt="image" src="https://github.com/user-attachments/assets/158c710f-a7ea-4315-bd31-5277d4aaf60e" />



**Windows Hosts**
```
ansible windows -m win_ping --ask-pass
```
<img width="552" height="240" alt="image" src="https://github.com/user-attachments/assets/cc24d23f-2a1f-4e27-a68c-ae07bef7b8b6" />
