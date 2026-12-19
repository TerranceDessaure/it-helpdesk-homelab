# Ticket #007: New domain user can't sign in on first login

**Category:** Account
**Priority:** High

## Problem
New user **John Smith** (`CORP\jsmith`) couldn't sign in to CLIENT01. On the first-login "change password" screen, Windows returned **"The user name or password is incorrect."**

![Change password prompt](../screenshots/11-change-password-prompt.png)
![Login error](../screenshots/12-login-error.png)

## Diagnosis
1. **Read the exact error:** "user name or password is incorrect." Not locked, not disabled, no time or trust error.
2. **Checked the field order:** on the first-login screen, the first *Password* box is the **current temporary password**. The new password goes in *New password* / *Confirm password*.
3. **Isolated the problem:** signed in as `CORP\Administrator` on CLIENT01, and **it worked**. That ruled out the domain join, DNS, the clock, and the connection to DC01. The problem was specific to John's account.
4. **Verified the username:** after typing `jsmith`, the sign-in screen displayed "John Smith," so Windows resolved the account from AD. The username was correct.

## Root Cause
Password mismatch on the temporary or initial password (most likely the wrong password in the first box, or a typo when the account was created).

## Resolution
On DC01, in Active Directory Users and Computers:
1. Right-click **John Smith** → **Reset Password**.
2. Set a known temporary password, **unchecked** "User must change password at next logon" to remove that step while testing, and checked **Unlock account**.
3. Signed in on CLIENT01 as `CORP\jsmith`. Success.
4. Verified with `whoami` → `corp\jsmith`.

## Prevention / Notes
- **Isolate first:** a test with a known-good account (Administrator) shows whether the issue is the *user* or the *machine/domain*.
- Password resets are the most common help desk ticket. Know the AD Users and Computers workflow.
- When giving a new hire a temporary password, explain which box it goes in on first login.
- To do: re-enable *User must change password at next logon* and practice the first-login flow again.
