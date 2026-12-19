# 05: Building CLIENT01 and Joining the Domain

## VM settings
| Setting | Value |
|---------|-------|
| Name | CLIENT01 |
| ISO | Win11.iso (Windows 11, version 26H2) |
| OS Version | Windows 11 (64-bit) (turns on TPM 2.0 and Secure Boot) |
| Unattended install | Off |
| Memory / CPUs | 8192 MB / 2 |
| EFI | **On** (required by Windows 11) |
| Disk | 80 GB VDI, dynamically allocated |
| Network | NAT Network → LabNet |

DC01 was running first, so CLIENT01 could get an address from DHCP.

## Windows 11 install
1. Product key: "I don't have a product key."
2. Edition: **Windows 11 Pro**. **Windows 11 Home cannot join a domain.**
3. Device name: `CLIENT01`.
4. Setup choice: *Set up for work or school* → *Sign-in options* → *Domain join instead*, then created a local account `localadmin`.
5. Turned off all privacy options.

## DHCP and DNS check
`ipconfig /all` on CLIENT01:

| Field | Value | Meaning |
|-------|-------|---------|
| DHCP Enabled | Yes | Requested an address automatically |
| IPv4 Address | 10.0.2.100 | First address in LabScope, so DC01's DHCP works |
| DHCP Server | 10.0.2.10 | DC01 issued the lease |
| Default Gateway | 10.0.2.1 | Router option from the scope |
| DNS Servers | 10.0.2.10 | Uses DC01 for name resolution (required to find the domain) |
| DNS Suffix | corp.lab | Knows its domain |

![CLIENT01 ipconfig](../screenshots/10-client01-ipconfig.png)

Also fixed the **time zone** to Eastern and ran *Sync now*. Kerberos (domain login) fails if a client's clock is more than 5 minutes off from the DC's.

📸 Snapshot: **Fresh Win11 install**

## First domain user (on DC01)
Active Directory Users and Computers → corp.lab → Users → New → User

| Field | Value |
|-------|-------|
| Name | John Smith |
| Logon name | `jsmith` (`CORP\jsmith`) |
| Password | temporary, *User must change password at next logon* ✅ |

## Domain join (on CLIENT01)
1. `Win + R` → `sysdm.cpl` → Computer Name → **Change…**
2. Member of: **Domain** → `corp.lab`
3. Credentials: `CORP\Administrator`
4. "Welcome to the corp.lab domain" → restart.

## First domain sign-in
- Other user → `CORP\jsmith`
- The first attempt failed (see [Ticket 007](../tickets/007-new-user-cannot-sign-in.md)). After a password reset in AD, sign-in worked.
- `whoami` → **corp\jsmith** ✅
- On DC01, CLIENT01 now appears under **Computers** in AD Users and Computers.

📸 Snapshots: **CLIENT01 domain joined** (CLIENT01) and **DC01 - first user** (DC01)

## End-to-end result
A domain user signed in on a domain-joined PC, using an IP from DC01's DHCP, names resolved by DC01's DNS, and credentials verified by DC01's Active Directory.
