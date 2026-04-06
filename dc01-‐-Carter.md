## AD01 hostmen.local
This is the setup of AD01, the first and main Domain Controller for the hostmen.local domain. Two things are happening here. First, the Active Directory Domain Services role is being installed on the server, which is essentially installing the software that allows the server to act as a domain controller. Second, the forest is being created using the Install-ADDSForest command with the domain name hostmen.local. A forest is the top level container of the entire Active Directory environment. Once this process completes, AD01 becomes the brain of the domain, responsible for handling all user logins, managing computers, and applying policies across the entire hostmen.local domain. The server then reboots automatically to apply all the changes.

<img width="882" height="172" alt="image" src="https://github.com/user-attachments/assets/9f3a9619-8ffc-488a-9b29-365531819ffc" />

<img width="914" height="223" alt="image" src="https://github.com/user-attachments/assets/c3137cd0-48fa-47b7-8b34-2bd0bb0405e4" />

