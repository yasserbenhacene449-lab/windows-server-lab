# DC01 — Organizing the Company: OUs, Users & Security Groups (`lab.internal`)

**Date:** 28 December 2026
**Status:** Completed and verified. The `lab.internal` domain now has a department structure: 4 Organizational Units, 3 enabled user accounts placed in their departments, and 3 Global security groups, each user a member of their department group.

## Objective

Turn the empty `lab.internal` domain (built in the [previous lesson](../../week-02/adds-promotion-lab-internal)) into an organized small company, the way a real System Administrator would:

1. Create department OUs: `IT`, `HR`, `Sales`, `Workstations`.
2. Create one user per department: `it.admin`, `hr.user`, `sales.user`.
3. Create one Global security group per department: `GRP-IT`, `GRP-HR`, `GRP-Sales`.
4. Put each user into their department group.
5. Verify everything with PowerShell read-back commands and screenshots.

Golden rule of the lesson: **permissions belong to the group; the person sits inside the group.**

## Environment

| Item | Value |
| --- | --- |
| Hypervisor | Oracle VirtualBox |
| VM name | `DC01` |
| Operating system | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| vCPU / RAM / disk | 2 CPU / 4 GB / 60 GB dynamic VDI, EFI |
| Network | VirtualBox NAT (`10.0.2.0/24`), static IPv4 `10.0.2.10/24` |
| Domain | `lab.internal` (NetBIOS `LAB`), domain controller `DC01.lab.internal` |
| Snapshot before | `DC01-ADDS-lab-internal` |

## Tools

- Windows PowerShell (elevated) with the Active Directory module
- `New-ADOrganizationalUnit`, `New-ADUser`, `New-ADGroup`, `Add-ADGroupMember` (creation)
- `Get-ADOrganizationalUnit`, `Get-ADUser`, `Get-ADGroupMember` (verification)

## Company-style change plan

- **Reason:** A company is not one mixed pile of accounts. Departments (OUs) let an admin apply different policies and permissions per team — HR sees employee files, Sales does not. Groups carry the permissions, so joining/leaving a team is one membership change, not a permission rebuild.
- **Risk:** Low in a lab, but real habits matter: a weak or visible password, a user created in the wrong OU, or permissions given to a person instead of a group all create security debt. A personal e-mail address typed as a logon name would also leak private data into screenshots.
- **Plan:** Verify the domain first (`Get-ADDomain`) → create the 4 OUs → verify the OU list → create users with a hidden password prompt → verify each user → create the 3 security groups → add each user to their group → verify group membership.
- **Verification:** `Get-ADOrganizationalUnit -Filter *`, `Get-ADUser -Identity ...` per user, `Get-ADGroupMember -Identity ...` per group (evidence below).
- **Rollback:** VirtualBox snapshot `DC01-ADDS-lab-internal` from the previous lesson; reverting it removes today's OUs, users and groups.

## Steps

### 1. Verify the domain before building on it

```powershell
Get-ADDomain
```

`Get` = show me, `ADDomain` = the company domain. Confirmed: `Forest: lab.internal`, `NetBIOSName: LAB`, `PDCEmulator: DC01.lab.internal`, `DomainMode: Windows2025Domain`. A professional checks the foundation before building on it.

### 2. Create the department OUs

Think of the domain as a building and each OU as a room. `Workstations` is a separate room for computers, not people, so different policies can apply to devices later.

```powershell
New-ADOrganizationalUnit -Name "IT" -Path "DC=lab,DC=internal"
New-ADOrganizationalUnit -Name "HR" -Path "DC=lab,DC=internal"
New-ADOrganizationalUnit -Name "Sales" -Path "DC=lab,DC=internal"
New-ADOrganizationalUnit -Name "Workstations" -Path "DC=lab,DC=internal"
```

- `New` = create, `ADOrganizationalUnit` = a department in Active Directory.
- `-Name` = the room's name.
- `-Path "DC=lab,DC=internal"` = inside the `lab.internal` company (`DC` = Domain Component, one part of the domain name).

