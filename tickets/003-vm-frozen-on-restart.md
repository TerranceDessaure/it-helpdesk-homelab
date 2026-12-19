# Ticket #003: VM frozen on "Restarting" screen

**Category:** Virtualization
**Priority:** Medium

## Problem
After renaming the server to DC01 and restarting, the VM sat on a black screen reading **"Restarting"** indefinitely.

## Diagnosis
- The loading dots were **not moving**, which means frozen rather than installing updates.
- No change after 15+ minutes.
- The freeze happened right after installing VirtualBox Guest Additions, which replaces the display driver. Shutdown and restart hangs are a known VirtualBox issue in that situation.

## Root Cause
The VM hung during restart, likely related to the virtual display adapter or driver.

## Resolution
1. **Machine → Reset** (the VM equivalent of holding the power button).
2. The server booted normally. The rename to DC01 had already been saved.
3. To prevent repeats, with the VM powered off:
   - Settings → Display → Video Memory **128 MB**, Graphics Controller **VBoxSVGA**, **3D Acceleration off**
   - Settings → Storage → removed the install ISO from the virtual drive

## Prevention / Notes
- Learn to tell "busy" from "frozen" (are there moving dots or progress?) before forcing a restart.
- Take a snapshot before risky changes, so a hard reset is low-risk.
