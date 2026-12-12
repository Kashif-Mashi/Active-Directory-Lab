# Active Directory Home Lab

<p align="center">
  <img src="assets/banner.png" alt="Active Directory Lab Banner" width="100%">
</p>

<p align="center">
  A hands-on Windows Active Directory environment built with VirtualBox, focused on domain administration, network services, access control, and blue-team security.
</p>

<p align="center">
  ![Windows Server](https://img.shields.io/badge/Windows_Server-2019-0078D4?style=flat-square)
  ![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?style=flat-square)
  ![Kali Linux](https://img.shields.io/badge/Kali-Linux-557C94?style=flat-square)
  ![VirtualBox](https://img.shields.io/badge/VirtualBox-7.2-183A61?style=flat-square)
</p>

---

## About the Project

This project demonstrates the practical implementation of a Windows Active Directory environment for Systems and Network Administration (SNA) and cybersecurity learning.

The lab simulates a small organizational network where a Windows Server acts as the Domain Controller and manages users, computers, authentication, network services, and security policies.

It also includes a Windows 11 domain workstation and Kali Linux for controlled network verification and security testing.

The objective is to understand how enterprise Windows environments are deployed, administered, monitored, and secured through hands-on practice.

**Author:** Kashif Mashi  
**Domain:** `kashiflab.local`  
**NetBIOS Name:** `KASHIFLAB`  
**Lab Network:** `192.168.10.0/24`  
**Virtual Network:** `adlab`

## Lab Architecture

The environment consists of three virtual machines connected through an isolated VirtualBox Internal Network.

| Machine | Operating System | Purpose | IP Address |
|---|---|---|---|
| DC01 | Windows Server 2019 | Domain Controller, AD DS, DNS, DHCP and File Server | `192.168.10.10` |
| CLIENT01 | Windows 11 Pro | Domain-joined workstation | `192.168.10.20` |
| KALI01 | Kali Linux | Network discovery and security testing | `192.168.10.30` |

**Network Configuration**

- VirtualBox Internal Network: `adlab`
- Network Range: `192.168.10.0/24`
- Domain Controller: `192.168.10.10`
- DNS Server: `192.168.10.10`
- NAT adapter: Used when temporary internet access is required.

All lab machines communicate through the isolated virtual network.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Windows Server 2019 | Server administration and domain management |
| Active Directory Domain Services | Centralized identity and access management |
| DNS | Domain name resolution |
| DHCP | Automatic IP address assignment |
| Group Policy | Centralized security and configuration management |
| Windows 11 Pro | Domain client and policy testing |
| Kali Linux | Network discovery and security verification |
| Nmap | Network and service enumeration |
| PowerShell | Windows administration and automation |
| Oracle VirtualBox | Virtual machine and network management |

## Key Areas Implemented

### 1. Active Directory and Domain Management
- Active Directory Domain Services installation.
- Domain Controller configuration.
- Domain creation and management.
- Organizational Unit (OU) structure.
- Domain user and security group administration.

### 2. Network Services
- DNS configuration and record management.
- Reverse lookup zones.
- DHCP server installation and authorization.
- DHCP scopes and IP address allocation.
- Domain name resolution testing.

### 3. Access Control and Group Policy
- Security group-based access management.
- SMB file sharing.
- NTFS permissions.
- Department-based access restrictions.
- Group Policy Objects (GPOs).
- Drive mapping and workstation security policies.

### 4. Domain Client Management
- Windows 11 domain joining.
- Domain user authentication.
- Group Policy verification.
- Shared folder access testing.
- Client-side network troubleshooting.

### 5. Security Testing and Blue-Team Hardening
- Network discovery using Kali Linux.
- Service enumeration using Nmap.
- Windows Security Event Log analysis.
- Authentication failure monitoring.
- Account lockout policy configuration.
- Password policy enforcement.
- Audit policy configuration.
- Security hardening and verification.

## Documentation

The repository includes a theoretical guide and practical documentation covering the lab implementation.

**Theory Guide**

- [Active Directory Theory Guide](THEORY.md)

**Practical Documentation**

- [Phase 00 — Overview and Planning](notes/phase-00-overview-and-planning/README.md)
- [Phase 01 — VirtualBox Network Setup](notes/phase-01-virtualbox-network/README.md)
- [Phase 02 — Domain Controller VM](notes/phase-02-domain-controller-vm/README.md)
- [Phase 03 — Install AD DS and Create the Domain](notes/phase-03-install-ad-ds/README.md)
- [Phase 04 — DNS and DHCP](notes/phase-04-dns-and-dhcp/README.md)
- [Phase 05 — OUs, Users and Groups](notes/phase-05-ous-users-groups/README.md)
- [Phase 06 — File Sharing and Permissions](notes/phase-06-file-share-permissions/README.md)
- [Phase 07 — Group Policy](notes/phase-07-group-policy/README.md)
- [Phase 08 — Windows 11 Domain Join](notes/phase-08-windows-client-join/README.md)
- [Phase 09 — Kali Linux Verification and Scanning](notes/phase-09-kali-verify-scan/README.md)
- [Phase 10 — Blue-Team Auditing and Hardening](notes/phase-10-blue-team-audit-harden/README.md)
- [Troubleshooting Notes](notes/troubleshooting/README.md)

## Repository Structure

```text
Active-Directory-Lab/
│
├── README.md
├── THEORY.md
├── LICENSE
│
├── notes/
│   ├── phase-00-overview-and-planning/
│   ├── phase-01-virtualbox-network/
│   ├── phase-02-domain-controller-vm/
│   ├── phase-03-install-ad-ds/
│   ├── phase-04-dns-and-dhcp/
│   ├── phase-05-ous-users-groups/
│   ├── phase-06-file-share-permissions/
│   ├── phase-07-group-policy/
│   ├── phase-08-windows-client-join/
│   ├── phase-09-kali-verify-scan/
│   ├── phase-10-blue-team-audit-harden/
│   └── troubleshooting/
│
└── screenshots/
    ├── phase-01-virtualbox-network/
    ├── phase-02-domain-controller-vm/
    ├── phase-03-install-ad-ds/
    ├── phase-04-dns-and-dhcp/
    ├── phase-05-ous-users-groups/
    ├── phase-06-file-share-permissions/
    ├── phase-07-group-policy/
    ├── phase-08-windows11-client-join/
    ├── phase-09-kali-verify-scan/
    └── phase-10-blue-team-audit-harden/
```

## Lab Safety

This environment is designed strictly for educational and authorized security testing.

- All network scans target my own isolated lab.
- No unauthorized systems or third-party networks are tested.
- Lab credentials are disposable and used only for demonstration.
- Virtual machine disks and operating system ISO files are not included in the repository.

## Related Projects

- [Blue Team Handbook](https://github.com/Kashif-Mashi/Blue-Team-Handbook)
- [GitHub Profile](https://github.com/Kashif-Mashi)

---

<p align="center">
  <strong>Understand the infrastructure. Manage identities. Strengthen security.</strong>
</p>