Verification — silence after a create command usually means success, but a professional still reads it back:

```powershell
Get-ADOrganizationalUnit -Filter * | Select-Object Name
```

`-Filter *` = all of them, `|` (pipe) passes the result to `Select-Object Name` = show only the name.

![Four OUs created and verified](01-ous-created-verified.png)

Result: `Domain Controllers` (built-in, holds `DC01` itself) plus the 4 new OUs: `IT`, `HR`, `Sales`, `Workstations`.

### 3. Create the users — password never visible

First the password is captured hidden into a variable; it is typed by the admin, never shown on screen and never shared:

```powershell
$pw = Read-Host -AsSecureString "Password"
```

- `$pw` = a small box (variable) holding the password.
- `Read-Host` = ask me and read my answer; `-AsSecureString` = hide the characters while typing (shown as `*******`).

Then the user, placed directly in their department OU:

```powershell
New-ADUser -Name "IT Admin" -SamAccountName "it.admin" -Path "OU=IT,DC=lab,DC=internal" -AccountPassword $pw -Enabled $true
New-ADUser -Name "HR User" -SamAccountName "hr.user" -Path "OU=HR,DC=lab,DC=internal" -AccountPassword $pw -Enabled $true
New-ADUser -Name "Sales User" -SamAccountName "sales.user" -Path "OU=Sales,DC=lab,DC=internal" -AccountPassword $pw -Enabled $true
```

- `-Name` = display name, `-SamAccountName` = short logon name.
- `-Path "OU=IT,..."` = which room the person sits in.
- `-AccountPassword $pw` = the key from the box. `-Enabled $true` = account active immediately (`$true` = yes).

In this lab the same temporary password was reused for the three test users. In a real company each employee gets their own temporary password and must change it at first logon (`-ChangePasswordAtLogon $true`).

Verification per user:

```powershell
Get-ADUser -Identity "it.admin"
```

![User it.admin created in OU=IT and verified](02-user-it-admin-verified.png)

`DistinguishedName: CN=IT Admin,OU=IT,DC=lab,DC=internal` is the user's full address: person → room → company. `Enabled: True` confirms the account works. The same check was run for `hr.user` and `sales.user`:

![User sales.user created in OU=Sales and verified](03-user-sales-verified.png)

### 4. Create the department security groups

The group is the department's key: whoever is inside the group holds the key.

```powershell
New-ADGroup -Name "GRP-IT" -GroupScope Global -GroupCategory Security -Path "OU=IT,DC=lab,DC=internal"
New-ADGroup -Name "GRP-HR" -GroupScope Global -GroupCategory Security -Path "OU=HR,DC=lab,DC=internal"
New-ADGroup -Name "GRP-Sales" -GroupScope Global -GroupCategory Security -Path "OU=Sales,DC=lab,DC=internal"
```

- `-GroupScope Global` = valid across the whole domain.
- `-GroupCategory Security` = a permission group. This matters: `Security` groups open doors; `Distribution` groups only receive e-mail.

### 5. Put each user into their group, then verify

```powershell
Add-ADGroupMember -Identity "GRP-IT" -Members "it.admin"
Add-ADGroupMember -Identity "GRP-HR" -Members "hr.user"
Add-ADGroupMember -Identity "GRP-Sales" -Members "sales.user"
```

`Add` = add, `-Identity` = the group, `-Members` = the person entering it.

Verification:

```powershell
Get-ADGroupMember -Identity "GRP-IT"
Get-ADGroupMember -Identity "GRP-HR"
Get-ADGroupMember -Identity "GRP-Sales"
```

![GRP-IT contains IT Admin](04-group-it-member.png)

![GRP-HR and GRP-Sales contain their users](05-groups-hr-sales-members.png)

## Results

