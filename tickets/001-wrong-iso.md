# Ticket #001: VM wizard detected Windows 10 instead of Windows Server

**Category:** Software / Installation media
**Priority:** Medium

## Problem
While creating DC01, the VirtualBox New VM wizard set **OS Version: Windows 10 (64-bit)** and left **OS Edition** blank. The server was supposed to run Windows Server.

## Diagnosis
- Checked the ISO file name: `Windows.iso`. That's the default name the Microsoft **Media Creation Tool** gives a Windows 10/11 *client* download.
- A Windows Server evaluation ISO is named like `..._SERVER_EVAL_x64FRE_en-us.iso`, and VirtualBox detects it as a Server OS.

## Root Cause
Wrong installation media: a Windows client ISO instead of the Windows Server ISO.

## Resolution
1. Cancelled the wizard.
2. Downloaded **Windows Server 2025** from the Microsoft Evaluation Center. File: `26100.32230..._SERVER_EVAL_x64FRE_en-us.iso` (build 26100 = Server 2025).
3. Renamed the ISOs `WinServer2025.iso` and `Win11.iso`.
4. Re-ran the wizard. VirtualBox detected **Windows Server 2025 Standard Evaluation**.

## Prevention / Notes
- Verify installation media *before* starting an install. The file name and the edition the tool detects are quick checks.
- Give files clear names.
