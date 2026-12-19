# Ticket #002: Server has a 169.254.x.x address

**Category:** Network
**Priority:** High

## Problem
After installing Windows Server on DC01, the network wasn't usable.

## Diagnosis
- `ipconfig` → IPv4 address **169.254.x.x**.
- A 169.254 address is **APIPA** (Automatic Private IP Addressing). Windows assigns one to itself when it **can't reach a DHCP server**.
- Checked LabNet: VirtualBox's DHCP was intentionally **disabled**, and no other DHCP server existed yet.

## Root Cause
No DHCP server on the network, and no static IP configured.

## Resolution
A server should never rely on DHCP, so I set a static IP:
- IP `10.0.2.10`, mask `255.255.255.0`, gateway `10.0.2.1`, DNS `127.0.0.1`

Verified with `ipconfig` (10.0.2.10) and `ping 10.0.2.1` (replies).

## Prevention / Notes
- **169.254.x.x = "this computer can't reach DHCP."** On a real help desk, check the cable or Wi-Fi, the switch port or VLAN, and whether the DHCP server or scope is up or out of addresses.
- Servers get static IPs. Clients get DHCP (which DC01 now provides; see [04-dhcp-and-dns](../docs/04-dhcp-and-dns.md)).