| Object | Created | Verified |
| --- | --- | --- |
| OUs | `IT`, `HR`, `Sales`, `Workstations` | `Get-ADOrganizationalUnit -Filter *` lists all 4 (+ built-in `Domain Controllers`) |
| Users | `it.admin` (OU=IT), `hr.user` (OU=HR), `sales.user` (OU=Sales), all enabled | `Get-ADUser` per user: correct `DistinguishedName`, `Enabled: True` |
| Groups | `GRP-IT`, `GRP-HR`, `GRP-Sales` (Global, Security) | `Get-ADGroupMember` per group shows exactly its department user |

## Faults diagnosed and fixed

Real troubleshooting happened during this lesson; each fault was read from the error message, understood, and fixed:

1. **The `>>` continuation prompt.** Symptom: PowerShell waited instead of executing. Cause: an unclosed quote — a space typed right after the opening quote in `-Path " OU=IT,..."` unbalanced the quotes. Fix: `Ctrl + C` to cancel the open command, then retype carefully. Lesson: every opening quote needs its closing quote; quotes wrap one complete text value, especially values with spaces, commas or `=`.
2. **Personal e-mail as logon name.** The user principal name was typed with a personal Gmail address instead of the company domain. A logon name belongs to the company (`@lab.internal`); a personal address in a screenshot is also a phishing gift to an attacker. Fix: drop the parameter and let AD build the name inside `lab.internal`. No screenshot containing the personal address is published.
3. **Double hyphen `--Path`.** Error: `A positional parameter cannot be found that accepts argument '--Path'`. Cause: two hyphens instead of one. Fix: options always start with a single hyphen: `-Name`, `-Path`, `-Enabled`. Nothing was created by the failed command, so a clean retry was safe.
4. **`"Sales"` instead of `"sales.user"`.** Error: `Cannot find an object with identity: 'Sales'`. The group member must be the exact logon name. This one was spotted and corrected independently, without help — reading the red error text instead of guessing.

Also learned: PowerShell commands are case-insensitive (`New-ADUser` = `new-aduser`, capitals are for readability), names keep the case you type, but **passwords are case-sensitive** — one capital letter makes a different key.

## Key concepts

- **OU (Organizational Unit):** a department container for users/computers; policies and permissions can target one OU without touching the rest. People and workstations live in separate OUs.
- **User account:** one person, one logon name, one password, placed in exactly one OU. The `DistinguishedName` is its full address.
- **Security group:** carries permissions. People join/leave the group; the permissions stay with the group. Never grant permissions to a person directly.
- **Verb–Noun logic:** `Get` show, `New` create, `Add` add, `Set` change — combined with `ADUser`, `ADGroup`, `ADOrganizationalUnit`. Commands are remembered by logic and repetition in projects, not by rote; `Tab` completion and `Get-Help <command> -Examples` cover the rest.
- **Verify, don't trust silence:** every creation was read back with a `Get-` command and a screenshot.

**German professional sentence:** *Ich habe die Abteilungen als Organisationseinheiten angelegt, Benutzer erstellt und sie den Sicherheitsgruppen ihrer Abteilung zugeordnet.*

## Security note

- Passwords were entered only through `Read-Host -AsSecureString`, never displayed, never shared, and appear in evidence only as `*******`.
- Evidence images were cropped to the PowerShell window and checked one by one. Internal identifiers (`DomainSID`, `ObjectGUID`, user `SID`) were cropped out or blacked out: alone they do not break into anything, but an attacker collects such details to map a company before attacking, and publishing them has no benefit.
- The personal e-mail address that appeared in one faulty command is not published anywhere.
- Lab-only shortcut, stated honestly: one shared temporary password for three test users. Production rule: unique temporary password per employee, forced change at first logon.

## Lessons learned

- Read the red error message first; it usually names the exact problem (`'--Path'`, `'Sales'`).
- `>>` means PowerShell is still waiting for the rest of the command — check quotes before anything else.
- One small step at a time, verified, beats one long command typed in a hurry. Splitting the password into `$pw` first made the user creation reliable.
- Structure before permissions: departments and groups built today are what Group Policy and shared-folder permissions will attach to next.

**Next step:** Group Policy on the department OUs, then shared folders with group-based permissions.
