# Ticket #008: User locked out after failed sign-ins

**Date:** 12/21/2026
**Category:** Account / Group Policy
**Priority:** High

## Problem
> "I came back from vacation and couldn't remember my password. I tried a few times and now it says my account is locked. I can't get any work done!" (John Smith, Sales)

## Pre-work: lockout policy
A new domain doesn't necessarily lock accounts, which allows unlimited password guesses. I set a lockout policy in **Group Policy Management → Default Domain Policy → Edit**:

`Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy`

| Setting | Value |
|---------|-------|
| Account lockout threshold | 5 invalid logon attempts |
| Account lockout duration | 15 minutes (auto-unlocks after this) |
| Reset account lockout counter after | 15 minutes |

Applied immediately on DC01 with `gpupdate /force`.

📸 Snapshots: **Before lockout ticket** (both VMs)

## Reproduction
On CLIENT01, signed in as `CORP\jsmith` with a wrong password 5 times. The next attempt, even with the correct password, showed:

> *The referenced account is currently locked out and may not be logged on to.*

![Account locked out](../screenshots/13-account-locked-out.png)

## Diagnosis
1. **ADUC:** right-click corp.lab → **Find** → John → Properties → **Account** tab:
   *"This account is currently locked out on this Active Directory Domain Controller."*
2. **Event Viewer** on DC01 → Windows Logs → Security → Filter Current Log → **Event ID 4740**:
   - Account locked out: `CORP\jsmith`
   - Time: 11:04:04 AM
   - **Caller Computer Name: CLIENT01** (the device where the failed attempts came from)

![Event 4740](../screenshots/14-event-4740.png)

## Root Cause
Too many incorrect passwords hit the lockout threshold (5) set by the domain policy.

## Resolution
Unlocked with PowerShell on DC01:
```powershell
Search-ADAccount -LockedOut          # jsmith listed, LockedOut = True
Unlock-ADAccount -Identity jsmith    # no output = success
Search-ADAccount -LockedOut          # returns nothing, so no locked accounts
```
(GUI alternative: ADUC → John Smith → Properties → Account → ✅ Unlock account.)

## Verification
Signed in on CLIENT01 as `CORP\jsmith` with the correct password ✅ and ran `whoami` → `corp\jsmith`.

## Prevention / Notes
- **Verify the caller's identity before unlocking or resetting.** Attackers pose as locked-out employees (social engineering).
- **Event ID 4740 = account locked out.** *Caller Computer Name* finds the source of repeat lockouts, such as an old phone or a mapped drive with a saved former password.
- Lockout duration **0** = stays locked until an admin unlocks it (stricter environments).
- If a user forgot the password, follow the unlock with a **password reset** and *User must change password at next logon*.
