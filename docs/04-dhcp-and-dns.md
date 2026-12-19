# 04: DHCP and DNS

## DHCP
1. Added the **DHCP Server** role.
2. Flag → **Complete DHCP configuration** → Commit. This **authorizes** the DHCP server in Active Directory, so only approved servers can hand out addresses on the domain.
3. Tools → DHCP → IPv4 → **New Scope**:

| Setting | Value |
|---------|-------|
| Scope name | LabScope |
| Range | 10.0.2.100 – 10.0.2.200 |
| Subnet mask | 255.255.255.0 |
| Lease | 8 days (default) |
| Router (003) | 10.0.2.1 |
| DNS domain / server | corp.lab / 10.0.2.10 |

4. Activated the scope. Status shows **Active**, and IPv4 has a green check (authorized).

Note: an active scope shows a plain folder icon. A deactivated scope shows a red down arrow.

![DHCP scope](../screenshots/07-dhcp-scope.png)

## DNS forwarders
DC01 answers DNS for `corp.lab`. For everything else (google.com, etc.) it forwards queries to public resolvers.

DNS Manager wouldn't open the server's Properties at first (see [Ticket 005](../tickets/005-dns-manager-not-connected.md)). After fixing it:

```powershell
Add-DnsServerForwarder -IPAddress 8.8.8.8,1.1.1.1
```
(Same as DNS Manager → DC01 → Properties → Forwarders.)

## Verification
| Test | Result |
|------|--------|
| `nslookup corp.lab` | Resolves to 10.0.2.10 |
| `ping google.com` | 4/4 replies, 0% loss |
| `dcdiag` | Domain controller health check |

![Ping google.com](../screenshots/09-ping-google.png)

📸 Snapshot: **DHCP + DNS configured**
