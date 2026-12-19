# Ticket #004: AD DS promotion prerequisite check failed

**Category:** Server / Active Directory
**Priority:** High

## Problem
The Active Directory Domain Services Configuration Wizard stopped at **Prerequisites Check**, and the Install button was grayed out.

## Diagnosis
- The red banner looked like several errors, but reading the results showed **one real error**:
  > Verification of prerequisites for Domain Controller promotion failed. Role change is in progress or this computer needs to be restarted.
- The other red line was only a summary ("One or more prerequisites failed").
- Server Manager flag → Feature installation: *"Configuration required. Installation succeeded on DC01."* So the AD DS role itself had installed fine.

## Root Cause
A **pending restart**, most likely from Windows updates installed earlier. Windows blocks DC promotion while a restart is pending.

## Resolution
1. Cancelled the wizard.
2. Restarted the server.
3. Re-ran **Promote this server to a domain controller** with the same settings (new forest `corp.lab`).
4. The prerequisite check passed (yellow warnings only), and the installation completed.

## Prevention / Notes
- **Read the actual error text** instead of reacting to the amount of red.
- Restart after role installs or updates before doing major configuration.

![Prerequisite check failed](../screenshots/05-prereq-check-failed.png)
