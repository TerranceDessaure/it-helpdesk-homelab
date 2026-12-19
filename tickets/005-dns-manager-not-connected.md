# Ticket #005: DNS Manager options grayed out, no Properties

**Category:** Server / DNS
**Priority:** Medium

## Problem
In DNS Manager, right-clicking **DC01** showed almost every option grayed out, and there was no **Properties** option, so the DNS forwarders couldn't be configured.

## Diagnosis
- DC01 had **no expand arrow** and no zones (Forward/Reverse Lookup Zones) underneath it.
- That means the console wasn't connected to the DNS service. Either the service was stopped, or the console had opened before the service finished starting after a reboot.
- Checked the service: `Get-Service DNS`

## Root Cause
DNS Manager loaded before it could connect to the DNS Server service.

## Resolution
1. Refreshed and reopened DNS Manager (Tools → DNS). DC01 then showed its zones, and Properties was available.
2. (If the service is stopped: `Start-Service DNS`.)
3. Added forwarders: `Add-DnsServerForwarder -IPAddress 8.8.8.8,1.1.1.1`
4. Verified with `ping google.com` (4/4 replies).

## Prevention / Notes
- "The management console won't connect" often means **the service behind it isn't running**. Check services first.
- Know both the GUI and the PowerShell way to do common tasks.

![DNS Manager not connected](../screenshots/08-dns-manager-not-connected.png)
