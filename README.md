# IT Help Desk Home Lab

A virtual lab I built to practice IT help desk fundamentals: Active Directory, DNS, DHCP, Group Policy, permissions, and troubleshooting real-world tickets.

## Lab Environment

| Machine  | OS                          | Role                          | IP                 | Specs              |
|----------|-----------------------------|-------------------------------|--------------------|--------------------|
| DC01     | Windows Server 2025 (Eval)  | Domain Controller, DNS, DHCP  | 10.0.2.10 (static) | 4 GB RAM, 2 CPU, 60 GB |
| CLIENT01 | Windows 11 Pro              | Domain-joined employee PC (Workstations OU) | DHCP               | 8 GB RAM, 2 CPU, 80 GB |

- **Host:** Windows 11, AMD Ryzen, 32 GB RAM
- **Hypervisor:** Oracle VirtualBox 7
- **Network:** NAT Network `LabNet`: 10.0.2.0/24, gateway 10.0.2.1, VirtualBox DHCP disabled
- **Domain:** `corp.lab` (NetBIOS: `CORP`)
- **DHCP scope:** 10.0.2.100 – 10.0.2.200
- **DNS forwarders:** 8.8.8.8, 1.1.1.1

## Progress

- [x] Create NAT Network (LabNet)
- [x] Build DC01 and install Windows Server 2025 (Desktop Experience)
- [x] Static IP, rename server, set time zone
- [x] Install AD DS and promote to domain controller (`corp.lab`)
- [x] Configure DHCP scope and DNS forwarders
- [x] Build CLIENT01 (Windows 11 Pro) and join it to the domain
- [x] Create first domain user and sign in (`CORP\jsmith`)
- [x] Account lockout policy via Group Policy (5 attempts / 15 min)
- [x] Create OUs (Sales, IT, HR, Workstations), security groups, and new-hire accounts
- [x] Group Policy drive mapping (`Sales - Map S Drive` linked to Sales OU)
- [x] File shares and NTFS permissions (\\DC01\Sales, Sales-Staff only)
- [ ] Ticketing system (osTicket)

## Build Notes

1. [Host setup and lab network](docs/01-host-setup-and-network.md)
2. [Building DC01](docs/02-build-dc01.md)
3. [Promoting DC01 to a domain controller](docs/03-active-directory.md)
4. [DHCP and DNS](docs/04-dhcp-and-dns.md)
5. [Building CLIENT01 and joining the domain](docs/05-client01.md)

## Troubleshooting Tickets

| #   | Issue | Category |
|-----|-------|----------|
| [001](tickets/001-wrong-iso.md) | VM wizard detected Windows 10 instead of Server | Software |
| [002](tickets/002-apipa-address.md) | Server had a 169.254.x.x address | Network |
| [003](tickets/003-vm-frozen-on-restart.md) | VM frozen on "Restarting" screen | Virtualization |
| [004](tickets/004-adds-prereq-failed.md) | AD DS promotion prerequisite check failed | Server |
| [005](tickets/005-dns-manager-not-connected.md) | DNS Manager options grayed out | Server |
| [006](tickets/006-git-nothing-to-commit.md) | Git said "nothing to commit" after adding files | Tools / Git |
| [007](tickets/007-new-user-cannot-sign-in.md) | New domain user can't sign in on first login | Account |
| [008](tickets/008-account-locked-out.md) | User locked out after failed sign-ins | Account / Group Policy |
| [009](tickets/009-new-hire-onboarding.md) | Onboard new hires: OUs, security groups, users (GUI + PowerShell) | Account / Onboarding |
| [010](tickets/010-password-change-rejected-complexity.md) | Forced password change rejected (complexity rule) | Account / Password Policy |
| [011](tickets/011-sales-shared-folder.md) | Sales shared folder (share vs NTFS) + employee transfer HR → Sales | File Shares / Permissions |
| [012](tickets/012-gpo-drive-mapping.md) | Auto-map S: drive with Group Policy (root cause: clock skew) | Group Policy |

## Repository Layout

```
docs/          Step-by-step build notes
tickets/       Practice tickets: problem, diagnosis, fix
screenshots/   Images referenced in docs and tickets
```

## Skills Practiced

Active Directory · DNS · DHCP · Windows Server 2025 · Virtualization (VirtualBox) · TCP/IP addressing · Domain join · User account management · Group Policy · Event Viewer · OUs & Security Groups · File Shares & NTFS Permissions · AD PowerShell · PowerShell · Git · Troubleshooting · Documentation
