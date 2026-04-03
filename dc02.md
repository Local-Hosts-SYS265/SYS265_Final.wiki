## DC02
The Active Directory Domain Services role is installed successfully on AD02, just like it was on AD01. Promoting AD02 to a domain controller is different from creating the original forest on AD01. Instead of using Install-ADDSForest, the Install-ADDSDomainController command is used, which joins AD02 into the already existing hostmen.local domain as a second domain controller. For this to work, the machine must already be joined to the domain and the administrator must be logged in with a domain account before running the promotion command. This command requires domain administrator credentials because only an administrator of the domain has the authority to add a new domain controller to it. A Safe Mode Administrator password is also set, which is used for disaster recovery purposes. This process is what makes the environment redundant, as AD02 becomes an equal partner to AD01, replicating all Active Directory data between them so that if one goes down the other can continue running the network without any interruption.


<img width="955" height="368" alt="image" src="https://github.com/user-attachments/assets/b532c079-f234-4940-8ccf-3cc7c76a02dc" />


<img width="956" height="329" alt="image" src="https://github.com/user-attachments/assets/99d35392-2ce6-417f-9f69-2650bebe5efa" />
