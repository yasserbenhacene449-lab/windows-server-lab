# DC01 — Windows Server 2025 Install, Hostname & Static IP

**Date:** 25 December 2026
**Status:** Completed and verified. AD DS was installed and `DC01` promoted to domain controller for `lab.internal` on 26 December 2026 — see [AD DS Installation & Promotion](../adds-promotion-lab-internal).

## Objective

Build the foundation server for a small-company lab: install Windows Server 2025, give it a clear hostname (`DC01`), assign a static IPv4 address so clients and services can always find it, verify connectivity, and take a clean snapshot to roll back to before installing AD DS.

## Environment

| Item | Value |
| --- | --- |
| Hypervisor | Oracle VirtualBox |
| VM name | `DC01` |
| Operating system | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| vCPU / RAM | 2 CPU / 4 GB |
| Disk | 60 GB dynamic VDI, EFI |
| Network | VirtualBox NAT (`10.0.2.0/24`) |
| Hostname | `DC01` (renamed from the default `WIN-…` name) |
| Static IPv4 | `10.0.2.10/24` |
| Default gateway | `10.0.2.2` |
| DNS servers | `10.0.2.10`, `10.0.2.3` |
| Snapshot | `DC01-clean-static-ip` |

## Tools

- Oracle VirtualBox (VM creation, Input menu, snapshots)
- Windows Server Manager (Local Server properties, rename)
- Windows PowerShell (static IP, DNS, verification)

## Steps

### 1. Create and install the VM

Created the `DC01` VM in VirtualBox (4 GB RAM, 2 CPU, 60 GB dynamically allocated VDI, EFI enabled) and installed **Windows Server 2025 Standard Evaluation (Desktop Experience)** from the official Microsoft evaluation ISO. Desktop Experience was chosen deliberately: learn AD visually first, Server Core later. At first logon, diagnostic data was set to **Required only** (least data principle).

### 2. Rename the server

In Server Manager → Local Server, the default hostname and DHCP-assigned address were visible before the change:

![Server Manager Local Server before rename — default hostname, WORKGROUP, IPv4 assigned by DHCP](./01-server-manager-before-rename.png)

Renamed the computer to `DC01` and restarted. Verified afterwards with:

```powershell
hostname
# DC01
```

### 3. Assign a static IPv4 address with PowerShell

Before changing anything, connectivity was verified (`ping 10.0.2.2`, 4/4 replies, 0% loss) — the "before" state. Then:

```powershell
# Disable DHCP on the adapter
Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Disabled

# Add the static address (same subnet as the gateway)
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.2.10 -PrefixLength 24 -DefaultGateway 10.0.2.2

# Point DNS at the server itself first (future DC), NAT DNS proxy second
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.0.2.10,10.0.2.3
```

### 4. Verify

```powershell
ipconfig
ping 10.0.2.2
```

![Final verification — static IPv4 10.0.2.10/24, gateway 10.0.2.2, ping 4/4 with 0% loss](./02-static-ip-ping-verified.png)

### 5. Snapshot

Took the VirtualBox snapshot **`DC01-clean-static-ip`** — a clean rollback point before any AD DS work.

## Results

- Hostname: `DC01` ✅
- Static IPv4 `10.0.2.10/24`, gateway `10.0.2.2`, DNS `10.0.2.10` + `10.0.2.3` ✅
- `ping 10.0.2.2`: Sent = 4, Received = 4, Lost = 0 (0% loss), average 0 ms ✅
- Snapshot `DC01-clean-static-ip` taken ✅
- AD DS installation/promotion: completed 26 December 2026 ✅

## Troubleshooting — errors diagnosed and fixed

| Symptom | Cause | Fix |
| --- | --- | --- |
| Could not unlock the VM with Ctrl+Alt+Del | The host intercepts the key combination | VirtualBox menu **Input → Keyboard → Insert Ctrl-Alt-Del** (or Host+Del) |
| `set-netipinerface` not recognized | Missing letter: *Interface* was misspelled | Corrected to `Set-NetIPInterface`; Tab completion prevents this |
| `-IPAdress` parameter not found | *Address* misspelled and its value missing | `-IPAddress 10.0.2.10` — every parameter needs its value |
| `Set-NetIPInterface` rejected the IP settings | Wrong cmdlet: **Set** modifies an existing setting, it does not add an address | Used `New-NetIPAddress` to add the address |
| "DefaultGateway 10.0.2.2 is not on the same network segment" | Typed `10.0.10.10` — a different subnet than the gateway | Corrected to `10.0.2.10` (same `10.0.2.0/24` network) |

## Key concepts

- A server needs a **static IP**: DHCP leases are temporary, and services such as DNS and Active Directory break if the server's address changes.
- The IP address and the default gateway must be in the **same subnet** (`/24` here).
- PowerShell verb discipline: **Set** = modify existing, **New** = create/add.
- Read the error message first — it names the exact parameter or value that is wrong.
- Company workflow: understand → plan → change → verify → document, with a rollback point (snapshot) before the next change.

> 🇩🇪 *Der Server braucht eine feste IP-Adresse, damit die Clients ihn immer finden.*

## Security note

Screenshots were cropped to the VM window and checked before publishing: the host desktop/taskbar was removed, the Windows Product ID and IPv6 addresses were redacted, and no MAC address, public IP, password, or personal data is visible. Only private lab addresses (`10.0.2.0/24`) are shown. The Administrator password was set by hand and is never documented.

## Lessons learned

- Spelling is configuration: one missing letter stops the whole command.
- Choosing the static address from the existing NAT network (not randomly) avoided subnet errors — after one deliberate lesson in what a wrong subnet looks like.
- Verify before and after every change; the ping result is the evidence, not the command.

## Next step

Done 26 December 2026: [AD DS Installation & Promotion to Domain Controller (`lab.internal`)](../adds-promotion-lab-internal) — including DNS verification, services/shares check and `dcdiag` analysis.
