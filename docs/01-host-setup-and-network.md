# 01: Host Setup and Lab Network

## Goal
Prepare the host PC, install a hypervisor, download installation media, and create an isolated network for the lab.

## Host check
- Task Manager → Performance → CPU: **Virtualization: Enabled** (no BIOS change needed)
- RAM: 32 GB · Free disk: 435 GB

## Hypervisor
- Installed **Oracle VirtualBox 7** from virtualbox.org (Windows hosts), default options.

## Installation media
| File | Source | Used for |
|------|--------|----------|
| `WinServer2025.iso` | Microsoft Evaluation Center (180-day eval, build 26100) | DC01 |
| `Win11.iso` | microsoft.com/software-download/windows11 (x64 ISO) | CLIENT01 |

Renamed both ISOs so they're easy to tell apart.

## Lab network: LabNet
VirtualBox → File → Tools → Network → **NAT Networks** → Create → Properties

| Setting | Value |
|---------|-------|
| Name | LabNet |
| IPv4 Prefix | 10.0.2.0/24 |
| Enable DHCP | **Off** (DC01 will provide DHCP) |

**Why a NAT Network?** VMs on it can talk to each other *and* reach the internet through VirtualBox's built-in router (10.0.2.1), while staying separate from my home network.

**Why disable DHCP?** Two DHCP servers on one network hand out conflicting addresses. The domain controller should be the only one.

![LabNet NAT network](../screenshots/01-labnet-nat-network.png)
