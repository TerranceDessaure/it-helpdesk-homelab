# Ticket #012: Map the Sales drive automatically with Group Policy

**Date:** 12/24/2026
**Category:** Group Policy / File Shares
**Priority:** Medium

## Request
> "Every new Sales hire has to call IT to get the S: drive set up. Can you make it just show up when they sign in?" (Sales Manager)

## How a GPO reaches a user
```
GPO "Sales - Map S Drive" ──linked to──► Sales OU ──contains──► mgarcia, jsmith, ajohnson
                                                                     │
                                     at sign-in, each gets S: → \\DC01\Sales
```
- A GPO applies only to objects **inside the OU it's linked to**.
- **User Configuration** follows the user to any PC (drive maps go here). **Computer Configuration** applies to the machine.

📸 Snapshots: **Before ticket 012** (both VMs)

## Work performed
1. **Removed the manual mapping** from Ticket 011 on CLIENT01 (as mgarcia): `net use S: /delete`, to prove the GPO does the work.
2. **Created and linked the GPO** in Group Policy Management: right-click **Sales** OU → *Create a GPO in this domain, and Link it here* → `Sales - Map S Drive`.
3. **Configured the drive map:**
   `User Configuration → Preferences → Windows Settings → Drive Maps → New → Mapped Drive`

| Setting | Value |
|---------|-------|
| Action | Update |
| Location | `\\DC01\Sales` |
| Reconnect | ✅ |
| Label | Sales |
| Drive letter | S: |
| Item-level targeting (optional) | Security Group = `CORP\Sales-Staff` |

## Issues found and fixed

### 1. S: drive didn't appear: CLIENT01 clock 15 hours behind
After `gpupdate`, mgarcia still had no S: drive. The screenshot showed CLIENT01's clock at **8:57 PM 12/23** when the real time was **~12:14 PM 12/24**.

![No S: drive, clock wrong](../screenshots/22-no-s-drive-clock-skew.png)

- **Root cause:** **clock skew.** Kerberos fails when a client is more than **5 minutes** off from the DC. The user could still sign in with **cached credentials**, but Group Policy couldn't be downloaded.
- **Why the clock was wrong:** restoring or reopening a VM snapshot brings back the clock from when the snapshot was taken, and CLIENT01 had no Guest Additions time sync.
- **Fix (as CORP\Administrator, elevated):**
  ```
  w32tm /resync /force
  :: or
  net time \\DC01 /set /y
  ```
- **Prevention:** installed **VirtualBox Guest Additions** on CLIENT01 (host time sync).

### 2. Guest Additions installer: "You need administrator rights"
Running the installer as a standard user (mgarcia) failed immediately; this installer doesn't trigger UAC on its own.

![Installer needs admin](../screenshots/25-installer-needs-admin.png)

- **Fix:** right-click → **Run as administrator** → entered `CORP\Administrator` at the UAC prompt (**elevation**).
- **Lesson:** standard users can't install software. That's the security design working, not a bug.

## Verification
| User | OU | Result |
|------|----|--------|
| `mgarcia` | Sales | ✅ **Sales (S:)** mapped automatically, with `Q1 Pricing.txt` visible |
| `dchen` | IT | ✅ No S: drive (GPO not linked to the IT OU) |

![mgarcia S: drive](../screenshots/23-mgarcia-s-drive-mapped.png)
![dchen no S: drive](../screenshots/24-dchen-no-s-drive.png)

Confirm which GPOs applied: `gpresult /r` → **USER SETTINGS → Applied Group Policy Objects** → *Sales - Map S Drive*.

## Troubleshooting guide: GPO drive map not showing
| Symptom | Likely cause |
|---------|-------------|
| GPO missing from `gpresult /r` | Linked to the wrong OU (for example Workstations, which holds computers), or the user isn't in the Sales OU |
| Listed under "not applied," with *Filtering: Denied (Security)* | Item-level targeting or security filtering excluded the user |
| `gpupdate` fails / policy won't download | Can't reach the DC: **clock skew**, DNS, or network |
| Drive appears but says Access Denied | GPO worked, so it's a **share/NTFS permissions** issue |
| Nothing changed after editing | `gpupdate /force`, then sign out and back in |

## Notes
- **Group Policy Preferences** (Drive Maps) vs **Policies**: Preferences set a starting configuration (the user could change it). Policies are enforced.
- Background GPO refresh happens about every **90 minutes** (± 30 min random offset). `gpupdate /force` applies it now.
- Show file extensions (View → Show → File name extensions) so files like `invoice.pdf.exe` can't hide what they are.
