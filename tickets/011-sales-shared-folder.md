# Ticket #011: Sales shared folder + employee transfer (HR → Sales)

**Date:** 12/23/2026
**Category:** File Shares / Permissions / Account
**Priority:** Medium

## Request
> "My team needs a shared folder for proposals and contracts. Only Sales should be able to get in. Other departments can't see our pricing. Also, Aisha Johnson is transferring from HR to Sales today and will need access too." (Sales Manager)

## Key concept: Share vs NTFS permissions
| | Share permissions | NTFS permissions |
|---|---|---|
| Where | Sharing tab | Security tab |
| Applies | Only over the network (`\\DC01\Sales`) | Always (network + local) |
| Detail | Read / Change / Full Control | Read, Write, Modify, Full Control, etc. |

**Rule:** over the network, the **more restrictive** of the two wins.
**Approach used:** broad share permissions, with real access control in NTFS (one place to manage).

📸 Snapshots: **Before ticket 011** (both VMs)

## Work performed

### 1. Folder and share (DC01)
- Created `C:\Shares\Sales`.
- Shared as **Sales** → UNC path **`\\DC01\Sales`**.
- Share permissions: removed *Everyone*, added **Authenticated Users: Change + Read**.

PowerShell equivalent:
```powershell
New-Item -Path C:\Shares\Sales -ItemType Directory -Force
New-SmbShare -Name Sales -Path C:\Shares\Sales -ChangeAccess "Authenticated Users" -FullAccess "Administrators"
```

### 2. NTFS permissions (DC01)
Security → Advanced:
1. **Disabled inheritance** → converted inherited permissions to explicit.
2. **Removed** `Users (DC01\Users)`, which would have let every domain user in.
3. **Added** `CORP\Sales-Staff`: **Modify**.
4. Final entries: SYSTEM, Administrators, CREATOR OWNER, Sales-Staff.

### 3. Verified with Effective Access
Security → Advanced → **Effective Access** → `dchen` → all permissions ❌, limited by **File Permissions** (NTFS).

![Effective Access - dchen denied](../screenshots/19-effective-access-dchen-denied.png)

### 4. Tested on CLIENT01
| User | Department | Result |
|------|-----------|--------|
| `mgarcia` | Sales | ✅ Opened `\\DC01\Sales`, created a file, mapped as **S:** |
| `dchen` | IT | ❌ "You do not have permission to access \\DC01\Sales" (**expected**) |

Drive mapping: This PC → Map network drive → S: → `\\DC01\Sales` → Reconnect at sign-in
(CLI: `net use S: \\DC01\Sales /persistent:yes`)

![dchen access denied](../screenshots/20-dchen-access-denied.png)

### 5. Transfer: Aisha Johnson, HR → Sales (DC01)
- Moved her account from the **HR** OU to the **Sales** OU.
- **Removed** from `HR-Staff` (she shouldn't keep access to her old department) and **added** to `Sales-Staff`.
- Updated Organization tab: Department **Sales**, Title **Sales Representative**.

Verified on CLIENT01 as `ajohnson`: `whoami /groups` shows **CORP\Sales-Staff** and **no HR-Staff** ✅

![ajohnson whoami /groups](../screenshots/21-ajohnson-whoami-sales-staff.png)

## Notes / Lessons
- **Shares don't appear on their own.** Users open them by UNC path (`\\server\share`) or a mapped drive letter.
- **Troubleshooting a missing share:** `net view \\DC01` (client) lists shares. `Get-SmbShare` / `Test-Path` (server) confirm the share and folder exist.
- **Effective Access** shows exactly what a user can do and *why* (the "Access limited by" column: File Permissions vs Share).
- **Login token gotcha:** group membership is captured at sign-in. A user added to a group while signed in **won't get access until they sign out and back in**, and a removed user may keep access until then. Classic ticket: *"I was added to the group but still get Access Denied."*
- **Transfers = remove old access + add new access.** Leaving old groups in place causes "permission creep," a security risk.
- **Principle of least privilege:** Sales gets *Modify* (not Full Control), so users can't change permissions or take ownership.
