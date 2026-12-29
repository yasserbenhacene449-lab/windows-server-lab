# DC01 — First Group Policy: Block Microsoft Store for HR (`lab.internal`)

**Date:** 2026-12-29
**Lesson:** Week 3, Group Policy Objects (GPO)
**Result:** ✅ Completed and verified with evidence

## Objective

Create my first Group Policy Object, write one real setting into it
(block the Microsoft Store), link it to the HR department OU only,
and prove with PowerShell that the link and the setting exist.
IT and Sales must stay unaffected — that is the point of linking
a policy to one OU instead of the whole domain.

The session started with a from-memory review of three definitions
(Domain Controller, static IP, DNS with Active Directory): **7/10**,
up from 5/10 the day before.

## Environment

| Item | Value |
|---|---|
| Server | `DC01` — Windows Server 2025 Standard Evaluation (Desktop Experience) |
| Hypervisor | Oracle VirtualBox, 2 CPU / 4 GB RAM / 60 GB dynamic VDI |
| Domain | `lab.internal` (AD DS + integrated DNS) |
| Server IP | `10.0.2.10/24` (static) |
| Target OU | `OU=HR,DC=lab,DC=internal` |
| Previous lesson | OUs `IT` / `HR` / `Sales` / `Workstations`, users, security groups |

## Tools

- Windows PowerShell (GroupPolicy module) on `DC01`
- No GUI: every step done and verified by command

## Company-style plan

- **Reason:** HR users should not install apps from the Microsoft Store.
  A policy written once and linked to the HR OU applies to everyone
  in that department automatically — no walking from PC to PC.
- **Risk:** Low in the lab. The new GPO is unlinked until the last
  step, so it affects nobody while being built. The two default
  policies are never edited.
- **Plan:** Inspect existing GPOs → create `HR-Block-Store` →
  write the registry setting → link to `OU=HR` → verify link + value.
- **Verification:** `Get-GPInheritance` shows the link on the HR OU;
  `Get-GPRegistryValue` shows `RemoveWindowsStore = 1` (DWord).
- **Rollback:** `Remove-GPLink -Name "HR-Block-Store" -Target "OU=HR,DC=lab,DC=internal"`,
  or restore the pre-lesson snapshot. Deleting the link stops the
  policy immediately without deleting the GPO itself.

## Steps and commands

### 1. Inspect the existing policies first

```powershell
Get-GPO -All
```

`Get` = show, `GPO` = the policies, `-All` = every one of them.
Read-only, no risk. Result: only the two built-in policies exist —
`Default Domain Policy` (whole domain) and
`Default Domain Controllers Policy` (the DCs). A professional does
not edit the defaults; he creates his own policy.

![Get-GPO -All shows the two default policies](01-get-gpo-default-policies.png)

### 2. Create the new policy

```powershell
New-GPO -Name "HR-Block-Store" -Comment "Block Microsoft Store for HR users"
```

`New-GPO` creates an empty policy. The name explains itself, and
`-Comment` records *why* it exists for the next administrator.
`UserVersion: 0` proves it is still an empty sheet of paper —
and unlinked, so it applies to nobody yet.

![New-GPO creates HR-Block-Store, UserVersion 0](02-new-gpo-hr-block-store.png)

### 3. Write the setting into the policy

```powershell
Set-GPRegistryValue -Name "HR-Block-Store" -Key "HKCU\Software\Policies\Microsoft\WindowsStore" -ValueName "RemoveWindowsStore" -Type DWord -Value 1
```

- `-Name` — the policy to write into
- `-Key "HKCU\..."` — address of the setting; `HKCU` = current user settings
- `-ValueName "RemoveWindowsStore"` — the switch: remove the Store
- `-Type DWord -Value 1` — a number; `1` = enabled (blocked), `0` = allowed

**Fault diagnosed and fixed by me:** the first attempt passed the
value as a string, and PowerShell refused it —
*"For the DWord type, make sure that a number is specified for the
Value parameter."* Reading the error message gave the fix:
`-Value 1` as a number. The second attempt succeeded, proven by
`UserVersion: 1` — the policy is no longer empty.

