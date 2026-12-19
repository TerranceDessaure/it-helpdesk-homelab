# 02: Building DC01

## VM settings
| Setting | Value |
|---------|-------|
| Name | DC01 |
| ISO | WinServer2025.iso |
| OS Version | Windows Server 2022 (64-bit) (closest VirtualBox profile) |
| Unattended install | **Off** (installed manually) |
| Memory / CPUs | 4096 MB / 2 |
| EFI | Off |
| Disk | 60 GB VDI, dynamically allocated |
| Network | Adapter 1 → NAT Network → LabNet |

![DC01 hardware](../screenshots/02-dc01-vm-hardware.png)

## Windows Server install
1. Booted from the ISO ("Press any key to boot from CD or DVD").
2. Chose **Windows Server 2025 Standard Evaluation (Desktop Experience)**. The non-Desktop Experience options install Server Core (command line only).
3. Custom install to the 60 GB unallocated disk.
4. Set the local Administrator password.
5. Logged in with **Right Ctrl + Del** (VirtualBox's Ctrl+Alt+Del).

![Server Manager on first boot](../screenshots/03-server-manager-first-boot.png)

## Post-install configuration
- Installed **VirtualBox Guest Additions** (Devices → Insert Guest Additions CD).
- Ran `ipconfig`: the server had a **169.254.x.x** address (see [Ticket 002](../tickets/002-apipa-address.md)).
- Renamed the computer to **DC01** (Server Manager → Local Server → Computer name).
- Set the time zone to **Eastern (UTC-05:00)**. AD authentication depends on accurate time.
- Set a **static IP**:

| Setting | Value |
|---------|-------|
| IP address | 10.0.2.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 10.0.2.1 |
| Preferred DNS | 127.0.0.1 (itself, since it will become the DNS server) |

- Verified with `ipconfig` and `ping 10.0.2.1`.
- Ejected the ISO from the virtual drive.
- Adjusted the display: Video Memory 128 MB, VBoxSVGA, 3D acceleration off (see [Ticket 003](../tickets/003-vm-frozen-on-restart.md)).
- 📸 Snapshot: **Static IP set**

![DC01 with static IP](../screenshots/04-dc01-static-ip.png)
