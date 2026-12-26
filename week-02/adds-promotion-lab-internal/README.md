# DC01 — AD DS Installation & Promotion to Domain Controller (`lab.internal`)

**Date:** 26 December 2026
**Status:** Completed and verified. `DC01` is now the domain controller for the new forest/domain **`lab.internal`**, with integrated DNS.

## Objective

Promote the foundation server `DC01` (built in the previous lesson) to a domain controller: install the Active Directory Domain Services role, create the `lab.internal` forest with DNS, verify domain logon, DNS registration, core services and SYSVOL/NETLOGON shares, analyse the health-check output honestly, and take a snapshot of the working domain.

## Environment

| Item | Value |
| --- | --- |
| Hypervisor | Oracle VirtualBox |
| VM name | `DC01` |
| Operating system | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| vCPU / RAM / disk | 2 CPU / 4 GB / 60 GB dynamic VDI, EFI |
| Network | VirtualBox NAT (`10.0.2.0/24`) |
| Static IPv4 | `10.0.2.10/24`, gateway `10.0.2.2` |
| Time zone | (UTC+01:00) West Central Africa — corrected before promotion |
| Domain (forest root) | `lab.internal` |
| NetBIOS name | `LAB` |
| Domain mode | `Windows2025Domain` |
| FSMO roles | All on `DC01.lab.internal` (PDC Emulator, RID Master, Infrastructure Master) |
| Snapshots | `DC01-clean-static-ip` (before), `DC01-ADDS-lab-internal` (after) |

## Tools

- Windows PowerShell (role installation, promotion, verification)
- Server Manager (Local Server properties check)
- Oracle VirtualBox (snapshots, crash recovery)
- `nslookup`, `dcdiag`, `net share` (verification and health check)

## Company-style change plan

- **Reason:** A small-company network needs one authority for user accounts, passwords and permissions. Active Directory is that authority; DNS is how clients find it.
- **Risk:** Promotion is hard to undo and a wrong domain name would be baked into the forest. A weak DSRM (Directory Services Restore Mode) password would leave the emergency recovery account guessable. Wrong server time breaks Kerberos logon and certificates.
- **Plan:** Verify hostname/static IP first → correct time zone and date → install the AD DS role with management tools → review the promotion command character by character before confirming → promote with integrated DNS → verify logon, domain, DNS, services and shares → health check with `dcdiag /q` → clean restart → snapshot.
- **Verification:** `LAB\Administrator` logon, `Get-ADDomain`, `nslookup dc01.lab.internal`, `Get-Service`, `net share`, `dcdiag /q` (evidence below).
- **Rollback:** VirtualBox snapshot `DC01-clean-static-ip` taken before the change; reverting it would remove AD DS and allow a clean retry.

## Steps

### 1. Pre-checks — identity, address, time

In Server Manager → Local Server: hostname `DC01`, static IPv4 `10.0.2.10`, still `WORKGROUP` (expected before promotion). Two faults found and fixed first:

- Time zone was UTC-08 → corrected to **(UTC+01:00) West Central Africa**.
- The VM date was one day behind → corrected and verified:

```powershell
Set-Date -Date (Get-Date).AddDays(1)
Get-Date
# Saturday, December 26, 2026
```

Correct time matters: Kerberos logon, certificates and event logs all depend on it.

### 2. Install the AD DS role

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

`-IncludeManagementTools` adds the administration tools (users, computers, groups) — installing the role and promoting the server are two different steps.

![AD DS role installation — Success: True, Restart Needed: No](./01-adds-role-install-success.png)

Result: `Success: True`, `Restart Needed: No`, `Exit Code: Success`.

### 3. Promote to domain controller

```powershell
Install-ADDSForest -DomainName "lab.internal" -InstallDns
```

The wizard asked for the **DSRM password** — the emergency password for restoring Active Directory after a disaster. It was set by hand, is different from the Administrator password, and is never documented or shared. After confirmation the forest was created, DNS installed with it, and the server restarted. The logon screen then showed the new domain account:

![Domain logon after promotion — LAB\Administrator](./02-domain-login-lab-administrator.png)

`LAB\Administrator` proves the point: this is no longer a standalone server account, it is the domain administrator of `lab.internal`.

### 4. Verify the domain

```powershell
Get-ADDomain
```

![Get-ADDomain — Forest lab.internal, NetBIOS LAB, DC01.lab.internal holds the FSMO roles, Windows2025Domain (DomainSID and ObjectGUID redacted)](./03-get-addomain-verified.png)

Verified: `Forest: lab.internal`, `NetBIOSName: LAB`, `PDCEmulator`, `RIDMaster` and `InfrastructureMaster` all `DC01.lab.internal`, `DomainMode: Windows2025Domain`.

### 5. Verify DNS registration

```powershell
nslookup dc01.lab.internal
```

![nslookup dc01.lab.internal returns 10.0.2.10 (IPv6 address redacted)](./04-nslookup-dc01-lab-internal.png)

The name resolves to the static address `10.0.2.10` — clients can find the domain controller by name, which is exactly why the static IP from the previous lesson matters.

### 6. Verify services and shares

```powershell
Get-Service NTDS, Netlogon, KDC, DFSR, DNS
net share
```

