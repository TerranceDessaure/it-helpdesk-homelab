# Ticket #009: Onboard three new hires (OUs, groups, users)

**Date:** 12/22/2026
**Category:** Account / Onboarding
**Priority:** Medium

## Request
> "We have three new employees starting Monday. Please set up their accounts. Also, John Smith is in Sales and should be organized with his team." (HR)

| Name | Title | Department | Logon |
|------|-------|------------|-------|
| Maria Garcia | Sales Representative | Sales | `mgarcia` |
| David Chen | IT Support Technician | IT | `dchen` |
| Aisha Johnson | HR Coordinator | HR | `ajohnson` |
| Kevin Brown *(added by IT, created with PowerShell)* | IT Support Technician | IT | `kbrown` |

## OU vs Security Group
| | Organizational Unit (OU) | Security Group |
|---|---|---|
| What it is | A folder in AD | A list of members |
| Used for | Organizing objects and applying Group Policy | Granting permissions (shares, printers, apps) |
| Membership | One OU per object | Many groups per user |

## Work performed
📸 Snapshots: **Before ticket 009** (both VMs)

1. **OUs** (ADUC → corp.lab → New → Organizational Unit): `Sales`, `IT`, `HR`, `Workstations`. "Protect from accidental deletion" left on.
2. **Security groups** (Global / Security), one per department OU: `Sales-Staff`, `IT-Staff`, `HR-Staff`.
3. **Users** created in their department OU with the naming convention *first initial + last name*, a temporary password, and *User must change password at next logon*. Filled in **Job Title** and **Department** (Organization tab).
4. **Group membership** via each user's *Member Of* tab.
5. **Reorganized existing objects:**
   - John Smith: moved from `Users` to the `Sales` OU and added to `Sales-Staff`
   - CLIENT01: moved from `Computers` to the `Workstations` OU (Group Policy can't be linked to the built-in Computers container)

![OUs with CLIENT01 in Workstations](../screenshots/16-ous-workstations.png)

## Issues found and fixed

### 1. PowerShell user creation errors (Kevin Brown)
```powershell
New-ADUser -Name "Kevin Brown" ... -SamAccountName kbrown -UserPrincipalName kbrown@corp.lab -Path "OU=IT,DC=corp,DC=lab" ...
```
| Error | Cause |
|-------|-------|
| `AmbiguousParameter` on `-Account` | Truncated parameter matched several (AccountPassword, AccountExpirationDate…) |
| `A parameter cannot be found… 'Deoartment'` | Typo in `-Department` |
| `Cannot find an object with identity: 'kbrown'` | The user was created with `-SamAccountName kbrown@corp.lab` and no `-UserPrincipalName`, so the login name was wrong |
| `'Add-ADGroupMemeber' is not recognized` | Typo in the cmdlet name |

![New-ADUser errors](../screenshots/17-new-aduser-errors.png)

**Fix, without recreating the account:**
```powershell
Set-ADUser -Identity "kbrown@corp.lab" -SamAccountName kbrown -UserPrincipalName kbrown@corp.lab
Add-ADGroupMember -Identity IT-Staff -Members (Get-ADUser -Filter "Name -eq 'Kevin Brown'")
```

### 2. David Chen missing from IT-Staff
ADUC appeared to show David in IT-Staff, but `Get-ADGroupMember IT-Staff` didn't list him.
```powershell
Get-ADPrincipalGroupMembership dchen | Select Name   # only "Domain Users"
Add-ADGroupMember IT-Staff -Members dchen
```
**Cause:** the add in ADUC was never committed (dialog closed before the final OK). **Lesson:** verify against the data, not memory, and check every department, not just the one reported.

## Verification
```powershell
Get-ADGroupMember IT-Staff    | Select Name   # David Chen, Kevin Brown
Get-ADGroupMember Sales-Staff | Select Name   # John Smith, Maria Garcia
Get-ADGroupMember HR-Staff    | Select Name   # Aisha Johnson
```
![Group members verified](../screenshots/18-group-members-verified.png)

On CLIENT01, signed in as `CORP\mgarcia`, completed the first-login password change (new password without her name, per [Ticket 010](010-password-change-rejected-complexity.md)), and ran `whoami /groups`, which lists **CORP\Sales-Staff** ✅

![whoami /groups](../screenshots/15-whoami-groups-sales-staff.png)

## Notes
- **Distinguished name (DN):** `OU=IT,DC=corp,DC=lab`, AD's "address" for an object, used by `-Path`.
- PowerShell tips: press **Tab** to autocomplete parameters, paste long commands instead of retyping, and remember no output usually means success.
- AD names and PowerShell are **not case-sensitive** (`IT-STaff` works).
- ADUC windows don't auto-refresh. Press **F5**.
