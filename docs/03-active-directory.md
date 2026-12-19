# 03: Promoting DC01 to a Domain Controller

## What a domain controller does
It stores every user account, password, group, and computer for the organization, and handles logins. "I'm locked out" and "reset my password" tickets get fixed here.

## Steps
1. Server Manager → Manage → **Add Roles and Features** → **Active Directory Domain Services** → Install.
2. Flag notification → **Promote this server to a domain controller**.
3. Deployment Configuration: **Add a new forest** → root domain `corp.lab`.
4. Domain Controller Options: DNS server ✅, Global Catalog ✅, set the **DSRM password** (AD recovery password).
5. DNS Options: the "delegation cannot be created" warning is expected for a lab domain.
6. NetBIOS name: **CORP**. Paths left at defaults.
7. Prerequisites check **failed** the first time because a restart was pending (see [Ticket 004](../tickets/004-adds-prereq-failed.md)). Restarted, re-ran the wizard, and it passed.
8. Installed. The server rebooted automatically.
9. Logged in as **CORP\Administrator**.

## Result
Server Manager → Local Server now shows **Domain: corp.lab** and **Firewall: Domain: On**.

![Domain corp.lab](../screenshots/06-domain-corp-lab.png)

📸 Snapshot: **Domain controller - corp.lab**