![DWord string error, then success with -Value 1 and UserVersion 1](03-set-gpregistryvalue-dword-fix.png)

### 4. Link the policy to the HR OU

```powershell
New-GPLink -Name "HR-Block-Store" -Target "OU=HR,DC=lab,DC=internal"
```

A policy alone does nothing; the link is what makes it apply.
`-Target` is the HR room inside the company, so the rule covers
HR users only — IT and Sales are untouched. Result:
`Enabled: True`, `Target: OU=HR,DC=lab,DC=internal`, `Order: 1`
(first policy on this OU).

![New-GPLink links HR-Block-Store to OU=HR, Enabled True](04-new-gplink-ou-hr.png)

### 5. Verify link and value

```powershell
Get-GPInheritance -Target "OU=HR,DC=lab,DC=internal"
Get-GPRegistryValue -Name "HR-Block-Store" -Key "HKCU\Software\Policies\Microsoft\WindowsStore"
```

- `GpoLinks: {HR-Block-Store}` — the policy is linked to HR
- `InheritedGpoLinks: {HR-Block-Store, Default Domain Policy}` —
  HR also inherits the domain-wide policy
- `ValueName: RemoveWindowsStore`, `Value: 1`, `Type: DWord`,
  `PolicyState: Set` — the setting is written and active

![Get-GPInheritance and Get-GPRegistryValue verification](05-gpo-inheritance-verified.png)

## Results

| Check | Expected | Actual |
|---|---|---|
| Existing GPOs before | 2 defaults | ✅ `Default Domain Policy`, `Default Domain Controllers Policy` |
| New GPO created | `HR-Block-Store`, empty | ✅ `UserVersion: 0` |
| Setting written | `RemoveWindowsStore = 1` | ✅ after fixing string → number, `UserVersion: 1` |
| Link | `OU=HR` only, enabled | ✅ `Enabled: True`, `Order: 1` |
| Inheritance check | HR sees the policy | ✅ `GpoLinks: {HR-Block-Store}` |
| Value check | DWord `1`, state Set | ✅ `Value: 1`, `PolicyState: Set` |

Open / not yet tested: no Windows client is joined to the domain
yet, so the Store block has not been observed on a real HR logon.
That end-to-end test comes with the domain-joined client lab.

## Faults diagnosed

1. **DWord value as string** — Symptom: `Set-GPRegistryValue`
   rejected with *"a string is specified in the Value parameter"*.
   Cause: `-Type DWord` requires a number, the value was passed as
   text. Fix: `-Value 1`. Lesson: the error message names the
   parameter and the expected type — read it before retrying.

## Key concepts

- A GPO is a written rule; the **link** decides where it applies.
- Link to an OU = department rule. Link to the domain = company rule.
- Never edit the two default policies; create your own.
- `UserVersion` rising from 0 to 1 proves a setting was written.
- Registry policy values have types: DWord = number, `1` on / `0` off.
- Verification is part of the task: link **and** value, both shown.

🇩🇪 *Ich habe eine Gruppenrichtlinie erstellt, die den Microsoft Store für die HR-Abteilung blockiert, und sie nur mit der OU „HR“ verknüpft.*

## Security note

Blocking the Store for a department is a small example of a real
control: users install only approved software, which reduces
malware and shadow-IT risk. Screenshots were cropped to the
PowerShell window and all GPO `Id`/`GpoId` GUIDs were redacted
before publishing; internal identifiers help an attacker map the
environment and the public does not need them. No passwords, MAC
addresses, public IPs or personal data appear in the evidence.

## Lessons learned

- Inspect before creating: `Get-GPO -All` first, defaults untouched.
- An unlinked GPO is safe to build and test; linking is the moment
  it starts to matter, so link last and link narrowly.
- PowerShell errors are instructions, not walls: this one named the
  parameter, the wrong type and the fix.
- Recall is improving (5/10 → 7/10) but precise definitions still
  need daily review.

**Next step:** shared folders with NTFS/share permissions for the
department groups, then DHCP, then a fault-fixing test.
