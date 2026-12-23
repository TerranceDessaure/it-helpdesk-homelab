# Ticket #010: Forced password change fails with "user name or password is incorrect"

**Date:** 12/22/2026
**Category:** Account / Password Policy
**Priority:** Medium

## Problem
New users created with **"User must change password at next logon"** couldn't finish their first sign-in. On the change-password screen, Windows returned:

> *The user name or password is incorrect.*

The same temporary password worked fine when "must change at next logon" was unchecked. The failure happened **only** on the password-change step. This was also the underlying cause of [Ticket 007](007-new-user-cannot-sign-in.md).

## Diagnosis
1. **Narrowed the failure:** the temp password signed in fine on its own, so the username and temp password were correct. The problem was isolated to the *new* password.
2. **Researched:** Windows Server 2025 can show a **generic or misleading error** when a new password breaks a domain password rule, instead of saying which rule failed.
3. **Checked the new password against the default domain policy.** The new passwords followed the pattern `username@1` (for example, `mgarcia@1`).

## Root Cause
The new password **contained the user's account name**. The default **complexity** rule rejects any password that includes the username (sAMAccountName) or 3+ consecutive characters of the user's full name. The DC rejected the change, but Windows reported it as "user name or password is incorrect."

## Default domain password rules
| Rule | Default |
|------|---------|
| Minimum length | 7 characters |
| Complexity | 3 of 4 categories (upper, lower, number, symbol) |
| | Must not contain the username or 3+ consecutive characters of the full name |
| Password history | Last 24 passwords can't be reused |
| Minimum password age | 1 day between user-initiated changes |

## Resolution
Used new passwords unrelated to the user's name (for example `Lab!Blue2026`). The forced change succeeded and users signed in normally.

## Prevention / Notes
- **Error messages can point the wrong way.** Verify against the actual policy instead of trusting the wording.
- **Isolate the variable:** temp password works alone → the new password is the problem.
- When onboarding, tell new hires the password rules up front, especially **"don't use your name or username."**
- Policy location: Group Policy Management → Default Domain Policy → Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → **Password Policy**.
