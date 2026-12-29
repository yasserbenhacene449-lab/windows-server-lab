# 🖥️ Windows Server Administration & Active Directory Journey

Hands-on lab log for Windows Server administration. Week 1 covers installing Windows Server 2022 on VMware; the current lab server `DC01` runs Windows Server 2025 in VirtualBox with a static IP and is now the domain controller for the `lab.internal` domain with integrated DNS (Week 2). Week 3 organizes the company inside the domain: department OUs, users, security groups and the first Group Policy (Microsoft Store blocked for HR) are done; shared folders and DHCP are the planned next steps, documented here as each lab is completed.

---

## 🚀 Training Setup

* **Current lab server:** `DC01` — Windows Server 2025 Standard Evaluation (Desktop Experience), 2 CPU / 4 GB RAM / 60 GB dynamic VDI
* **Hypervisor:** Oracle VirtualBox (Week 1 used VMware Workstation Pro 17 with Windows Server 2022)
* **Practice focus:** hands-on configuration and troubleshooting in a virtual lab

---

## 📅 Course Navigation & Progress

### 🗓️ Week 1: VMware Setup & Windows Server 2022 Installation
* 📁 [Week 01 Documentation & Labs](./week-01)

### 🗓️ Week 2: Server Configuration, Static IP, Hostname & AD DS Promotion
* 📁 [DC01 — Install, Hostname & Static IP](./week-02/dc01-install-hostname-static-ip) ✅
* 📁 [DC01 — AD DS Installation & Promotion to Domain Controller (`lab.internal`)](./week-02/adds-promotion-lab-internal) ✅

### 🗓️ Week 3: Users, Groups, OUs & Group Policy
* 📁 [DC01 — Organizing the Company: OUs, Users & Security Groups (`lab.internal`)](./week-03/ou-users-groups-permissions) ✅
* 📁 [DC01 — First Group Policy: Block Microsoft Store for HR (`lab.internal`)](./week-03/gpo-hr-block-store) ✅
* 📁 Shared folders & permissions — planned

### 🗓️ Week 4: DNS & DHCP Services
* 📁 Planned
