# 🏢 Active Directory Home Lab

> Windows Server 2019 · Windows 11 · Kali Linux · VirtualBox
> A hands-on cybersecurity portfolio project
> Part of the [Blue-Team-Handbook](https://github.com/Kashif-Mashi/Blue-Team-Handbook)

**Author:** Kashif Mashi · **Status:** 🚧 In progress · **Deadline:** 16 Dec 2026

---

> 📘 **New to Active Directory?** Read the [Theory Guide (THEORY.md)](THEORY.md) first. It explains what AD is, its history, DNS, DHCP, GPO, permissions, auditing, hardening and troubleshooting in simple language. Then follow the practical steps below.

## 📑 Table of Contents

0. [Theory Guide](THEORY.md)
1. [Project Overview](#1-project-overview)
2. [Lab Architecture](#2-lab-architecture)
3. [Prerequisites and Resource Plan](#3-prerequisites-and-resource-plan)
4. [Phase 1 - VirtualBox Network Setup](#4-phase-1---virtualbox-network-setup)
5. [Phase 2 - Domain Controller VM](#5-phase-2---domain-controller-vm)
6. [Phase 3 - Install AD DS and Create the Domain](#6-phase-3---install-ad-ds-and-create-the-domain)
7. [Phase 4 - DNS and DHCP](#7-phase-4---dns-and-dhcp)
8. [Phase 5 - OUs, Users and Groups](#8-phase-5---ous-users-and-groups)
9. [Phase 6 - File Share and Permissions](#9-phase-6---file-share-and-permissions)
10. [Phase 7 - Group Policy (GPO)](#10-phase-7---group-policy-gpo)
11. [Phase 8 - Windows 11 Client and Domain Join](#11-phase-8---windows-11-client-and-domain-join)
12. [Phase 9 - Kali Linux: Verify and Scan Your Own Lab](#12-phase-9---kali-linux-verify-and-scan-your-own-lab)
13. [Phase 10 - Blue Team: Auditing and Hardening](#13-phase-10---blue-team-auditing-and-hardening)
14. [Phase 11 - Backup and Snapshots](#14-phase-11---backup-and-snapshots)
15. [Troubleshooting](#15-troubleshooting)
16. [What I Learned](#16-what-i-learned)
17. [Screenshot Checklist](#17-screenshot-checklist)

---

## 1. Project Overview

| Item | Detail |
|------|--------|
| **Goal** | Build a working Active Directory domain from scratch and document every step |
| **Domain name** | `kashiflab.local` (NetBIOS: `KASHIFLAB`) |
| **Skills shown** | AD DS, DNS, DHCP, users and groups, file permissions, GPO, domain join, auditing, backup |
| **Blue-team angle** | Event log monitoring, audit policy, password policy, least privilege |

> 🎯 **Why this matters:** Most companies run on Active Directory. Knowing how it is built is the first step to knowing how to defend it.

---

## 2. Lab Architecture

| VM | Role | OS | IP | RAM | Disk |
|----|------|----|----|-----|------|
| **DC01** | Domain Controller, DNS, DHCP, File Server | Windows Server 2019 | `192.168.10.10` | 2 GB | 40 GB |
| **CLIENT01** | Domain-joined workstation | Windows 11 Pro | `192.168.10.20` (static, later DHCP) | 2.5 GB | 50 GB |
| **KALI01** | Verification and scanning (your own lab only) | Kali Linux | `192.168.10.30` | 1.5 GB | 25 GB |

- **Network:** VirtualBox **Internal Network** named `adlab` (`192.168.10.0/24`). Isolated from your real network.
- **Internet:** A second **NAT** adapter, enabled only when a VM needs updates.

```
            [ Host: Windows 11 Pro, 8 GB RAM ]
                          |
              VirtualBox Internal Network "adlab"
                  192.168.10.0/24
        ------------------------------------------
        |                |                       |
   DC01 .10         CLIENT01 .20             KALI01 .30
 AD DS, DNS, DHCP   Win 11, domain user     nmap, tests
```

📸 *Add your own diagram here:* `screenshots/00-architecture.png`

---

## 3. Prerequisites and Resource Plan

| Requirement | Status |
|-------------|--------|
| VirtualBox 7.2.22 installed | ✅ |
| Windows Server 2019 ISO | ✅ |
| Windows 11 ISO | ✅ |
| Kali Linux ISO | ✅ |
| Free disk space | 75 GB (VMs use dynamic disks, about 50 GB real usage) |
| Host RAM | 8 GB |

> ⚠️ **8 GB RAM is tight.** Host Windows uses about 3-4 GB. Do not run all three VMs together except for short tests.
> - Normal work: **DC01 + CLIENT01** (4.5 GB).
> - Kali phase: **DC01 + KALI01**, with CLIENT01 powered off.
> - Close browsers while VMs run. Assign **2 CPUs** to the DC and 2 to the client.

**Disk tip:** Create all disks as **Dynamically allocated** so they only use the space they need.

---

## 4. Phase 1 - VirtualBox Network Setup

1. Open VirtualBox, **Tools**, **Network** (optional for host-only). For this lab, the **Internal Network** is chosen inside each VM's settings.
2. For every VM: **Settings**, **Network**
   - **Adapter 1:** Attached to **Internal Network**, Name: `adlab`
   - **Adapter 2:** Attached to **NAT** (enable only when you need internet)
3. For every VM: **Advanced**, set Promiscuous Mode to **Deny** (default).

📸 `screenshots/01-vbox-network-adapter1.png` · `screenshots/02-vbox-network-adapter2.png`

---

## 5. Phase 2 - Domain Controller VM

### 5.1 Create the VM

| Setting | Value |
|---------|-------|
| Name | `DC01` |
| Type / Version | Microsoft Windows / Windows 2019 (64-bit) |
| RAM | 2048 MB |
| CPU | 2 |
| Disk | 40 GB, dynamically allocated, VDI |

📸 `screenshots/03-dc01-create-vm.png` · `screenshots/04-dc01-settings-summary.png`

### 5.2 Install Windows Server 2019

1. Attach the Server 2019 ISO and start the VM.
2. Choose **Windows Server 2019 Standard (Desktop Experience)**. This gives you a GUI for screenshots.
3. Custom install on the whole disk.
4. Set a strong Administrator password.

📸 `screenshots/05-server-edition-select.png` · `screenshots/06-server-first-login.png`

### 5.3 Initial configuration

Run in **PowerShell as Administrator**:

```powershell
# Rename the server
Rename-Computer -NewName "DC01" -Restart
```

After restart, set the static IP (adapter name may differ, check with `Get-NetAdapter`):

```powershell
Get-NetAdapter
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.10.10 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
```

Install **Guest Additions** (Devices menu, Insert Guest Additions CD) for better resolution and clipboard.

Set the time zone:

```powershell
Set-TimeZone -Id "Pakistan Standard Time"
```

📸 `screenshots/07-rename-dc01.png` · `screenshots/08-static-ip.png` · `screenshots/09-ipconfig-all.png`

---

## 6. Phase 3 - Install AD DS and Create the Domain

### 6.1 Install the role

**GUI:** Server Manager, **Add Roles and Features**, Role-based, select **Active Directory Domain Services**, include management tools, Install.

**PowerShell:**

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

📸 `screenshots/10-add-roles-wizard.png` · `screenshots/11-adds-installed.png`

### 6.2 Promote to a Domain Controller

**GUI:** Server Manager flag icon, **Promote this server to a domain controller**, **Add a new forest**, Root domain name: `kashiflab.local`.

| Option | Value |
|--------|-------|
| Forest / domain functional level | Windows Server 2016 (highest in the list for 2019) |
| DNS server | ✅ checked |
| Global Catalog | ✅ checked |
| DSRM password | Set and store safely |

**PowerShell equivalent:**

```powershell
Install-ADDSForest `
  -DomainName "kashiflab.local" `
  -DomainNetbiosName "KASHIFLAB" `
  -InstallDns `
  -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM password") `
  -Force
```

The server restarts. Log in as `KASHIFLAB\Administrator`.

📸 `screenshots/12-promote-wizard-forest.png` · `screenshots/13-prereq-check-pass.png` · `screenshots/14-login-kashiflab-admin.png`

### 6.3 Verify

```powershell
Get-ADDomain
Get-ADForest
dcdiag /q
Get-Service NTDS, DNS, Netlogon, KDC
```

📸 `screenshots/15-get-addomain.png` · `screenshots/16-dcdiag.png`

---

## 7. Phase 4 - DNS and DHCP

### 7.1 DNS checks

- Open **DNS Manager**. Confirm the forward zone `kashiflab.local` and the `_msdcs` zone exist.
- Add a **reverse lookup zone** for `192.168.10.x`.
- Add a forwarder (for example `8.8.8.8`) so VMs can reach the internet when NAT is on.

```powershell
Add-DnsServerPrimaryZone -NetworkId "192.168.10.0/24" -ReplicationScope Domain
Add-DnsServerForwarder -IPAddress 8.8.8.8
Resolve-DnsName dc01.kashiflab.local
nslookup kashiflab.local
```

📸 `screenshots/17-dns-manager-zones.png` · `screenshots/18-nslookup.png`

### 7.2 DHCP

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerInDC -DnsName "dc01.kashiflab.local" -IPAddress 192.168.10.10
Add-DhcpServerv4Scope -Name "LabScope" -StartRange 192.168.10.100 -EndRange 192.168.10.200 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -DnsServer 192.168.10.10 -DnsDomain "kashiflab.local" -Router 192.168.10.1
```

Complete the post-install DHCP configuration in Server Manager (Authorize).

📸 `screenshots/19-dhcp-installed.png` · `screenshots/20-dhcp-scope.png`

> If you use DHCP, keep CLIENT01 on a static address until the domain join works, then switch.

---

## 8. Phase 5 - OUs, Users and Groups

### 8.1 Design

```
kashiflab.local
 └── Lab
      ├── Users
      │    ├── IT
      │    ├── HR
      │    └── Students
      ├── Computers
      │    ├── Workstations
      │    └── Servers
      └── Groups
```

| Group | Purpose |
|-------|---------|
| `GG-IT` | IT staff |
| `GG-HR` | HR staff |
| `GG-Students` | Students |
| `GG-FileShare-RW` | Read/write on the shared folder |

### 8.2 Create OUs (GUI)

**Active Directory Users and Computers**, right-click domain, **New**, **Organizational Unit**.

📸 `screenshots/21-aduc-ou-structure.png`

### 8.3 Create OUs (PowerShell)

```powershell
$base = "DC=kashiflab,DC=local"
New-ADOrganizationalUnit -Name "Lab" -Path $base
New-ADOrganizationalUnit -Name "Users" -Path "OU=Lab,$base"
New-ADOrganizationalUnit -Name "Computers" -Path "OU=Lab,$base"
New-ADOrganizationalUnit -Name "Groups" -Path "OU=Lab,$base"
"IT","HR","Students" | ForEach-Object { New-ADOrganizationalUnit -Name $_ -Path "OU=Users,OU=Lab,$base" }
"Workstations","Servers" | ForEach-Object { New-ADOrganizationalUnit -Name $_ -Path "OU=Computers,OU=Lab,$base" }
```

### 8.4 Create users

Single user:

```powershell
New-ADUser -Name "Ali Khan" -SamAccountName "ali.khan" `
  -UserPrincipalName "ali.khan@kashiflab.local" `
  -Path "OU=IT,OU=Users,OU=Lab,DC=kashiflab,DC=local" `
  -AccountPassword (Read-Host -AsSecureString "Password") `
  -Enabled $true -ChangePasswordAtLogon $true
```

Bulk from CSV (`users.csv`):

```csv
First,Last,Sam,OU
Sara,Ahmed,sara.ahmed,HR
Bilal,Raza,bilal.raza,Students
Hina,Malik,hina.malik,Students
```

```powershell
Import-Csv .\users.csv | ForEach-Object {
  New-ADUser -Name "$($_.First) $($_.Last)" -GivenName $_.First -Surname $_.Last `
    -SamAccountName $_.Sam -UserPrincipalName "$($_.Sam)@kashiflab.local" `
    -Path "OU=$($_.OU),OU=Users,OU=Lab,DC=kashiflab,DC=local" `
    -AccountPassword (ConvertTo-SecureString "Temp#Pass2026!" -AsPlainText -Force) `
    -Enabled $true -ChangePasswordAtLogon $true
}
```

> 🔒 Use throwaway lab passwords only, and never reuse real ones in a public repo.

📸 `screenshots/22-new-user-gui.png` · `screenshots/23-csv-bulk-script.png` · `screenshots/24-users-in-ous.png`

### 8.5 Create groups and add members

```powershell
"GG-IT","GG-HR","GG-Students","GG-FileShare-RW" | ForEach-Object {
  New-ADGroup -Name $_ -GroupScope Global -GroupCategory Security -Path "OU=Groups,OU=Lab,DC=kashiflab,DC=local"
}
Add-ADGroupMember -Identity "GG-IT" -Members "ali.khan"
Add-ADGroupMember -Identity "GG-FileShare-RW" -Members "GG-IT","GG-HR"
Get-ADGroupMember "GG-IT"
```

📸 `screenshots/25-groups-created.png` · `screenshots/26-group-members.png`

---

## 9. Phase 6 - File Share and Permissions

```powershell
New-Item -Path "C:\Shares\Company" -ItemType Directory
New-SmbShare -Name "Company" -Path "C:\Shares\Company" -FullAccess "KASHIFLAB\Domain Admins" -ChangeAccess "KASHIFLAB\GG-FileShare-RW"
```

**NTFS permissions:** Folder, Properties, Security, Advanced. Disable inheritance, then grant **Modify** to `GG-FileShare-RW` and **Full control** to Domain Admins.

| Layer | Who | Access |
|-------|-----|--------|
| Share | GG-FileShare-RW | Change |
| NTFS | GG-FileShare-RW | Modify |
| NTFS | Domain Admins | Full control |

> 💡 Rule: the **most restrictive** of share and NTFS permissions wins.

📸 `screenshots/27-share-created.png` · `screenshots/28-ntfs-permissions.png`

---

## 10. Phase 7 - Group Policy (GPO)

Open **Group Policy Management** (`gpmc.msc`). Create GPOs and link them to OUs.

| GPO | Linked to | Setting |
|-----|-----------|---------|
| `Password-Policy` | Domain | Min length 12, complexity on, lockout after 5 attempts, lockout duration 15 min |
| `Student-Restrictions` | OU Students | Block Control Panel, remove Run, disable USB storage |
| `Map-Company-Drive` | OU Users | Map `\\DC01\Company` as drive `S:` |
| `Desktop-Wallpaper` | OU Users | Set a lab wallpaper |

**Password policy path:** Computer Configuration, Policies, Windows Settings, Security Settings, Account Policies.

> Domain password policy must be set in a GPO linked at the **domain** level (Default Domain Policy or a dedicated GPO with higher precedence).

Force and verify:

```powershell
gpupdate /force
gpresult /r
Get-GPO -All | Select DisplayName, GpoStatus
```

📸 `screenshots/29-gpmc-overview.png` · `screenshots/30-password-policy-gpo.png` · `screenshots/31-student-gpo-settings.png` · `screenshots/32-gpo-link-order.png`

---

## 11. Phase 8 - Windows 11 Client and Domain Join

### 11.1 Create the VM

| Setting | Value |
|---------|-------|
| Name | `CLIENT01` |
| RAM | 2560 MB (raise to 4 GB for smoother use when DC is off) |
| CPU | 2 |
| Disk | 50 GB, dynamic |
| EFI / TPM | VirtualBox 7.2 supports TPM 2.0 and Secure Boot for Windows 11. Keep **Skip Unattended Installation** checked if you want manual control. |

If the installer says the PC cannot run Windows 11: press **Shift+F10**, run `regedit`, create `HKLM\SYSTEM\Setup\LabConfig` with DWORD values `BypassTPMCheck`, `BypassSecureBootCheck`, `BypassRAMCheck` set to `1`.

If setup forces an online Microsoft account: **Shift+F10**, run `oobe\bypassnro`, then choose "I don't have internet".

📸 `screenshots/33-client-vm-create.png` · `screenshots/34-win11-installed.png`

### 11.2 Point DNS to the DC

On CLIENT01 (PowerShell, admin):

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.10.20 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10
ping dc01.kashiflab.local
nslookup kashiflab.local
```

> 🔑 **Most join failures are DNS.** The client must use the DC as its only DNS server.

📸 `screenshots/35-client-ip-dns.png` · `screenshots/36-ping-dc.png`

### 11.3 Join the domain

```powershell
Add-Computer -DomainName "kashiflab.local" -Credential KASHIFLAB\Administrator -Restart
```

Or GUI: Settings, System, About, **Domain or workgroup**, Change.

📸 `screenshots/37-join-domain-dialog.png` · `screenshots/38-welcome-to-domain.png`

### 11.4 Log in as a domain user

Sign in as `KASHIFLAB\ali.khan`, change the password on first logon, and confirm:

- GPO applied (wallpaper, mapped drive `S:`)
- `whoami` shows `kashiflab\ali.khan`
- `gpresult /r` lists the applied GPOs

On the DC, move the computer object from **Computers** to `OU=Workstations`.

📸 `screenshots/39-domain-user-login.png` · `screenshots/40-whoami-gpresult.png` · `screenshots/41-mapped-drive.png` · `screenshots/42-computer-in-ou.png`

---

## 12. Phase 9 - Kali Linux: Verify and Scan Your Own Lab

> ⚠️ **Scope:** Only scan machines in your own isolated lab network. Never run these against networks you do not own.

Power off CLIENT01 if RAM is low.

### 12.1 Create the VM

| Setting | Value |
|---------|-------|
| Name | `KALI01` |
| Type | Linux / Debian 64-bit |
| RAM / CPU / Disk | 1.5 GB / 2 / 25 GB dynamic |
| Network | Internal Network `adlab` |

Set a static IP in the GUI network manager: `192.168.10.30/24`, DNS `192.168.10.10`.

📸 `screenshots/43-kali-vm-create.png` · `screenshots/44-kali-ip.png`

### 12.2 Connectivity and DNS

```bash
ping -c 3 192.168.10.10
nslookup kashiflab.local 192.168.10.10
```

### 12.3 See what the DC exposes

```bash
nmap -sS -sV -p- 192.168.10.10 -oN dc01-scan.txt
```

Typical open ports to document and explain:

| Port | Service | Why it is open |
|------|---------|----------------|
| 53 | DNS | Name resolution for the domain |
| 88 | Kerberos | Authentication |
| 135 | RPC | Windows remote procedures |
| 139 / 445 | NetBIOS / SMB | File sharing |
| 389 / 636 | LDAP / LDAPS | Directory queries |
| 3268 | Global Catalog | Forest-wide search |
| 3389 | RDP | Remote desktop (if enabled) |

📸 `screenshots/45-nmap-dc01.png`

### 12.4 Blue-team view of the same scan

Immediately after the scan, check the DC for evidence (see Phase 10): Windows Firewall log entries and any logon events. The goal of this section is to **see what an administrator sees**, and then reduce the exposed surface.

---

## 13. Phase 10 - Blue Team: Auditing and Hardening

### 13.1 Enable audit policy

Use a GPO linked to **Domain Controllers**: Computer Configuration, Policies, Windows Settings, Security Settings, Advanced Audit Policy Configuration.

| Category | Setting |
|----------|---------|
| Account Logon | Audit Kerberos Authentication Service: Success, Failure |
| Account Management | User Account Management, Security Group Management: Success, Failure |
| Logon/Logoff | Logon, Logoff, Account Lockout: Success, Failure |
| DS Access | Directory Service Changes: Success |
| Policy Change | Audit Policy Change: Success |

Quick check:

```powershell
auditpol /get /category:*
```

📸 `screenshots/46-audit-gpo.png` · `screenshots/47-auditpol.png`

### 13.2 Generate and find events

Create test activity, then find it in **Event Viewer**, Windows Logs, **Security**.

| Test action | Event ID |
|-------------|----------|
| Successful logon | 4624 |
| Failed logon (wrong password) | 4625 |
| Account locked out | 4740 |
| User account created | 4720 |
| User added to security group | 4728 |
| Password reset attempt | 4724 |
| Kerberos ticket request | 4768 / 4769 |

PowerShell filter example:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 10 |
  Select TimeCreated, Message | Format-List
```

Test: on CLIENT01, enter a wrong password 5 times for `bilal.raza`. Confirm the lockout in event 4740 and unlock the account in ADUC.

📸 `screenshots/48-event-4625.png` · `screenshots/49-event-4740.png` · `screenshots/50-event-4720.png`

### 13.3 Hardening checklist

| Item | Done |
|------|------|
| Strong password and lockout policy (Phase 7) | ☐ |
| Rename or disable built-in `Administrator` for daily use, use named admin accounts | ☐ |
| Daily users are **not** in Domain Admins | ☐ |
| Disable SMBv1 | ☐ |
| Keep Windows Defender and Firewall on | ☐ |
| Restrict RDP to the Admins group only | ☐ |
| Enable the AD Recycle Bin | ☐ |
| Windows Updates installed | ☐ |

```powershell
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol
Get-SmbServerConfiguration | Select EnableSMB1Protocol
Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target 'kashiflab.local'
```

📸 `screenshots/51-smb1-disabled.png` · `screenshots/52-recycle-bin.png`

---

## 14. Phase 11 - Backup and Snapshots

1. **VirtualBox snapshots** at key points: after Server install, after AD promotion, after GPOs, after client join. Name them clearly.
2. **Windows Server Backup:**

```powershell
Install-WindowsFeature Windows-Server-Backup
wbadmin start systemstatebackup -backupTarget:E: -quiet
```

(Add a second virtual disk for the backup target.)

📸 `screenshots/53-vbox-snapshots.png` · `screenshots/54-system-state-backup.png`

---

## 15. Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| Cannot join domain | Client DNS not pointing to DC | Set DNS to `192.168.10.10` only, retest `nslookup kashiflab.local` |
| "Domain not found" | Wrong adapter or network name | Both VMs must use Internal Network `adlab` |
| Slow or frozen VMs | Out of RAM | Run only two VMs, close host apps |
| Time or Kerberos errors | Clock difference over 5 minutes | Sync time with the DC (`w32tm /resync`) |
| GPO not applying | Wrong OU or link, not refreshed | `gpupdate /force`, check `gpresult /r` |
| Windows 11 will not install | TPM / RAM check | Use the LabConfig bypass in 11.1 |
| Disk full on host | Dynamic disks grew | Delete old snapshots, compact disks |

---

## 16. What I Learned

- How a domain, forest and DC fit together, and why DNS is the backbone of AD
- Managing identities at scale with OUs, groups and PowerShell
- Controlling workstations centrally with Group Policy
- How to read Windows Security events and spot failed logons and lockouts
- How exposed ports on a DC relate to the services it provides, and how to reduce risk

---

## 17. Screenshot Checklist

Store images in a `screenshots/` folder next to this README and keep the exact file names above. Tips:

- Capture the whole window, include the VM name and the clock when you can.
- Blur or avoid real passwords and any personal email.
- Use `Host key + E` in VirtualBox for quick screenshots, or the Snipping Tool (`Win+Shift+S`).

**Repo layout:**

```
Active-Directory-Lab/
├── README.md
├── screenshots/
├── scripts/
│   ├── create-ous.ps1
│   ├── bulk-users.ps1
│   └── users.csv
└── notes/
```

---

> Build your lab. Document your work. Show your skills.
>
> Part of the [Blue-Team-Handbook](https://github.com/Kashif-Mashi/Blue-Team-Handbook) · Kashif Mashi