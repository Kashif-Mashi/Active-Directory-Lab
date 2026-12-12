# 🏢 Windows Active Directory Home Lab

[![License: MIT](https://img.shields.io/github/license/Kashif-Mashi/Active-Directory-Lab?style=flat-square)](LICENSE)
![Status](https://img.shields.io/badge/status-complete-brightgreen?style=flat-square)
![Phases](https://img.shields.io/badge/phases-10-blue?style=flat-square)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2019-0078D4?style=flat-square&logo=windows&logoColor=white)
![Windows 11](https://img.shields.io/badge/Windows-11%20Pro-0078D4?style=flat-square&logo=windows11&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali-Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-7.2.22-183A61?style=flat-square&logo=virtualbox&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-scripts-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Focus](https://img.shields.io/badge/focus-Blue%20Team-1f6feb?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/Kashif-Mashi/Active-Directory-Lab?style=flat-square)

> **In one sentence:** a small company network, `kashiflab.local`, built from scratch inside VirtualBox on one 8 GB laptop, with every step explained in simple English and proven with screenshots, from the first VM to a blue team audit and hardening.

---

## 📑 Table of Contents

* [What Is This Project?](#-what-is-this-project)
* [What You Will Learn](#-what-you-will-learn)
* [Lab Architecture](#-lab-architecture)
* [The Company I Built (OUs, Users, Groups)](#-the-company-i-built)
* [Requirements](#-requirements)
* [How to Use This Repository](#-how-to-use-this-repository)
* [Phases](#-phases)
* [Results at a Glance](#-results-at-a-glance)
* [Blue Team Findings and Fixes](#-blue-team-findings-and-fixes)
* [Problems I Hit](#-problems-i-hit)
* [Limits and Next Steps](#-limits-and-next-steps)
* [Repository Structure](#-repository-structure)
* [Related Guides](#-related-guides)
* [Safety and Ethics](#-safety-and-ethics)
* [Author and License](#-author-and-license)

---

## 🎯 What Is This Project?

Most companies run on **Active Directory (AD)**. It decides who can log in, which files they can open and which rules their computer follows. A defender cannot protect what they do not understand, so I built a complete AD network myself and documented it.

The lab is a pretend company with three departments (IT, HR, Sales). It has:

* a **Domain Controller** that holds the users, DNS and DHCP,
* shared folders that each department can open (and only that department),
* **Group Policy** rules that lock down the desktops,
* a **Windows 11 workstation** that joins the domain,
* a **Kali Linux** machine that checks the lab from the outside,
* **audit and lockout settings** that I tested by attacking my own account and reading the log.

Every phase has the same layout: *goal, simple theory, the exact commands, what the screenshot shows, mistakes and fixes, and what I learned.* Someone new to AD can repeat the whole lab by following the pages in order.

---

## 🧠 What You Will Learn

| Area | What I built and checked |
| :--- | :--- |
| **Active Directory** | A domain, a Domain Controller, OUs, users and security groups |
| **DNS and DHCP** | Domain DNS and a DHCP scope that gives clients their address and DNS server |
| **File sharing** | Department shares with share permissions plus NTFS permissions, tested from a client |
| **Group Policy** | Block Control Panel, map drives by group, lock the screen and block USB |
| **Domain join** | A Windows 11 PC placed in the right OU and tested with three different users |
| **Security testing** | Host discovery, port scans and SMB checks from Kali, on my own lab only |
| **Detection and hardening** | Audit policy, account lockout, Event IDs 4625, 4740, 4720 and 4728, GPO backup |

---

## 🗺️ Lab Architecture

```mermaid
graph TD
    subgraph Host["Host laptop: Windows 11 Pro, 8 GB RAM, VirtualBox"]
        SW(("Internal Network<br/>adlab<br/>192.168.10.0/24"))
        DC["DC01<br/>Windows Server 2019<br/>AD DS, DNS, DHCP, File Server<br/>192.168.10.10"]
        CL["CLIENT01<br/>Windows 11 Pro<br/>DHCP"]
        KL["KALI01<br/>Kali Linux<br/>192.168.10.30"]
        DC --- SW
        CL --- SW
        KL --- SW
    end
```

| Machine | Role | Operating system | Address |
| :--- | :--- | :--- | :--- |
| **DC01** | Domain Controller, DNS, DHCP, file server | Windows Server 2019 | `192.168.10.10` (static) |
| **CLIENT01** | Domain workstation | Windows 11 Pro | DHCP, range `192.168.10.100` to `.200` |
| **KALI01** | Checking and scanning my own lab | Kali Linux | `192.168.10.30` (static) |

| Item | Value |
| :--- | :--- |
| Domain / NetBIOS name | `kashiflab.local` / `KASHIFLAB` |
| Network | `192.168.10.0/24`, one isolated VirtualBox **Internal Network** called `adlab` |
| Servers (static) | `192.168.10.1` to `.99` |
| Clients (DHCP) | `192.168.10.100` to `.200` |
| DNS server | `192.168.10.10` (the Domain Controller) |

---

## 🏬 The Company I Built

```text
kashiflab.local
└── KashifLab (OU)
    ├── Users
    │   ├── IT      ali.raza, hina.ahmed
    │   ├── HR      sara.khan, bilal.shah
    │   └── Sales   ahmed.malik, zainab.ali
    ├── Computers
    │   ├── Workstations   CLIENT01
    │   └── Servers
    ├── Groups      GG_IT, GG_HR, GG_Sales
    └── Admins      kashif.admin (Domain Admins)
```

| Department | Group | Drive | Share on `DC01` |
| :--- | :--- | :-: | :--- |
| Everyone | `Domain Users` | `P:` | `\\DC01\Public` |
| IT | `GG_IT` | `I:` | `\\DC01\IT` |
| HR | `GG_HR` | `H:` | `\\DC01\HR` |
| Sales | `GG_Sales` | `S:` | `\\DC01\Sales` |

| Group Policy | Linked to | What it does |
| :--- | :--- | :--- |
| `KL-Users-Restrictions` | `Users` OU | Blocks Control Panel and PC settings |
| `KL-Drive-Maps` | `Users` OU | Maps `P:`, `I:`, `H:`, `S:` by group |
| `KL-Workstation-Security` | `Workstations` OU | Locks the screen after 10 minutes and blocks USB storage |

---

## 💻 Requirements

| Item | What I used |
| :--- | :--- |
| Host computer | Windows 11 Pro laptop, **8 GB RAM**, about **75 GB** free disk |
| Virtualization | Oracle VirtualBox **7.2.22** |
| ISO files | Windows Server 2019 (evaluation), Windows 11 Pro, Kali Linux |
| Knowledge | Basic Windows use. Everything else is explained in the phases and in [THEORY.md](THEORY.md) |

> 💡 With 8 GB of RAM you cannot run all three VMs for long. The notes show how I ran only two at a time and how I saved the third.

---

## 🧭 How to Use This Repository

1. Read [Phase 0](notes/phase-00-overview-and-planning/README.md) to see the plan and the safety rules.
2. Follow the phases **in order**. Each phase builds on the one before.
3. In every phase, read the text first, then look at the screenshot under it.
4. Stuck? Open the [troubleshooting page](notes/troubleshooting/README.md), then [THEORY.md](THEORY.md).
5. Type the commands yourself instead of copying them. You learn more that way.

> The Windows 11 and Kali installations are not repeated here. Use the guides in [Related Guides](#-related-guides).

---

## 📚 Phases

| Phase | Topic | What I proved | Notes |
| :-: | :--- | :--- | :-: |
| 0 | Overview and planning | Resources checked, plan and safety rules written | [Open](notes/phase-00-overview-and-planning/README.md) |
| 1 | VirtualBox network | Private `adlab` network created | [Open](notes/phase-01-virtualbox-network/README.md) |
| 2 | Domain Controller VM | `DC01` named, static IP `192.168.10.10` | [Open](notes/phase-02-domain-controller-vm/README.md) |
| 3 | Install AD DS | The domain `kashiflab.local` exists | [Open](notes/phase-03-install-ad-ds/README.md) |
| 4 | DNS and DHCP | Names resolve, DHCP scope works | [Open](notes/phase-04-dns-and-dhcp/README.md) |
| 5 | OUs, users and groups | Users sit in the right OUs and groups | [Open](notes/phase-05-ous-users-groups/README.md) |
| 6 | File shares and permissions | One department opens its share, others cannot | [Open](notes/phase-06-file-share-permissions/README.md) |
| 7 | Group Policy | Three GPOs created, linked and backed up | [Open](notes/phase-07-group-policy/README.md) |
| 8 | Windows 11 client | Domain join, drives and restrictions tested with 3 users | [Open](notes/phase-08-windows11-client-join/README.md) |
| 9 | Kali verify and scan | Open ports and shares seen from outside, failed logons logged | [Open](notes/phase-09-kali-verify-scan/README.md) |
| 10 | Blue team audit and hardening | Lockout works and the log names the attacker | [Open](notes/phase-10-blue-team-audit-harden/README.md) |

Extra pages: 🛠️ [Troubleshooting](notes/troubleshooting/README.md) · 📘 [THEORY.md](THEORY.md) (networking and AD in simple English)

---

## ✅ Results at a Glance

| Test | Result |
| :--- | :--- |
| Client gets its address and DNS server from `DC01` | ✅ `192.168.10.100`, DNS `192.168.10.10` |
| `ali.raza` (IT) opens Control Panel | ❌ Blocked by Group Policy |
| `ali.raza` drives | `P:` and `I:` only |
| `sara.khan` (HR) drives | `P:` and `H:` only |
| `ali.raza` opens the `HR` share | ❌ Access denied (NTFS permission) |
| `kashif.admin` opens Control Panel | ✅ Allowed (the admin OU is not restricted) |
| Nmap from Kali against `DC01` | DNS, Kerberos, LDAP and SMB open. RDP filtered. SMB1 off |
| Wrong password 6 times from Kali | 🔒 Account locked. Event 4740 names the caller `KALI` |
| Account and group changes | Events 4720 and 4728 show who did what and when |

---

## 🛡️ Blue Team Findings and Fixes

| Finding (Phase 9) | Fix (Phase 10) | Proof |
| :--- | :--- | :--- |
| Lockout threshold `0`: wrong passwords never lock an account | `5` wrong passwords, 15 minute lockout | Kali got `NT_STATUS_ACCOUNT_LOCKED_OUT` on the 6th try |
| Most audit categories logged Success only | Success **and** Failure for 7 categories | `auditpol /get` |
| Minimum password length `7` | `12` | `Get-ADDefaultDomainPasswordPolicy` |
| Lockout could not be traced | Event 4740 read | `Caller Computer Name: KALI` |
| Policy change without a copy | `Default Domain Policy` backed up first | `Backup-GPO` |

Failed logons show the **source IP**, the **workstation name**, the **logon type** and the **sub status** (`0xC000006A` wrong password, `0xC0000064` user does not exist). Phase 9 and Phase 10 explain how to read them.

---

## 🔧 Problems I Hit

Real problems, with the cause and the fix, are written down on purpose.

| Problem | Where |
| :--- | :--- |
| Mouse stuck inside the VM | [Troubleshooting](notes/troubleshooting/README.md) |
| Windows Server setup looked frozen | [Troubleshooting](notes/troubleshooting/README.md) |
| VirtualBox hypervisor problem with slow VMs | [Troubleshooting](notes/troubleshooting/README.md) |
| `VERR_NO_PAGE_MEMORY` when starting a VM on 8 GB RAM | Phase 8 notes |
| Drive map path typed as `\\DC01\\Public` | [Phase 7](notes/phase-07-group-policy/README.md) |
| Wrong user name typed in a permission dialog | [Phase 6](notes/phase-06-file-share-permissions/README.md) |
| Several commands pasted at once mixed up the output | [Phase 9](notes/phase-09-kali-verify-scan/README.md) and [Phase 10](notes/phase-10-blue-team-audit-harden/README.md) |

---

## 🚧 Limits and Next Steps

This lab is one domain with one Domain Controller. These parts are **not** covered:

* backups of the whole lab (VM export, System State backup) and restore tests,
* a second Domain Controller, multiple sites or multiple domains,
* LDAP over SSL (a certificate for ports 636 and 3269),
* sending logs to a SIEM,
* Microsoft Entra ID (cloud sync).

Possible next projects: add a second DC, collect the Security log in a SIEM, and write detection rules for Events 4625 and 4740.

---

## 📂 Repository Structure

```text
Active-Directory-Lab/
├── README.md                 # this page
├── THEORY.md                 # theory in simple English
├── LICENSE
├── notes/
│   ├── phase-00-overview-and-planning/README.md
│   ├── ...
│   ├── phase-10-blue-team-audit-harden/README.md
│   └── troubleshooting/README.md
└── screenshots/
    ├── phase-01-virtualbox-network/
    ├── ...
    └── phase-10-blue-team-audit-harden/
```

Each phase keeps its own notes and its own screenshots, with the same folder name.

---

## 🔗 Related Guides

These steps are not repeated in the phases:

* 💿 [Windows 11 Installation and Configuration Guide](https://github.com/Kashif-Mashi/Blue-Team-Handbook/tree/main/Security-Operations/Windows%2011%20Installation%20%26%20Configuration%20Guide)
* 🐉 [Kali Linux Guide, Chapter 4: Installing Kali Linux](https://github.com/Kashif-Mashi/Blue-Team-Handbook/blob/main/Security-Operations/Kali%20Linux%20Guide/Chapter%204%20%E2%80%93%20Installing%20Kali%20Linux.pdf)
* 📖 [Blue Team Handbook](https://github.com/Kashif-Mashi/Blue-Team-Handbook)

---

## ⚖️ Safety and Ethics

* The lab runs on an **isolated internal network** and never touches a home or public network.
* Scanning and testing were done **only against my own lab machines**. Do the same: never scan a network you do not own.
* All passwords are **throwaway lab passwords**. They are typed at hidden prompts and never written in the notes or screenshots.
* The ISO files are evaluation editions, used for learning.

---

## 👤 Author and License

**Kashif Mashi** · [GitHub](https://github.com/Kashif-Mashi)

Released under the [MIT License](LICENSE). If this lab helped you, a ⭐ on the repository is welcome.