![All core services Running; SYSVOL and NETLOGON shares present](./05-services-and-shares-running.png)

All five services `Running`; both `SYSVOL` and `NETLOGON` shares present.

### 7. Health check and snapshot

```powershell
dcdiag /q
```

`/q` shows errors only. The output was analysed instead of ignored (see Troubleshooting). After a clean restart and re-check, the snapshot **`DC01-ADDS-lab-internal`** was taken — the rollback point for the working domain.

## Results

- AD DS role installed: `Success: True`, no restart needed ✅
- Forest/domain `lab.internal` created with integrated DNS ✅
- Domain logon as `LAB\Administrator` ✅
- `Get-ADDomain`: forest, NetBIOS name, FSMO roles and domain mode verified ✅
- `nslookup dc01.lab.internal` → `10.0.2.10` ✅
- Services NTDS, Netlogon, KDC, DFSR, DNS all `Running` ✅
- `SYSVOL` and `NETLOGON` shares present ✅
- Snapshot `DC01-ADDS-lab-internal` taken ✅
- Recall quiz: first attempt 6/10, corrected answers understood (install vs. promotion, static IP, DNS, DSRM, `dcdiag /q`) ✅

## Troubleshooting — faults diagnosed and fixed

| Symptom | Cause | Fix |
| --- | --- | --- |
| Promotion command showed `-DomainName "lab.internel"` | Typo caught while reviewing the confirmation prompt — one letter would have named the whole forest wrongly, and renaming a forest afterwards is painful | Answered **No** at the prompt (safe cancel, nothing changed), re-ran with `lab.internal`, reviewed character by character before confirming |
| `Verification of prerequisites … failed. The Directory Services Restore Mode password does not meet the password complexity requirements` | The first DSRM password was too weak; Windows refused to create a guessable emergency-recovery account | Set a strong, unique DSRM password by hand (long passphrase, mixed character classes); prerequisite checks then passed (`All tests completed successfully`) |
| Yellow DNS delegation warning during promotion | Normal for a new internal-only forest: there is no parent DNS zone to delegate from | No action required, as the warning itself states |
| VirtualBox crashed (`VirtualBoxVM.exe` application error, VM state `Aborted`) during the promotion reboot | Hypervisor crash on the host, not a guest/configuration fault; the promotion itself had already completed | Restarted the VM from VirtualBox Manager — it booted to the `LAB\Administrator` logon; no snapshot rollback needed |
| `dcdiag /q` reported DFSR/SYSVOL, RID allocator and KDC events | Timestamps showed the events came from the crash-interrupted first boot (14:47–14:49), before the clean restart; services and shares checked out healthy afterwards | Verified services + shares, performed a clean restart, re-ran `dcdiag /q` and compared timestamps instead of assuming |
| Recurring KDC Event ID 7, blank account name, lookup type `0x108` | Known Windows Server 2025 domain-controller issue documented by Microsoft; with a blank account name it does not affect functionality and can be safely ignored | Documented and monitored; no configuration change made on the basis of a known-benign event |
| Administrator password briefly forgotten at first domain logon | Human memory, possibly keyboard layout (ENG/FRA symbol differences) | Calm retries with layout awareness; logon succeeded. Lesson: admin passwords belong in a password manager, never in documentation |

## Key concepts

- **Install ≠ promote:** installing AD DS puts the role and tools on the server; promotion makes it a domain controller and creates the domain.
- A domain controller needs a **static IP** and correct **time** — clients must always find it at the same address, and Kerberos depends on synchronized clocks.
- **DNS is part of Active Directory**, not an extra: clients use DNS to locate the domain controller and its services.
- **DSRM** is the emergency restore account for Active Directory; its password must be strong, unique, and stored safely — whoever knows it can take over the domain in a restore scenario.
- Review before you confirm: the confirmation prompt is the last cheap moment to catch a typo.
- Read health-check output by **timestamp and cause**, not by fear: crash-time events, historical events and known-benign events are different from a live fault.
- A snapshot is a fast rollback point for experiments, **not a backup**.

> 🇩🇪 *Ich habe DC01 zum Domain Controller für die Domäne lab.internal hochgestuft und DNS, Dienste und SYSVOL erfolgreich überprüft.*

## Security note

Screenshots were cropped to the VM/PowerShell window and checked before publishing: the host desktop/taskbar was removed, the DomainSID, ObjectGUID and IPv6 address were redacted, and no MAC address, public IP, password, or personal data is visible. Only private lab addresses (`10.0.2.0/24`) and the internal domain name are shown. The Administrator and DSRM passwords were set by hand and are never documented.

## Lessons learned

- The most valuable catch of the day cost nothing: reading the confirmation prompt and spotting `lab.internel` before pressing Yes.
- Windows rejecting a weak DSRM password is defensive security working as designed — the system stopped a future incident at creation time.
- A hypervisor crash during a reboot looks like total failure; checking what actually completed (domain logon, services, shares) before rolling back saved the whole build.
- `dcdiag /q` output is evidence to analyse, not a verdict: separate crash-time noise and known-benign events from real faults.

## Next step

Build the company structure inside the domain: organizational units (departments), user accounts and groups with least-privilege permissions, then a first Group Policy. (Open — not done yet.)
