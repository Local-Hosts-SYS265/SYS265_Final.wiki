# Task 10 - DFS Roaming Profile & Folder Redirection Testing
**Date:** April 14, 2026  
**Domain:** hostmen.local  
**Tested by:** Hamed

---

## Environment Setup

| Component | Details |
|---|---|
| Domain | hostmen.local |
| DFS Namespace | \\hostmen.local\Profiles |
| DFS Server 1 | \\DFS01-LOCAL.hostmen.local\DFS\Profiles |
| DFS Server 2 | \\DFS02-LOCAL.hostmen.local\DFS\Profiles |
| Local Path | C:\Shares\DFS\Profiles |
| GPO Name | Redirect_Wks |
| GPO Linked To | hostmen.local (domain level) |
| Security Filtering | WKS_Group (WKS01-LOCAL, WKS02-LOCAL) |

---

## GPO Configuration

### Roaming Profile Path
- **Setting:** Set roaming profile path for all users logging onto this computer
- **State:** Enabled
- **Path:** `\\hostmen.local\Profiles\%username%`

### Home Folder
- **Setting:** Set user home folder
- **State:** Enabled
- **Location:** On the network
- **Path:** `\\hostmen.local\Profiles\`
- **Drive Letter:** Z:

---

## Test 1 - GPO Application Verification

**Command run:**
```powershell
gpresult /r /scope user
```

**Result:**