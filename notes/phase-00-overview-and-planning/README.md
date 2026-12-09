# Phase 0 - Overview and Planning

[🏠 Back to README](../../README.md) · [Phase 01: VirtualBox Network Setup →](../phase-01-virtualbox-network/README.md)

> Before touching VirtualBox, know **what** you are building and **what your laptop can handle**. New to the concepts? Read [THEORY.md](../../THEORY.md) Part A (networking) first.

---

## 0.1 Project Goal

Build a small but complete **Windows Active Directory network** from scratch inside virtual machines, and document **every step** with notes and screenshots, so that anyone can repeat it and learn from it.

| Item | Detail |
| :--- | :--- |
| **What I am building** | A Windows domain `kashiflab.local` with a Domain Controller, a domain-joined Windows 11 client, and a Kali Linux machine for checking the lab |
| **Why** | Most companies run on Active Directory. A defender must know how it is built before they can protect it |
| **Skills practiced** | AD DS, DNS, DHCP, users and groups, file permissions, Group Policy, domain join, auditing, hardening, backup |
| **Blue-team angle** | Reading security logs, audit policy, password policy, least privilege |
| **Final result** | A working lab, one notes page per phase, screenshots for every step, and a theory guide |

### What is included and what is not

| In scope | Out of scope |
| :--- | :--- |
| One domain, one forest, one Domain Controller | Multi-site and multi-domain forests (explained in theory only) |
| Windows 11 client joined to the domain | Cloud sync with Microsoft Entra ID |
| Scanning and testing **my own isolated lab** | Anything outside my own lab network |

---

## 0.2 Host Machine (My Laptop)

All three virtual machines run on one laptop, so its limits decide the whole design.

| Item | Value |
| :--- | :--- |
| **Operating system** | Windows 11 Pro (fully updated) |
| **RAM** | 8 GB DDR4 |
| **Free disk space** | About 75 GB |
| **Virtualization software** | Oracle VirtualBox 7.2.22 |


---

## 0.3 Installation Media (ISO Files)

| ISO | Used for | Notes |
| :--- | :--- | :--- |
| **Windows Server 2019 Standard Evaluation** | The Domain Controller (DC01) | Build 17763.3650, 64-bit, en-US, about 5.26 GB. A free **180-day evaluation** edition |
| **Windows 11** | The workstation (CLIENT01) | Joins the domain |
| **Kali Linux** | The checking and scanning machine (KALI01) | Used only against my own lab network |



> 🚫 **Never upload ISO files to GitHub.** They are many gigabytes in size. The repository's `.gitignore` already blocks `*.iso`, `*.vdi` and `*.vmdk`.

---

## 0.4 Resource Plan

### RAM

My laptop's own Windows 11 needs about 3 to 4 GB. That leaves roughly 4 GB for virtual machines, so **I cannot run all three at the same time** for long.

| VM | RAM | CPUs |
| :--- | :--- | :--- |
| DC01 | 2 GB | 2 |
| CLIENT01 | 2.5 GB | 2 |
| KALI01 | 1.5 GB | 2 |

| Work being done | VMs running | Approx. RAM used by VMs |
| :--- | :--- | :--- |
| Most of the lab (phases 1 to 8) | DC01 + CLIENT01 | 4.5 GB |
| Scanning phase (phase 9) | DC01 + KALI01 | 3.5 GB |
| Auditing phase (phase 10) | DC01 + CLIENT01 | 4.5 GB |

> ⚠️ **Rule:** close the browser and heavy apps before starting VMs. During installation I gave DC01 more memory for a while (4 GB) and lowered it again afterwards.

### Disk

| VM | Disk size set | Typical real usage |
| :--- | :--- | :--- |
| DC01 | 40 GB | About 15 to 20 GB |
| CLIENT01 | 50 GB | About 20 to 25 GB |
| KALI01 | 25 GB | About 12 to 15 GB |

All disks are **dynamically allocated**: the file on my laptop starts small and only grows as the VM uses space. The sizes above add up to 115 GB, but the real total should stay near **50 to 60 GB**, which fits in 75 GB with a little room.

> ⚠️ **Watch the free space.** Each VirtualBox snapshot also uses disk. If free space on the laptop drops below about 15 GB, delete old snapshots first.


---

## 0.5 Lab Architecture

| VM | Role | Operating system | IP address |
| :--- | :--- | :--- | :--- |
| **DC01** | Domain Controller, DNS, DHCP, file server | Windows Server 2019 | `192.168.10.10` (static) |
| **CLIENT01** | Domain workstation | Windows 11 Pro | `192.168.10.20` (static, later DHCP) |
| **KALI01** | Verification and scanning (own lab only) | Kali Linux | `192.168.10.30` |

All machines connect to one **VirtualBox Internal Network** named `adlab`. A second **NAT** adapter is switched on only for updates, then turned off.

```mermaid
graph TD
    subgraph Host["Host laptop: Windows 11 Pro, 8 GB RAM, VirtualBox"]
        SW(("Internal Network<br/>adlab<br/>192.168.10.0/24"))
        DC["DC01<br/>Windows Server 2019<br/>AD DS, DNS, DHCP, File Server<br/>192.168.10.10"]
        CL["CLIENT01<br/>Windows 11 Pro<br/>192.168.10.20"]
        KL["KALI01<br/>Kali Linux<br/>192.168.10.30"]
        DC --- SW
        CL --- SW
        KL --- SW
    end
    NET["Internet"]
    DC -. "NAT adapter, only for updates" .-> NET
```

> 📘 Why an Internal Network and how the other modes differ: [THEORY.md, A6](../../THEORY.md#a6-virtualbox-network-modes).

### Naming and addressing plan

| Item | Value |
| :--- | :--- |
| Domain name | `kashiflab.local` |
| NetBIOS name | `KASHIFLAB` |
| Network | `192.168.10.0/24` (subnet mask `255.255.255.0`) |
| Static range (servers) | `192.168.10.1` to `192.168.10.99` |
| DHCP range (clients) | `192.168.10.100` to `192.168.10.200` |
| DNS server | `192.168.10.10` (the Domain Controller) |

---

## 0.6 Roadmap: The Phases

```mermaid
flowchart LR
    P0["Phase 0<br/>Plan"] --> P1["Phase 1<br/>VirtualBox network"]
    P1 --> P2["Phase 2<br/>DC01 VM"]
    P2 --> P3["Phase 3<br/>AD DS and domain"]
    P3 --> P4["Phase 4<br/>DNS and DHCP"]
    P4 --> P5["Phase 5<br/>OUs, users, groups"]
    P5 --> P6["Phase 6<br/>File share"]
    P6 --> P7["Phase 7<br/>Group Policy"]
    P7 --> P8["Phase 8<br/>Windows 11 client"]
    P8 --> P9["Phase 9<br/>Kali checks"]
    P9 --> P10["Phase 10<br/>Audit and harden"]
    P10 --> P11["Phase 11<br/>Backup"]
```

| Phase | What happens | How I know it worked |
| :-: | :--- | :--- |
| 0 | Plan the lab and check resources | This page is complete |
| 1 | Create the private `adlab` network in VirtualBox | Adapter 1 shows Internal Network `adlab` |
| 2 | Create DC01, install Windows Server 2019, set name and IP | `hostname` shows `DC01`, IP is `192.168.10.10` |
| 3 | Install AD DS and create the domain | `Get-ADDomain` shows `kashiflab.local` |
| 4 | Configure DNS and DHCP | `nslookup` works, scope exists |
| 5 | Create OUs, users and groups | Users appear in the correct OUs |
| 6 | Create a shared folder with permissions | A user can open the share, another cannot |
| 7 | Apply Group Policy | `gpresult` shows the GPOs applied |
| 8 | Install the Windows 11 client and join the domain | A domain user logs in on CLIENT01 |
| 9 | Use Kali to test connectivity and scan my own DC | An `nmap` scan lists the expected AD ports |
| 10 | Turn on auditing and harden the lab | Event IDs 4624, 4625 and 4740 appear in the log |
| 11 | Back up and take snapshots | A System State backup and snapshots exist |

---

## 0.7 How I Document This Project

| Rule | Why |
| :--- | :--- |
| **One notes page per phase** at `notes/phase-XX-name/README.md` | Easy to follow in order |
| **One screenshot folder per phase** at `screenshots/phase-XX-name/` with the same name | Each phase only holds its own images |
| **Details first, then the screenshot** | The reader knows what to look for |
| **Record mistakes and fixes** | Real problems and their fixes show real understanding |
| **Commit after every phase** | The history shows how the project grew |
| **VirtualBox snapshot after every phase** | Easy to go back if something breaks |

Commit routine:

```powershell
git add .
git commit -m "Phase N: short description"
git push
```

---

## 0.8 Safety and Ethics Rules

* The lab runs on an **isolated internal network**. It never touches my home network.
* Scanning and testing are done **only against my own lab machines**, never against any other network.
* Passwords in the notes are **throwaway lab passwords**. No real password, email address or personal data goes into screenshots.
* The ISOs are evaluation editions from Microsoft, used for learning.

---

## 0.9 Risks and How I Plan for Them

| Risk | What could happen | Plan |
| :--- | :--- | :--- |
| **Low RAM (8 GB)** | VMs freeze or Setup looks stuck | Run only two VMs at once, close other apps, give extra RAM temporarily during install |
| **Low disk (75 GB)** | Laptop runs out of space | Dynamic disks, few snapshots, keep at least 15 GB free |
| **Slow virtualization** | Very slow VMs if Windows' own hypervisor features are on | Check the VirtualBox status icon and turn off Hyper-V features only if needed |
| **A mistake breaks the domain** | Hours lost | A snapshot after each phase |
| **Time** | The lab is not finished | Work in small phases, finish one before starting the next |

---

## 0.10 What Counts as Finished

The project is complete when:

1. All 11 phases have a notes page and a screenshot folder.
2. A domain user can log in to the Windows 11 client and receive Group Policy settings.
3. The audit log shows login events that I created on purpose.
4. The repository README tracker shows every phase as ✅.

---

[🏠 Back to README](../../README.md) · [Phase 01: VirtualBox Network Setup →](../phase-01-virtualbox-network/README.md)S