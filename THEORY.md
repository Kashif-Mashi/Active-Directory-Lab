# Active Directory - Complete Theory Guide

> **How to read this guide:** Start with **Part A** (networking basics you need before AD), then **Part B** (Active Directory itself), then **Part C** (hardening, troubleshooting, conflicts and self-test questions).

## Table of Contents

### Part A - Networking Foundations
* [A1. The Client-Server Model](#a1-the-client-server-model)
* [A2. IP Addressing Basics](#a2-ip-addressing-basics)
* [A3. Public vs Private IPs, Internal vs External Networks](#a3-public-vs-private-ips-internal-vs-external-networks)
* [A4. NAT and PAT](#a4-nat-and-pat)
* [A5. Network Devices and Protocols](#a5-network-devices-and-protocols)
* [A6. VirtualBox Network Modes](#a6-virtualbox-network-modes)
* [A7. Our Lab Network Design](#a7-our-lab-network-design)

### Part B - Active Directory
1. [Introduction to Active Directory](#1-introduction-to-active-directory)
2. [History and Evolution of Active Directory](#2-history-and-evolution-of-active-directory)
3. [Active Directory Architecture](#3-active-directory-architecture)
4. [Organizational Units, Users, and Groups](#4-organizational-units-users-and-groups)
5. [Physical and Logical Structure of Active Directory](#5-physical-and-logical-structure-of-active-directory)
6. [DNS in Active Directory](#6-dns-in-active-directory)
7. [DHCP and Active Directory](#7-dhcp-and-active-directory)
8. [Authentication and Authorization](#8-authentication-and-authorization)
9. [Group Policy](#9-group-policy)
10. [File Sharing and Permissions](#10-file-sharing-and-permissions)
11. [Active Directory Replication](#11-active-directory-replication)
12. [Global Catalog](#12-global-catalog)
13. [FSMO Roles](#13-fsmo-roles)
14. [Active Directory Trust Relationships](#14-active-directory-trust-relationships)
15. [SYSVOL and NETLOGON](#15-sysvol-and-netlogon)
16. [Active Directory Security](#16-active-directory-security)
17. [Common Active Directory Attacks and Threats](#17-common-active-directory-attacks-and-threats)
18. [Active Directory Auditing and Event IDs](#18-active-directory-auditing-and-event-ids)
19. [Active Directory Backup and Recovery](#19-active-directory-backup-and-recovery)
20. [Advanced Active Directory Concepts](#20-advanced-active-directory-concepts)
21. [Important Active Directory Ports](#21-important-active-directory-ports)
22. [Active Directory Troubleshooting Concepts](#22-active-directory-troubleshooting-concepts)
23. [Responsibilities of an Active Directory Administrator](#23-responsibilities-of-an-active-directory-administrator)
24. [Important Comparisons](#24-important-comparisons)

### Part C - Hardening, Troubleshooting and Practice
25. [Hardening Checklist](#25-hardening-checklist)
26. [Troubleshooting Method and Commands](#26-troubleshooting-method-and-commands)
27. [Common Conflicts and How to Resolve Them](#27-common-conflicts-and-how-to-resolve-them)
28. [Self-Test Questions](#28-self-test-questions)
29. [Official Learning References](#29-official-learning-references)

---

# PART A - NETWORKING FOUNDATIONS (Read This First)

> **Why this part exists:** Active Directory is a *network* service. Every login, every Group Policy download and every file share travels over a network. If you understand the networking ideas below first, the Active Directory chapters will feel much easier. Most "Active Directory problems" in real life turn out to be network or DNS problems.

---

## A1. The Client-Server Model

### A1.1 What Is It?
The **client-server model** is the basic way almost all networks work. One computer **asks** for something (the **client**), and another computer **provides** it (the **server**).

| Term | Meaning | Examples |
| :--- | :--- | :--- |
| **Client** | A device that *requests* a service | Your Windows 11 laptop, your phone, a web browser |
| **Server** | A computer (or program) that *provides* a service | Domain Controller, web server, file server, DNS server |
| **Service** | The job being offered | Login, name lookup, file storage, web pages |
| **Request** | The question or order the client sends | "Please log me in", "What is the IP of dc01?" |
| **Response** | The answer the server sends back | "Login OK", "It is 192.168.10.10" |

> **Restaurant analogy:** The *client* is the customer. The *server* is the kitchen. The *network* is the waiter who carries orders to the kitchen and food back to the table. The customer does not need to know how the kitchen works, only how to place an order.

```mermaid
sequenceDiagram
    participant C as Client (Windows 11 PC)
    participant S as Server (Domain Controller)

    C->>S: 1. Request: "Please log me in as ali.khan"
    Note over S: Server checks the password in its database
    S-->>C: 2. Response: "Login successful, here is your ticket"
    C->>S: 3. Request: "Give me my Group Policy settings"
    S-->>C: 4. Response: "Here are the settings"
```

### A1.2 One Server, Many Roles
A "server" is just a computer running **server software**. One physical or virtual machine can hold many roles at the same time.

| Server Role | What It Does | Used in Our Lab? |
| :--- | :--- | :--- |
| **Domain Controller (AD DS)** | Stores accounts and checks logins | Yes (DC01) |
| **DNS Server** | Turns names into IP addresses | Yes (on DC01) |
| **DHCP Server** | Hands out IP addresses automatically | Yes (on DC01) |
| **File Server** | Stores shared folders | Yes (on DC01) |
| **Web Server** | Serves websites | No |
| **Mail Server** | Sends and receives email | No |

In a big company each role usually has its own server. In a small lab, one server can do everything.

### A1.3 Client-Server vs Peer-to-Peer

| Feature | Peer-to-Peer (Workgroup) | Client-Server (Domain) |
| :--- | :--- | :--- |
| **Who is in charge?** | Nobody. Every computer is equal | A central server controls access |
| **User accounts** | Created on every computer separately | Created once on the server |
| **Security** | Weak and hard to manage | Strong and centralized |
| **Best for** | Home, fewer than 10 computers | Companies, schools, labs |
| **Cost** | Cheap (no server needed) | Needs a server and some skill |

> **Key idea for AD:** Active Directory *is* the client-server model for logins. Your PC (client) asks the Domain Controller (server): "Is this person allowed in?"

### A1.4 Ports: How One Server Offers Many Services
A server has **one IP address** but offers **many services**. How does it keep them apart? With **port numbers**.

> **Apartment analogy:** The IP address is the *building address*. The port number is the *apartment number*. Mail for the web server goes to apartment 80, mail for DNS goes to apartment 53.

A client connection is written as `IP:Port`, for example `192.168.10.10:389` (the LDAP service on the Domain Controller). The full list of important AD ports is in [Section 21](#21-important-active-directory-ports).

---

## A2. IP Addressing Basics

### A2.1 What Is an IP Address?
An **IP address** is a number that identifies a device on a network, like a house address identifies a house. In **IPv4** it is written as four numbers (called **octets**) separated by dots. Each octet is between 0 and 255.

```text
192 . 168 . 10 . 10
 ^     ^     ^    ^
octet octet octet octet   (each octet = 8 bits, total = 32 bits)
```

### A2.2 Subnet Mask and CIDR
An IP address has two parts: the **network part** (which street) and the **host part** (which house). The **subnet mask** tells us where the split is.

| Subnet Mask | CIDR | Network Part | Host Part | Usable Hosts |
| :--- | :--- | :--- | :--- | :--- |
| `255.0.0.0` | `/8` | First octet | Last 3 octets | 16,777,214 |
| `255.255.0.0` | `/16` | First 2 octets | Last 2 octets | 65,534 |
| `255.255.255.0` | `/24` | First 3 octets | Last octet | **254** (used in our lab) |
| `255.255.255.252` | `/30` | First 30 bits | Last 2 bits | 2 |

**Example:** `192.168.10.10/24`
* Network: `192.168.10.0`
* Devices can use: `192.168.10.1` to `192.168.10.254`
* Broadcast address (shout to everyone): `192.168.10.255`

> **Easy rule:** Two devices can talk directly **only if they are in the same network** (same network part). To talk to a different network they need a **router** (the default gateway).

### A2.3 The Four Settings Every Device Needs

| Setting | What It Does | Our Lab Example |
| :--- | :--- | :--- |
| **IP Address** | Who am I? | `192.168.10.20` |
| **Subnet Mask** | Which devices are in my network? | `255.255.255.0` |
| **Default Gateway** | Where do I send traffic for other networks? | Not needed in an isolated lab |
| **DNS Server** | Who translates names to IPs? | `192.168.10.10` (the DC) |

### A2.4 IP Address vs MAC Address

| Feature | IP Address | MAC Address |
| :--- | :--- | :--- |
| **Looks like** | `192.168.10.20` | `08:00:27:AB:12:CD` |
| **Assigned by** | Admin or DHCP server | Manufacturer (built into the network card) |
| **Can change?** | Yes | Normally no |
| **Works across** | The whole network and internet | Only inside the local network |
| **Analogy** | Postal address (can move house) | Fingerprint (stays with you) |

DHCP reservations use the **MAC address** to always give the same IP to the same device.

---

## A3. Public vs Private IPs, Internal vs External Networks

### A3.1 Public IP Addresses
A **public IP** is unique on the **whole internet**. Your Internet Service Provider (ISP) gives it to you. Websites, email servers and anything reachable from the internet use public IPs.

### A3.2 Private IP Addresses
A **private IP** is used **inside** homes, offices and labs. The same private addresses are reused by millions of networks around the world, so they are **not reachable directly from the internet**. The private ranges are defined by **RFC 1918**.

| Range | CIDR | Typical Use |
| :--- | :--- | :--- |
| `10.0.0.0` - `10.255.255.255` | `10.0.0.0/8` | Large companies |
| `172.16.0.0` - `172.31.255.255` | `172.16.0.0/12` | Medium networks |
| `192.168.0.0` - `192.168.255.255` | `192.168.0.0/16` | Homes, small offices, **our lab** |

### A3.3 Special Addresses You Will See

| Address | Name | Meaning |
| :--- | :--- | :--- |
| `127.0.0.1` | **Loopback / localhost** | "This computer itself". Used for testing |
| `169.254.x.x` | **APIPA** | The PC could not reach a DHCP server and gave itself an address. **A warning sign** |
| `0.0.0.0` | Unspecified | "Any address" or "no address yet" |
| `255.255.255.255` | Broadcast | "Everyone on my network" (DHCP Discover uses this) |

### A3.4 Public vs Private Summary

| Feature | Public IP | Private IP |
| :--- | :--- | :--- |
| **Unique worldwide?** | Yes | No (reused everywhere) |
| **Reachable from the internet?** | Yes | No |
| **Who gives it?** | ISP | You (admin) or your DHCP server |
| **Cost** | Usually paid | Free |
| **Example** | `103.45.12.9` | `192.168.10.20` |

### A3.5 Internal vs External Networks

| Feature | Internal Network (LAN) | External Network (WAN / Internet) |
| :--- | :--- | :--- |
| **What it is** | Your own trusted network | Everything outside your control |
| **Addresses** | Private | Public |
| **Who controls it?** | You | ISPs and the world |
| **Trust level** | Higher (but never 100%) | Untrusted |
| **Example** | Office or lab `192.168.10.0/24` | A website on the internet |

A **firewall** sits at the border between the two and decides what traffic may pass.

```mermaid
graph LR
    Internet["Internet<br/>(External, Public IPs)"]
    FW["Firewall / Router<br/>(Border)"]
    LAN["Internal Network<br/>192.168.10.0/24"]
    DC["DC01<br/>192.168.10.10"]
    PC["CLIENT01<br/>192.168.10.20"]

    Internet <--> FW
    FW <--> LAN
    LAN --- DC
    LAN --- PC
```

> **Security idea for blue team:** The internal network is *more* trusted, not *fully* trusted. Attackers who get one inside machine (for example through phishing) are suddenly "inside". That is why we use hardening, least privilege and auditing even on internal networks.

### A3.6 DMZ (Quick Mention)
A **DMZ (Demilitarized Zone)** is a small separate network between the internet and your internal network. Public-facing servers (web, mail) live there. If one is hacked, the attacker still does **not** have direct access to the internal network where the Domain Controllers live. **Domain Controllers should never be placed in a DMZ or exposed to the internet.**

---

## A4. NAT and PAT

### A4.1 The Problem
Private IPs cannot travel on the internet. But your phone and laptop at home both have private IPs and both can open websites. How? A device at the border (your home router) **translates** the addresses. This is called **NAT**.

### A4.2 NAT (Network Address Translation)
**NAT** replaces the **private source IP** of outgoing traffic with a **public IP**, and does the reverse for replies.

| Type | How It Works | Where Used |
| :--- | :--- | :--- |
| **Static NAT** | One private IP is *permanently* mapped to one public IP | A public web server inside a company |
| **Dynamic NAT** | Private IPs borrow addresses from a *pool* of public IPs | Rare today |
| **PAT (NAT Overload)** | **Many** private IPs share **one** public IP, separated by **port numbers** | **Almost every home and office router** |

### A4.3 PAT (Port Address Translation) Step by Step
PAT is the most common type. The router keeps a **translation table** to remember who asked for what.

**Example:** Laptop and phone both open a website through the same home router (public IP `103.45.12.9`).

| Inside Device (Private) | Router Translates To (Public) | Table Entry |
| :--- | :--- | :--- |
| Laptop `192.168.1.5:50001` | `103.45.12.9:60001` | 60001 belongs to the laptop |
| Phone `192.168.1.6:50002` | `103.45.12.9:60002` | 60002 belongs to the phone |

```mermaid
sequenceDiagram
    participant L as Laptop 192.168.1.5
    participant R as Router (PAT) 103.45.12.9
    participant W as Website

    L->>R: Request from 192.168.1.5 port 50001
    Note over R: Writes in table: port 60001 = Laptop
    R->>W: Request from 103.45.12.9 port 60001
    W-->>R: Reply to 103.45.12.9 port 60001
    Note over R: Looks up table: 60001 = Laptop
    R-->>L: Reply forwarded to 192.168.1.5 port 50001
```

### A4.4 NAT vs PAT

| Feature | NAT (Basic) | PAT |
| :--- | :--- | :--- |
| **Mapping** | Private IP to public IP (one-to-one or pool) | Many private IPs to **one** public IP |
| **Uses port numbers?** | No | **Yes** |
| **Public IPs needed** | One per device (or a pool) | Just one |
| **Common in** | Special cases | Home and office routers |

### A4.5 Why NAT Matters for Security
* Outside computers **cannot start a connection** to a private device behind PAT unless you create a rule (port forwarding). This gives some natural protection.
* NAT is **not a firewall**. Do not rely on it alone.

---

## A5. Network Devices and Protocols

### A5.1 Common Network Devices

| Device | Job | Works With | Analogy |
| :--- | :--- | :--- | :--- |
| **Switch** | Connects devices **inside** one network | MAC addresses | Office hallway connecting rooms |
| **Router** | Connects **different networks** and chooses the path | IP addresses | The city road junction |
| **Firewall** | Allows or blocks traffic by rules | IPs, ports, apps | Security guard at the gate |
| **Gateway** | The exit door from your network to others | Usually the router's IP | The building's main door |
| **Access Point** | Gives Wi-Fi to devices | Wireless | A wireless hallway |

### A5.2 TCP vs UDP
Data travels using one of two main rules.

| Feature | TCP | UDP |
| :--- | :--- | :--- |
| **Full name** | Transmission Control Protocol | User Datagram Protocol |
| **Connection** | Sets up a connection first (3-way handshake) | No setup, just sends |
| **Reliable?** | Yes, resends lost data | No guarantee |
| **Speed** | Slower | Faster |
| **Analogy** | Registered mail with a signature | Dropping a postcard in the mailbox |
| **Used by** | Web, file sharing (SMB), LDAP, RDP | DNS queries, DHCP, time sync, some Kerberos |

**TCP 3-way handshake:** `SYN` (client says "hello") then `SYN-ACK` (server says "hello, I hear you") then `ACK` (client says "great, let's talk").

### A5.3 How a Request Travels (Putting It Together)
When you type `\\dc01\Company` on CLIENT01:

1. Your PC asks **DNS**: "What is the IP of `dc01`?" (UDP 53)
2. DNS answers: `192.168.10.10`.
3. Your PC checks: "Is `192.168.10.10` in my network?" Yes (same `/24`), so it sends the data directly through the **switch**.
4. A **TCP connection** is opened to port **445** (SMB).
5. The server checks **permissions** and returns the file list.

> If any of these steps fails, you can find the broken step by testing them one at a time. This is exactly the troubleshooting method used in [Section 26](#26-troubleshooting-method-and-commands).

---

## A6. VirtualBox Network Modes

Our lab runs in **VirtualBox**, which can connect virtual machines to the network in different ways. Choosing the right mode is important.

### A6.1 The Modes Explained

| Mode | VMs Reach Internet | VMs Reach Each Other | Host Reaches VM | Real LAN Sees VM | Best Use |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **NAT** | Yes | **No** | No (needs port forwarding) | No | One VM that only needs internet |
| **NAT Network** | Yes | Yes | No (needs port forwarding) | No | Several VMs plus internet |
| **Bridged** | Yes | Yes | Yes | **Yes** (like a real PC) | VM must appear on your real network |
| **Internal Network** | **No** | **Yes** | **No** | No | **Fully isolated lab (our choice)** |
| **Host-only** | No | Yes | Yes | No | Lab that the host can also reach |

**Default addresses to remember:**
* NAT: VM usually gets `10.0.2.15` with gateway `10.0.2.2` (VirtualBox built-in DHCP).
* Host-only: usually the `192.168.56.0/24` range.
* Internal Network: **no DHCP unless you provide it** (our DC01 will be the DHCP server).

```mermaid
graph TD
    subgraph Host["Host: Windows 11 Pro (8 GB RAM)"]
        subgraph VB["VirtualBox"]
            DC["DC01<br/>192.168.10.10"]
            CL["CLIENT01<br/>192.168.10.20"]
            KL["KALI01<br/>192.168.10.30"]
            SW(("Internal Network<br/>adlab"))
            DC --- SW
            CL --- SW
            KL --- SW
        end
    end
    Internet["Internet"]
    DC -. "optional NAT adapter<br/>only for updates" .-> Internet
```

### A6.2 Why We Chose "Internal Network"
1. **Safety:** A Domain Controller must not hand out DHCP addresses or answer DNS on your *home* network by accident.
2. **Isolation:** Practicing scans and attacks-in-lab can never touch real devices.
3. **Realism:** The VMs talk to each other exactly like a small company LAN.
4. **Simplicity:** No conflicts with your home router.

For updates, we **temporarily** add a second adapter in **NAT mode** and turn it off after.

> **Common mistake:** Putting one VM on *Internal Network* and another on *NAT*. They are on different networks and cannot see each other. All lab VMs must use the same internal network name (`adlab`).

---

## A7. Our Lab Network Design

### A7.1 The Plan

| Item | Value |
| :--- | :--- |
| **Domain name** | `kashiflab.local` |
| **Network** | `192.168.10.0/24` |
| **Subnet mask** | `255.255.255.0` |
| **DHCP range** | `192.168.10.100` - `192.168.10.200` |
| **Static range (servers)** | `192.168.10.1` - `192.168.10.99` |

| Machine | Role | IP Address | DNS Server |
| :--- | :--- | :--- | :--- |
| **DC01** | Domain Controller, DNS, DHCP, File Server | `192.168.10.10` (static) | `127.0.0.1` (itself) |
| **CLIENT01** | Windows 11 workstation | `192.168.10.20` (static, later DHCP) | `192.168.10.10` |
| **KALI01** | Verification and scanning (own lab only) | `192.168.10.30` | `192.168.10.10` |

### A7.2 Why Servers Get Static IPs
* Everything else points to the DC by IP (especially **DNS**). If its address changed, logins would break.
* Static addresses are kept **outside** the DHCP range, so DHCP never hands the same address to someone else.

### A7.3 Prerequisites Checklist Before Installing AD
Before you promote a server to a Domain Controller, confirm all of these:

| Check | Why | How to Check |
| :--- | :--- | :--- |
| Computer has a **meaningful name** | Renaming after promotion is painful | `hostname` |
| **Static IP** is set | DNS and clients depend on it | `ipconfig /all` |
| **DNS points to itself** | The DC will host DNS | `ipconfig /all` |
| **Time and time zone** are correct | Kerberos needs accurate time | `w32tm /query /status` |
| **Strong Administrator password** | Becomes the first domain admin | Set during install |
| **Enough disk space** | AD database and logs grow | File Explorer |

> You now have all the networking knowledge needed. Continue to **Part B: Active Directory** below.

---

# PART B - ACTIVE DIRECTORY


## 1. Introduction to Active Directory

### 1.1 What Is Active Directory?
**Active Directory (AD)** is a proprietary directory service developed by Microsoft for Windows domain networks. It acts as the central nervous system of an enterprise Windows environment, providing centralized management of users, computers, security groups, network resources, security policies, and authentication mechanisms. 

Without Active Directory, an IT administrator managing 500 computers would have to walk up to each individual machine to create user accounts, reset passwords, install software, and enforce security rules. With Active Directory, these tasks are performed once from a centralized console, and the changes automatically apply across the entire network.

### 1.2 What Is a Directory Service?
A **directory service** is a specialized software system and database designed to store, organize, and provide fast read/search access to information about network resources. Unlike a traditional relational database (which is optimized for high-volume transactions and frequent writes), a directory service is heavily optimized for **frequent reads and lookups**—such as verifying a user's password or finding a network printer.

Examples of information stored in an Active Directory database include:
* **User accounts:** Identities representing human employees or service operators.
* **Computer accounts:** Identities representing workstations, laptops, and member servers joined to the network.
* **Groups:** Collections of users or computers used to simplify permission assignment and email distribution.
* **Printers:** Published network print queues that users can easily search for and connect to.
* **Shared folders:** Network file shares indexed so users can locate company data.
* **Organizational Units (OUs):** Logical containers used to mirror a company's structure (e.g., HR, Finance, IT).
* **Security-related information:** Password hashes, security identifiers, access control lists, and digital certificates.

### 1.3 Why Is Active Directory Used?
Organizations rely on Active Directory to achieve operational efficiency, scalability, and strict security governance:
* **Centralized Identity Management:** Maintain a single username and password per employee across all company computers and integrated applications (Single Sign-On).
* **Network-Wide Authentication:** Verify the identity of every user and device attempting to connect to the corporate network.
* **Granular Access Control:** Determine exactly who can read, modify, or delete specific files, folders, and applications.
* **Uniform Security Policy Enforcement:** Push standardized security baselines (such as screen lock timers, firewall rules, and USB restrictions) to thousands of machines simultaneously.
* **Password and Account Governance:** Enforce enterprise-wide password complexity rules, expiration schedules, and automatic account lockouts against brute-force attacks.
* **Logical Resource Organization:** Structure IT assets cleanly by department, geographic location, or function.
* **Resource Sharing Management:** Streamline permissions for shared network drives and enterprise printers.
* **Security Auditing and Compliance:** Generate centralized logs tracking who logged in, when they logged in, and what administrative changes were made.

### 1.4 Workgroup vs Domain
Before joining an Active Directory domain, Windows computers operate in a **Workgroup** model. Understanding the difference between these two architectures illustrates why Active Directory is essential for growing businesses.

| Feature | Workgroup | Domain |
| :--- | :--- | :--- |
| **Management** | Decentralized (peer-to-peer; each PC manages itself). | Centralized (managed from Domain Controllers). |
| **User Accounts** | Local accounts stored individually on each computer's local SAM database. | Domain accounts stored centrally in the Active Directory database. |
| **Authentication** | Handled locally by the specific computer the user is sitting at. | Handled centrally by dedicated servers called Domain Controllers. |
| **Policies** | Configured manually on each machine via Local Group Policy. | Centrally deployed and enforced across all machines via Group Policy Objects (GPOs). |
| **Scalability** | Practical only for small networks (typically fewer than 10–20 computers). | Built to scale seamlessly to tens of thousands of users and devices. |
| **Administration** | Manual, repetitive, and prone to configuration drift. | Automated, standardized, and centrally audited. |

> **Practical Example:** In a **Workgroup**, if an employee named Sara needs to use 5 different office computers, an administrator must create 5 separate local accounts for Sara—one on each PC. If Sara forgets her password, it must be reset 5 times. In a **Domain**, the administrator creates Sara's account *once* in Active Directory, allowing her to log into any of the 5 computers (or 5,000 computers) using the exact same credentials.

---

## 2. History and Evolution of Active Directory

Active Directory was officially introduced with **Windows 2000 Server**, replacing the legacy Windows NT 4.0 domain model. The NT 4.0 architecture suffered from flat namespaces, strict database size limits, and a rigid Primary Domain Controller (PDC) / Backup Domain Controller (BDC) model where only one server could accept changes. Active Directory solved these limitations by introducing a hierarchical, multi-master, standards-based (DNS and LDAP) directory infrastructure.

### Key Milestones in Windows Server
* **Windows 2000 Server:** Introduced Active Directory Domain Services (AD DS), multi-master replication, Group Policy, Kerberos authentication, and deep DNS integration.
* **Windows Server 2003:** Enhanced replication efficiency (Linked Value Replication for large groups), introduced domain rename capabilities, and improved administrative tools.
* **Windows Server 2008:** Introduced **Read-Only Domain Controllers (RODCs)** for insecure branch offices, Fine-Grained Password Policies, and restartable AD DS services.
* **Windows Server 2008 R2:** Introduced the **Active Directory Recycle Bin** (allowing recovery of deleted objects without taking a Domain Controller offline) and Managed Service Accounts (MSAs).
* **Windows Server 2012:** Revolutionized virtualization safety with **VM-Generation ID** (preventing USN rollback issues when cloning/snapshotting virtual DCs), introduced Group Managed Service Accounts (gMSAs), and simplified DC promotion.
* **Windows Server 2016:** Focused heavily on Zero Trust and identity security, introducing Privileged Access Management (PAM), time-limited group memberships, and stronger Kerberos encryption defaults.
* **Windows Server 2019:** Improved hybrid cloud integration with Microsoft Azure AD (now Microsoft Entra ID) and deprecated legacy File Replication Service (FRS) in favor of DFSR.
* **Windows Server 2022:** Added hardened TLS 1.3 support, AES-256 Kerberos encryption enhancements, and improved protection against credential theft.
* **Windows Server 2025:** Continued modernization of the on-premises directory platform with enhanced security defaults, larger database page sizes (32k database page support for massive scale), and improved Kerberos/LDAP security controls.

### Evolution from Directory Management to Core Identity Infrastructure
Originally, Active Directory was viewed primarily as a **local network management tool**—a convenient way to organize printers, shared folders, and desktop settings inside a corporate office building. 

Over the past two decades, as organizations adopted enterprise applications, remote work, and cloud computing, Active Directory evolved into the **foundational Identity Provider (IdP)** for the entire enterprise. Today, third-party Linux servers, firewalls, VPNs, Wi-Fi networks, HR software, and cloud platforms (via synchronization tools like Microsoft Entra Connect) all rely on Active Directory as the single source of truth to verify who a person is and what they are authorized to access.

---

## 3. Active Directory Architecture

Active Directory is built upon a modular hierarchy of logical components. Understanding how these pieces fit together is essential for mastering Windows administration.

```mermaid
graph TD
    Forest["Forest: kashiflab.local<br/>(Primary Security Boundary & Shared Schema)"]
    
    Tree1["Tree 1: kashiflab.local<br/>(Contiguous DNS Namespace)"]
    Tree2["Tree 2: subsidiary.org<br/>(Disjoint DNS Namespace)"]
    
    RootDom1["Root Domain: kashiflab.local"]
    ChildDom1["Child Domain: sales.kashiflab.local"]
    ChildDom2["Child Domain: hr.kashiflab.local"]
    
    RootDom2["Root Domain: subsidiary.org"]
    
    OU1["OU: IT Department"]
    OU2["OU: Finance"]
    
    Obj1["Objects: Users, Computers, Groups"]

    Forest --> Tree1
    Forest --> Tree2
    Tree1 --> RootDom1
    RootDom1 --> ChildDom1
    RootDom1 --> ChildDom2
    Tree2 --> RootDom2
    RootDom1 --> OU1
    RootDom1 --> OU2
    OU1 --> Obj1
```

### 3.1 Active Directory Domain Services (AD DS)
**Active Directory Domain Services (AD DS)** is the core server role in Windows Server that actually provides the directory functionality. (While Microsoft uses the umbrella term "Active Directory" to describe a family of identity technologies—including AD CS, AD FS, and AD LDS—AD DS is the foundational service people refer to when they say "Active Directory.")

Its core responsibilities include:
* Storing and maintaining all directory objects and their attributes.
* Authenticating domain users and computers during logon.
* Authorizing access to resources via security groups and access control lists.
* Managing computer accounts and secure channels.
* Supporting Group Policy delivery and enforcement.
* Providing fast LDAP directory searches for users and applications.
* Replicating directory changes across all Domain Controllers.

### 3.2 Domain
A **Domain** is a logical administrative, policy, and replication boundary within Active Directory. It is a collection of network objects—such as users, computers, and groups—that share a common directory database and security policies. Domains are identified using standard DNS naming conventions.
* **Example:** `kashiflab.local`

### 3.3 Domain Controller (DC)
A **Domain Controller (DC)** is a Windows Server machine that has the AD DS role installed and promoted. Every Domain Controller holds a writable (except for RODCs) copy of the Active Directory database for its domain.

Its responsibilities include:
* Authenticating users and validating passwords/tickets.
* Maintaining an up-to-date copy of the Active Directory database (`NTDS.dit`).
* Processing LDAP search queries and directory modification requests.
* Replicating changes to and from partner Domain Controllers.
* Hosting the `SYSVOL` and `NETLOGON` shares to support Group Policy processing.

### 3.4 Forest
A **Forest** is the highest-level logical container in an Active Directory environment. A forest can contain a single domain or multiple interconnected domains. All domains within a single forest automatically share:
* **A common Schema:** Every domain uses the exact same blueprint of object types and attributes.
* **A common Configuration partition:** Forest-wide topology, site, and service settings are shared.
* **A Global Catalog:** A unified search index covering all domains in the forest.
* **Automatic Two-Way Transitive Trusts:** Users in one domain can be granted access to resources in any other domain in the forest without manual trust setup.

> **Security Boundary Concept:** Microsoft defines the **Forest**—not the individual domain—as the true **security boundary** of Active Directory. Because domains in a forest share a common configuration and high-level administrators (like Enterprise Admins and Schema Admins), a compromise of one domain can potentially be escalated to compromise other domains within the same forest.

### 3.5 Tree
A **Tree** is a hierarchical collection of one or more domains within a forest that share a **contiguous DNS namespace**. When a child domain is added beneath a parent domain, its DNS name appends to the parent's name. A forest can contain multiple trees with completely different DNS root names (disjoint namespaces).

* **Example of a Tree:**
  * `company.local` *(Tree Root Domain)*
  * `sales.company.local` *(Child Domain)*
  * `hr.company.local` *(Child Domain)*

### 3.6 Active Directory Objects
An **Object** is the fundamental unit of data stored in Active Directory. Every object represents a distinct physical or logical network entity.
* **Examples:** User accounts, Computer accounts, Security Groups, Distribution Groups, Network Printers, Organizational Units (OUs), and Shared Folders.

### 3.7 Attributes
**Attributes** are the individual fields or properties that store data describing an Active Directory object. Every object class has mandatory attributes (which must be populated for the object to exist) and optional attributes.

For a **User Object**, common attributes include:
* `sAMAccountName` (Pre-Windows 2000 logon username, e.g., `kashif`)
* `displayName` (Full name shown in address books, e.g., `Kashif Khan`)
* `mail` (Email address, e.g., `kashif@kashiflab.local`)
* `telephoneNumber` (Office phone number)
* `department` (e.g., `Information Technology`)
* `userPrincipalName` (UPN, modern email-style login name, e.g., `kashif@kashiflab.local`)
* `objectSid` (Security Identifier used by Windows for permissions)

### 3.8 Schema
The **Active Directory Schema** is the formal rulebook or blueprint that defines every type of object (known as **Classes**, such as `user`, `computer`, or `group`) that can be created in the directory, as well as the specific **Attributes** (such as `givenName` or `department`) that can be attached to those classes. 

There is only **one Schema per forest**, ensuring that every Domain Controller understands data in the exact same way. Applications like Microsoft Exchange extend the schema by adding new attributes (like mailbox sizes) to existing user objects.

### 3.9 Active Directory Naming Contexts
To prevent unnecessary network traffic, Active Directory divides its database into distinct logical partitions called **Naming Contexts (NCs)**. Different partitions replicate to different sets of Domain Controllers:

1. **Domain Naming Context (Domain Partition):** Stores all domain-specific objects (users, computers, groups, OUs) for a single domain. It replicates **only** to Domain Controllers within that specific domain.
2. **Configuration Naming Context:** Stores forest-wide structural metadata, such as the list of all domains, sites, subnets, and replication topologies. It replicates to **every Domain Controller in the entire forest**.
3. **Schema Naming Context:** Stores all class and attribute definitions for the forest. It replicates to **every Domain Controller in the entire forest**.
4. **Application Partitions:** Specialized partitions used by applications (most notably Active Directory-Integrated DNS) to store dynamic data that needs to replicate only to specific Domain Controllers (such as DCs running the DNS role) rather than the whole forest.

---

## 4. Organizational Units, Users, and Groups

### 4.1 Organizational Unit (OU)
An **Organizational Unit (OU)** is a specialized container object within a domain used to logically group and organize users, computers, groups, and even other OUs (nested OUs). Unlike standard default containers (such as the built-in `Users` or `Computers` folders), OUs are specifically designed for administrative management.

Administrators use OUs for three primary purposes:
1. **Logical Organization:** Mirroring the company's departmental, functional, or geographic hierarchy.
2. **Delegation of Control:** Granting junior IT staff (like a Helpdesk technician) limited administrative rights—such as resetting passwords—exclusively over the users inside a specific OU, without giving them full Domain Admin rights.
3. **Group Policy Application:** Linking Group Policy Objects (GPOs) to an OU so specific settings apply only to the users or computers inside that container.

**Practical Example of an OU Hierarchy:**
```text
kashiflab.local (Domain)
│
├── IT
│   ├── Users
│   └── Computers
│
├── HR
│   ├── Users
│   └── Computers
│
└── Finance
    ├── Users
    └── Computers
```

### 4.2 User Accounts
A **User Account** is a security principal representing an individual human employee, contractor, or automated service that needs to authenticate to the network and access resources.

Key properties associated with a user account include:
* **Username (`sAMAccountName`):** The traditional short logon name (e.g., `KASHIFLAB\jsmith`).
* **User Principal Name (`UPN`):** An Internet-style logon name formatted like an email address (`jsmith@kashiflab.local`).
* **Password:** Stored securely as a cryptographic hash (never in plaintext) inside `NTDS.dit`.
* **Security Identifier (`SID`):** A unique binary value assigned at creation that Windows uses internally to track permissions.
* **Group Memberships:** The list of security and distribution groups the user belongs to.
* **Account Status:** Flags indicating whether the account is enabled, disabled, locked out, or expired.
* **Password Policy Settings:** Rules governing password age, expiration, and complexity.

### 4.3 Computer Accounts
A **Computer Account** is a security principal representing a physical or virtual machine (workstation, laptop, or server) that has been joined to the Active Directory domain. 

Just like user accounts, computer accounts have a unique **SID**, a **Distinguished Name**, and an automatically managed **password** (which Windows changes transparently every 30 days by default). Computer accounts allow the operating system itself to authenticate to Domain Controllers, establish a secure communication channel, download Computer Configuration Group Policies, and verify the authenticity of the domain before a human user even logs on.

### 4.4 Group Accounts
**Groups** are directory objects that contain collections of users, computers, or other groups. Assigning permissions directly to individual user accounts creates an administrative nightmare when employees change roles or leave the company. Instead, administrators place users into groups and assign permissions to the groups.

#### Types of Groups
1. **Security Groups:** Used to assign permissions to shared folders, printers, applications, and network resources. Security groups have a Security Identifier (SID) and can be listed on Access Control Lists (ACLs). They can also be mail-enabled for email distribution.
2. **Distribution Groups:** Used strictly by email applications (such as Microsoft Exchange) to send messages to multiple recipients simultaneously. Distribution groups **do not** have a SID and cannot be used to assign security permissions.

#### Group Scopes
A group's **Scope** defines where in the Active Directory forest members can be added from, and where in the forest the group can be used to assign permissions.

| Scope | Who Can Be a Member? | Where Can Permissions Be Assigned? | Primary Role in Administration |
| :--- | :--- | :--- | :--- |
| **Domain Local** | Accounts, Global groups, and Universal groups from **any domain** in the forest; Domain Local groups from the **same domain**. | **Only within the same domain** where the Domain Local group was created. | Used to represent **resource permissions** (e.g., `DL_Finance_Share_Modify`). |
| **Global** | Accounts and other Global groups **only from the same domain** where the Global group was created. | **Any domain** in the forest (or trusted forests). | Used to represent **business roles/departments** (e.g., `G_Finance_Staff`). |
| **Universal** | Accounts, Global groups, and other Universal groups from **any domain** in the forest. | **Any domain** in the forest (or trusted forests). | Used to consolidate Global groups across multiple domains in a multi-domain forest. |

#### The AGDLP Model
**AGDLP** is Microsoft's classic best-practice framework for scalable role-based access control (RBAC) in Active Directory:
* **A — Accounts:** Individual user or computer accounts are created.
* **G — Global Groups:** User accounts with the same job function are placed into a Global Group (e.g., `G_HR_Managers`).
* **DL — Domain Local Groups:** A Domain Local Group is created to represent a specific level of access to a specific resource (e.g., `DL_Payroll_Folder_ReadWrite`). The Global Group (`G_HR_Managers`) is added as a member of this Domain Local Group.
* **P — Permissions:** Access permissions (NTFS/Share permissions) on the resource are granted exclusively to the **Domain Local Group** (`DL_Payroll_Folder_ReadWrite`).

> **Why AGDLP Matters:** If the HR department gets a new shared folder, the administrator simply nests `G_HR_Managers` into the new folder's Domain Local permission group. If a new manager is hired, they are added only to `G_HR_Managers` and automatically inherit access to every HR resource without touching a single folder ACL.

---

## 5. Physical and Logical Structure of Active Directory

Active Directory cleanly separates its **Logical Structure** (how business data is organized) from its **Physical Structure** (how servers and network cables are laid out). This separation ensures that an organization's administrative hierarchy does not have to mirror its physical office locations.

```mermaid
graph LR
    subgraph Logical["Logical Structure (Administrative)"]
        L1[Forest] --> L2[Domain]
        L2 --> L3[Organizational Units]
        L3 --> L4[Users / Computers / Groups]
    end

    subgraph Physical["Physical Structure (Network Topology)"]
        P1[Sites: New York / London] --> P2[Subnets: 10.1.0.0/16]
        P1 --> P3[Domain Controllers]
        P1 <-->|Site Links: WAN / VPN| P4[Remote Site]
    end
```

### 5.1 Logical Structure
The logical structure represents the administrative and organizational model of the enterprise:
* **Forests:** The overarching security and schema boundary.
* **Trees:** Contiguous DNS domain hierarchies.
* **Domains:** Administrative and replication partitions.
* **Organizational Units (OUs):** Departmental and policy containers.
* **Objects:** Individual users, computers, groups, and printers.

### 5.2 Physical Structure
The physical structure represents the underlying IP network topology and server hardware that support Active Directory operations:
* **Domain Controllers:** Physical or virtual servers hosting AD DS.
* **Sites:** Logical representations of well-connected network locations.
* **Subnets:** IP address ranges mapped to specific sites.
* **Site Links:** Logical paths connecting sites across slower WAN links.

### 5.3 Active Directory Sites
An **Active Directory Site** is defined as one or more **well-connected IP subnets** (typically connected via high-speed, low-latency LAN links, such as 1 Gbps or 10 Gbps Ethernet within a single building or campus).

Sites serve two critical optimization functions:
1. **Authentication Optimization (Client Affinity):** When a workstation in a London branch office boots up, Active Directory uses Site information to direct that workstation to authenticate against a **local London Domain Controller**, rather than sending logon traffic across a slow transatlantic WAN link to a Domain Controller in New York.
2. **Replication Optimization:** Inside a single Site (intra-site), Domain Controllers replicate changes almost instantaneously (within 15 seconds) without compressing data, because LAN bandwidth is abundant. Between different Sites (inter-site), Active Directory compresses replication traffic and schedules it to run at controlled intervals to conserve expensive WAN bandwidth.

### 5.4 Subnets
A **Subnet** in Active Directory is a directory object representing a logical division of an IPv4 or IPv6 network (e.g., `192.168.10.0/24` or `10.50.0.0/16`). Administrators create Subnet objects in Active Directory and link each Subnet to a corresponding **Site**. When a client computer connects to the network, it inspects its own IP address, matches it against the defined Subnet objects, and immediately knows which Active Directory Site it belongs to.

### 5.5 Site Links
A **Site Link** is a logical object representing a network connection (such as an MPLS circuit, leased line, or site-to-site VPN) between two or more Active Directory Sites. Site Links allow administrators to control inter-site replication behavior through three key settings:
* **Cost:** A numeric value assigned to a Site Link (lower cost = preferred path). If two WAN links exist between sites, Active Directory automatically routes replication traffic over the link with the lowest cost.
* **Replication Schedule:** Defines the specific days of the week and hours of the day when replication is permitted to occur across the link (e.g., blocking replication during peak business hours).
* **Replication Interval:** Defines how frequently Domain Controllers check for changes across the Site Link (default is every 180 minutes, configurable down to 15 minutes).

---

## 6. DNS in Active Directory

### 6.1 What Is DNS?
The **Domain Name System (DNS)** is the hierarchical naming system that translates human-readable hostnames and domain names into machine-routable IP addresses (and vice versa).
* **Example:** `dc01.kashiflab.local` $\rightarrow$ `192.168.10.10`

**DNS is an absolute prerequisite for Active Directory.** Active Directory does not use legacy NetBIOS broadcasts to locate servers; instead, every domain-joined computer relies entirely on DNS queries to locate Domain Controllers, Kerberos authentication servers, LDAP directory servers, and Global Catalogs. If DNS fails, Active Directory stops functioning.

### 6.2 DNS Records
A DNS zone contains various types of resource records, each serving a distinct purpose:

| Record Type | Full Name | Purpose |
| :--- | :--- | :--- |
| **A** | Address Record | Maps a hostname directly to a 32-bit **IPv4** address. |
| **AAAA** | Quad-A Record | Maps a hostname directly to a 128-bit **IPv6** address. |
| **CNAME** | Canonical Name | Creates an alias (nickname) that points one hostname to another hostname. |
| **MX** | Mail Exchanger | Identifies the mail servers responsible for accepting email for a domain. |
| **PTR** | Pointer Record | Performs reverse lookups, mapping an IP address back to a hostname. |
| **NS** | Name Server | Identifies the authoritative DNS servers for a specific DNS zone. |
| **SOA** | Start of Authority | Stores administrative metadata about a DNS zone (serial number, refresh intervals, primary server). |
| **SRV** | Service Locator | Identifies the exact hostname and TCP/UDP port of servers hosting specific network services. |

### 6.3 SRV Records
**Service (SRV) records** are the backbone of Active Directory service discovery. Whenever a Domain Controller boots up, its **Netlogon** service dynamically registers dozens of SRV records in DNS advertising the exact services it provides, its priority, its weight, and the port it listens on.

Domain clients query SRV records to locate:
* **Kerberos Authentication (`_kerberos._tcp`):** Finding a Key Distribution Center (KDC) on port 88.
* **LDAP Directory Services (`_ldap._tcp`):** Finding a server to query Active Directory objects on port 389.
* **Global Catalog Services (`_gc._tcp`):** Finding a Global Catalog server on port 3268.
* **Site-Specific Domain Controllers (`_ldap._tcp.<SiteName>._sites`):** Finding a Domain Controller located inside the client's local physical site.

### 6.4 Forward Lookup Zone
A **Forward Lookup Zone** is a DNS database partition that resolves **hostnames into IP addresses** (primarily using `A`, `AAAA`, `CNAME`, and `SRV` records). Every Active Directory domain requires a Forward Lookup Zone matching its DNS domain name (e.g., `kashiflab.local`).

### 6.5 Reverse Lookup Zone
A **Reverse Lookup Zone** is a DNS database partition that resolves **IP addresses back into hostnames** (using `PTR` records). While not strictly mandatory for basic client logon, Reverse Lookup Zones are essential for network troubleshooting, security log enrichment, and certain enterprise applications (such as mail servers and mutual TLS authentication).

### 6.6 Active Directory-Integrated DNS
While DNS can run on standalone standard primary/secondary servers, Microsoft strongly recommends hosting DNS on Domain Controllers as **Active Directory-Integrated DNS Zones**. In this configuration, DNS zones and records are stored directly inside the Active Directory database (`NTDS.dit`) as directory objects rather than plain text files on disk.

Key benefits include:
* **Multi-Master DNS Replication:** Because DNS data lives inside Active Directory, changes can be made on *any* writable Domain Controller running DNS, eliminating the single point of failure of traditional Primary DNS servers.
* **Secure Dynamic Updates:** Domain Controllers can enforce strict access control so that *only* authenticated domain computers can register or update their own DNS `A` records, preventing rogue devices from hijacking hostnames.
* **Automated Replication:** DNS records replicate automatically alongside standard Active Directory replication traffic, using the exact same encryption and compression mechanisms.

### 6.7 Domain Controller Locator (DC Locator)
The **DC Locator** is the built-in Windows algorithm that domain-joined computers use to find the optimal Domain Controller for authentication and directory requests.

```mermaid
sequenceDiagram
    participant Client as Windows Client (London Site)
    participant DNS as AD-Integrated DNS
    participant DC1 as Generic DC (New York)
    participant DC2 as Local DC (London)

    Client->>DNS: 1. Generic SRV Query (_ldap._tcp.dc._msdcs.kashiflab.local)
    DNS-->>Client: 2. Returns list of DCs (DC1, DC2)
    Client->>DC1: 3. LDAP Ping (CLDAP UDP 389) with Client IP
    DC1-->>Client: 4. Evaluates Client IP, then tells client: "You belong to London Site"
    Client->>DNS: 5. Site-Specific SRV Query (_ldap._tcp.London._sites.dc._msdcs...)
    DNS-->>Client: 6. Returns Local DC (DC2)
    Client->>DC2: 7. Authenticates & binds to optimal Local DC (DC2)
```

---

## 7. DHCP and Active Directory

### 7.1 What Is DHCP?
The **Dynamic Host Configuration Protocol (DHCP)** is a network management protocol used to automatically assign IP addresses and vital network configuration parameters to client devices when they join a network. Without DHCP, administrators would have to manually configure static IP settings on every laptop, smartphone, and desktop computer.

In an Active Directory environment, DHCP automatically delivers:
* **IPv4/IPv6 Address:** A unique network address for the host.
* **Subnet Mask:** Defines the network and host portions of the IP address.
* **Default Gateway:** The IP address of the router leading off the local subnet.
* **DNS Server Addresses:** **Crucial for AD**—DHCP points clients directly to the IP addresses of the Domain Controllers hosting Active Directory-integrated DNS.
* **DNS Domain Name (Option 015):** Configures the client's connection-specific DNS suffix (e.g., `kashiflab.local`).

### 7.2 DHCP DORA Process
When a client computer boots up without an IP address, it obtains one from a DHCP server through a four-step broadcast/unicast exchange known as **DORA**:
1. **Discover:** The client broadcasts a `DHCPDISCOVER` packet across the local subnet asking, *"Are there any DHCP servers out there?"*
2. **Offer:** Available DHCP servers respond with a `DHCPOFFER` packet containing a proposed IP address, subnet mask, lease duration, and server IP.
3. **Request:** The client selects one offer (usually the first received) and broadcasts a `DHCPREQUEST` packet announcing which server's offer it has accepted (so other DHCP servers can return their unchosen IPs to the pool).
4. **Acknowledge:** The chosen DHCP server finalizes the assignment by sending a `DHCPACK` packet containing all TCP/IP configuration options (including DNS servers), allowing the client to initialize its network stack.

### 7.3 DHCP Scope
A **DHCP Scope** is a contiguous administrative range of valid IP addresses (e.g., `192.168.10.50` through `192.168.10.200`) configured on a DHCP server that is available for leasing to client computers on a specific physical subnet.

### 7.4 DHCP Reservation
A **DHCP Reservation** permanently binds a specific IP address within a scope to a single device based on its unique hardware **MAC address**. Whenever that specific device requests an IP via DHCP, it always receives the exact same reserved IP address. Reservations are commonly used for network printers, management interfaces, and internal application servers.

### 7.5 DHCP Lease
A **DHCP Lease** is the predetermined length of time (e.g., 8 days by default on Windows Server) that a client is permitted to use an assigned IP address. At 50% of the lease duration ($T_1$), the client attempts to silently renew its lease with the DHCP server. If a laptop leaves the company network and never returns, the lease eventually expires, and the IP address is reclaimed into the scope for other devices.

### 7.6 DHCP Authorization
In a Windows Active Directory domain, a Windows Server running the DHCP Server role **must be explicitly authorized in Active Directory** before it is permitted to lease IP addresses to clients. 

When a Windows DHCP server starts up, it queries Active Directory to verify that its IP address is listed in the forest's Configuration partition under Authorized DHCP Servers. If it is not authorized, the service immediately shuts down. This built-in safeguard prevents an administrator or attacker from accidentally spinning up a "rogue" Windows DHCP server that could hand out conflicting IP addresses or malicious DNS server settings.

---

## 8. Authentication and Authorization

Security in Active Directory rests on two distinct, sequential pillars: **Authentication** and **Authorization**.

### 8.1 Authentication
**Authentication (AuthN)** is the process of verifying the claimed identity of a user, computer, or application. It answers the fundamental security question: **"Who are you?"** Authentication occurs when a user enters a username and password, inserts a smart card, or uses Windows Hello for Business, and a Domain Controller validates those credentials against the directory database.

### 8.2 Authorization
**Authorization (AuthZ)** occurs *after* successful authentication. It is the process of determining what specific resources, files, folders, or administrative actions an authenticated identity is permitted to access. It answers the question: **"What are you allowed to do?"** Authorization is enforced by comparing the user's Access Token against the Access Control List (ACL) attached to a target resource.

### 8.3 Kerberos Authentication
**Kerberos** (named after the three-headed guard dog of Greek mythology) is the default, primary authentication protocol used in all modern Active Directory domains. Designed at MIT, Kerberos relies on symmetric-key cryptography and time-stamped **tickets** rather than sending passwords repeatedly across the network.

#### Important Kerberos Components
* **Key Distribution Center (KDC):** A unified security service running on **every Domain Controller**. It consists of two logical sub-services:
  * **Authentication Service (AS):** Verifies initial user credentials and issues Ticket Granting Tickets.
  * **Ticket Granting Service (TGS):** Validates TGTs and issues Service Tickets for specific network resources.
* **`krbtgt` Account:** A special, built-in disabled account in every Active Directory domain whose password hash is used by the KDC to encrypt and sign all Ticket Granting Tickets.
* **Ticket Granting Ticket (TGT):** An encrypted credential issued to a client upon initial logon, acting like a theme-park wristband that proves the user has already authenticated to the KDC (valid for 10 hours by default).
* **Service Ticket (ST / TGS Ticket):** A short-lived, encrypted ticket issued specifically for accessing a single target service (such as a file server or SQL database), encrypted using the target service's own password hash.

#### The Kerberos Authentication Process

```mermaid
sequenceDiagram
    autonumber
    participant Client as Client Workstation
    participant AS as KDC: Authentication Service (DC)
    participant TGS as KDC: Ticket Granting Service (DC)
    participant Server as Target File Server (SMB)

    Client->>AS: AS-REQ: User ID + Timestamp encrypted with User Password Hash
    Note over AS: Verifies timestamp using User's hash in AD
    AS-->>Client: AS-REP: Issues Ticket Granting Ticket (TGT) + Session Key
    
    Client->>TGS: TGS-REQ: Presents TGT + Request for File Server SPN
    Note over TGS: Decrypts TGT using krbtgt key
    TGS-->>Client: TGS-REP: Issues Service Ticket (encrypted with Server's hash)
    
    Client->>Server: AP-REQ: Presents Service Ticket to File Server
    Note over Server: Decrypts Service Ticket with its own password hash
    Server-->>Client: AP-REP: Mutual authentication confirmed; Access Granted
```

1. **Initial Authentication (`AS-REQ`):** When a user logs on, the client hashes the user's password, encrypts the current timestamp with it, and sends an `AS-REQ` to the KDC. (Because timestamps are used, **clock synchronization within 5 minutes** across all domain machines is mandatory for Kerberos to work).
2. **TGT Issuance (`AS-REP`):** The KDC decrypts the timestamp using the user's stored password hash. If valid, the KDC generates a **Ticket Granting Ticket (TGT)** encrypted with the `krbtgt` account key and sends it back to the client.
3. **Service Ticket Request (`TGS-REQ`):** When the user later clicks on a shared folder on `FileServer01`, the client does not ask for the password again. Instead, it presents its TGT to the KDC's Ticket Granting Service and requests a ticket for `FileServer01`.
4. **Service Ticket Issuance (`TGS-REP`):** The KDC verifies the TGT, creates a **Service Ticket** encrypted with `FileServer01`'s computer account password hash, and sends it to the client.
5. **Resource Access (`AP-REQ` / `AP-REP`):** The client presents the Service Ticket directly to `FileServer01`. `FileServer01` decrypts the ticket using its own password hash (without needing to contact the DC), inspects the user's group memberships inside the ticket's Privilege Attribute Certificate (PAC), and grants access.

### 8.4 NTLM Authentication
**NT LAN Manager (NTLM)** is a legacy suite of Microsoft challenge-response authentication protocols predating Windows 2000. Unlike Kerberos, NTLM does not use tickets, does not support mutual authentication (the client cannot verify the server's identity), and requires the target server to contact a Domain Controller over the network every time a user authenticates.

While Kerberos is always preferred, NTLM is still encountered in Windows environments when:
* A client connects to a server using an **IP address** instead of a hostname (e.g., `\\192.168.10.20\Share`), because Kerberos requires a Service Principal Name (SPN) tied to a hostname.
* A client authenticates to a non-domain-joined computer or legacy application that lacks Kerberos support.
* A trust relationship or firewall restriction prevents the client from reaching a KDC directly.

### 8.5 Security Identifier (SID)
A **Security Identifier (SID)** is a globally unique, immutable binary number assigned to every security principal (user, computer, or security group) at the moment of creation.

* **Format Example:** `S-1-5-21-3623811015-3361044348-30300820-1105`
  * `S`: Indicates the string is a SID.
  * `1`: Revision level.
  * `5`: Identifier Authority (`5` = NT Authority).
  * `21-3623811015-3361044348-30300820`: The unique **Domain Identifier** shared by all objects in that specific domain.
  * `1105`: The **Relative Identifier (RID)** uniquely identifying that specific user or group within the domain.

> **Why SIDs Matter:** Windows permissions never rely on human-readable usernames. If you delete a user named `John` (`RID 1105`) and create a brand-new user also named `John`, the new account receives a brand-new SID (`RID 1106`) and will **not** inherit the old user's file permissions.

### 8.6 Access Token
When a user successfully logs on to a Windows computer, the Local Security Authority (LSA) generates an **Access Token**—a data structure held in memory that acts as the user's security passport for the duration of their session. Every program or process the user launches receives a copy of this Access Token.

An Access Token contains:
* The user's **User SID**.
* The **Group SIDs** of every security group the user belongs to (including nested groups).
* Assigned **User Rights / Privileges** (such as `SeDebugPrivilege` or `SeShutdownPrivilege`).
* Token elevation status (e.g., standard user vs. UAC-elevated administrator).

> **Practical Implication:** Because an Access Token is generated *at logon*, if an administrator adds a logged-in user to a new security group, the user will **not** receive those new permissions until they log off and log back on (or lock/unlock/refresh Kerberos tickets) so a fresh Access Token can be built.

---

## 9. Group Policy

### 9.1 What Is Group Policy?
**Group Policy** is a hierarchical infrastructure in Windows that allows administrators to centrally manage, configure, and enforce operating system settings, application configurations, and security baselines across all domain-joined computers and users.

### 9.2 Group Policy Object (GPO)
A **Group Policy Object (GPO)** is a virtual collection of policy settings. Every GPO consists of two distinct halves, stored in two locations on Domain Controllers (the Group Policy Container in AD DS and the Group Policy Template in `SYSVOL`):
1. **Computer Configuration:** Settings applied to the **computer account** when the operating system boots up, regardless of which human user logs onto the machine (e.g., firewall rules, password policies, BitLocker enforcement, startup scripts).
2. **User Configuration:** Settings applied to the **user account** when a human user logs on, regardless of which domain computer they sit at (e.g., mapped network drives, desktop wallpaper, Control Panel restrictions, logon scripts).

### 9.3 Group Policy Processing Order (LSDOU)
GPOs can be linked to Sites, Domains, and Organizational Units. When multiple GPOs apply to a single computer or user, Windows processes them in a strict sequential order remembered by the acronym **LSDOU**:

```mermaid
graph LR
    L["1. Local GPO<br/>(Stored on PC)"] --> S["2. Site GPO<br/>(Linked to AD Site)"]
    S --> D["3. Domain GPO<br/>(Linked to Domain)"]
    D --> OU1["4a. Parent OU GPO"]
    OU1 --> OU2["4b. Child OU GPO<br/>(Highest Precedence)"]
    
    style OU2 fill:#d4edda,stroke:#28a745,stroke-width:2px
```

1. **Local:** The local Group Policy stored on the individual Windows machine itself (processed first; lowest precedence).
2. **Site:** GPOs linked to the Active Directory Site the computer belongs to.
3. **Domain:** GPOs linked at the root of the Active Directory Domain (such as the `Default Domain Policy`).
4. **Organizational Unit (OU):** GPOs linked to OUs, processed from the top-level parent OU down to the deepest nested child OU (processed last; **highest precedence**).

> **Conflict Resolution Rule:** By default, GPOs processed **later** overwrite conflicting settings configured in GPOs processed **earlier**. For example, if a Domain GPO sets the desktop background to Blue, and a Child OU GPO sets it to Green, the user gets a **Green** background because the Child OU is processed last.

### 9.4 Group Policy Inheritance and Filtering
To handle complex enterprise requirements, Group Policy includes several mechanisms to alter standard LSDOU behavior:
* **Inheritance:** By default, GPOs linked to a higher-level container (like a Domain or Parent OU) automatically flow down and apply to all child OUs beneath it.
* **Block Inheritance:** A setting enabled on an OU that stops non-enforced GPOs linked to parent containers (Domain or parent OUs) from flowing down into that specific OU.
* **Enforced (No Override):** A setting applied to a specific GPO link that forces its settings to take absolute precedence, preventing child OUs from overriding its settings and bypassing any **Block Inheritance** flags.
* **Security Filtering:** Restricts which specific users, groups, or computers within a linked container actually apply the GPO based on Windows ACLs (`Read` and `Apply Group Policy` permissions).
* **WMI Filtering:** Uses Windows Management Instrumentation (WMI) queries to dynamically evaluate hardware or OS conditions before applying a GPO (e.g., *"Apply this GPO only if the machine is a laptop running Windows 11 with at least 16 GB of RAM"*).

### 9.5 Common Group Policy Uses
Administrators rely on Group Policy to enforce countless operational and security standards:
* **Domain Password Policies:** Minimum length, complexity, and password history (configured at the Domain level).
* **Account Lockout Policies:** Lockout thresholds and durations against brute-force attacks.
* **Windows Defender Firewall Rules:** Enforcing host-based firewall profiles and opening required application ports.
* **Microsoft Defender Antivirus Settings:** Enforcing real-time protection and cloud-delivered threat blocking.
* **Removable Storage Restrictions:** Blocking unauthorized USB flash drives to prevent data exfiltration and malware.
* **Desktop & UI Restrictions:** Disabling the Command Prompt, Registry Editor, or Control Panel for standard users.
* **Software Deployment:** Silently installing `.msi` application packages across departments.
* **Windows Update Policies:** Configuring internal WSUS servers and active maintenance hours.
* **Logon/Startup Scripts:** Running PowerShell or batch scripts automatically at boot or logon.
* **Advanced Security Auditing:** Enabling detailed Security Event Log auditing across all servers and workstations.

---

## 10. File Sharing and Permissions

### 10.1 File Sharing in Windows Domains
Centralized file servers are one of the most common workloads in an Active Directory environment. Instead of storing critical business documents locally on employee laptops (where hard drive failure means permanent data loss), organizations store data on domain-joined Windows File Servers and expose folders over the network.

### 10.2 SMB Protocol
The **Server Message Block (SMB)** protocol (also known historically as CIFS) is the network file-sharing protocol used by Windows to read, write, and request services from file servers and network printers. Modern Windows environments use **SMB 3.x**, which supports end-to-end encryption, SMB Multichannel, and pre-authentication integrity. SMB operates primarily over **TCP Port 445**.

### 10.3 Share Permissions
**Share Permissions** are basic access controls configured on a shared folder that apply **only when a user accesses the folder remotely over the network** via an SMB share path (e.g., `\\FileServer01\Finance`). They have zero effect if a user logs onto the file server locally.

Share permissions offer only three coarse access levels:
* **Read:** View file/folder names, open files, and run programs.
* **Change:** Everything in Read, plus adding, modifying, and deleting files/subfolders.
* **Full Control:** Everything in Change, plus modifying share permissions and taking ownership.

### 10.4 NTFS Permissions
**NTFS Permissions** are granular access control lists (ACLs) stored directly in the metadata of the NTFS file system on the server's hard drive. NTFS permissions protect individual files and subfolders **both locally and over the network**.

Standard NTFS permissions include:
* **Read:** View file contents and attributes.
* **Write:** Create new files/folders and write data to existing files.
* **Read & Execute:** View contents and run executable binaries/scripts.
* **Modify:** Read, Write, Read & Execute, plus the ability to delete files and folders.
* **Full Control:** Complete control over the object, including changing NTFS permissions and taking ownership.

### 10.5 Share vs NTFS Permissions

| Feature | Share Permissions | NTFS Permissions |
| :--- | :--- | :--- |
| **Scope** | Applies **only** to network access via SMB shares. | Applies to **both** local console access and network SMB access. |
| **Granularity** | Coarse (only Read, Change, Full Control). | Highly granular (14+ individual permissions, inheritance, file-level control). |
| **Target Objects** | Applied only to the root shared folder. | Applied to individual files, subfolders, and root folders. |
| **Local Protection** | None (ignored if logged onto the server locally). | Full protection locally and remotely. |

> **Effective Permission Calculation Rule:** When a user accesses a shared folder over the network, Windows evaluates **both** Share Permissions and NTFS Permissions independently, and the **most restrictive combination** wins.
> 
> *Practical Example:* If the Share Permission grants **Full Control**, and the NTFS Permission grants **Read**, the user's effective network access is **Read**. Because NTFS permissions are far more granular, Microsoft best practice is to set Share Permissions to **Authenticated Users = Change** (or Full Control) and manage all granular access exclusively using **NTFS Permissions**.

---

## 11. Active Directory Replication

### 11.1 What Is Replication?
**Active Directory Replication** is the automated background process by which Domain Controllers synchronize directory changes (new users, password resets, group membership edits, GPO updates) with one another so that every Domain Controller maintains a consistent, accurate copy of the directory database.

### 11.2 Multi-Master Replication
Active Directory uses a **multi-master replication model** for almost all directory data (with the exception of the five specialized FSMO roles). Unlike older directory architectures that relied on a single writable Primary server and read-only Backup servers, **any writable Domain Controller can accept directory changes**. 

If Administrator A resets a password on `DC01` while Administrator B creates a new user on `DC02`, both Domain Controllers accept the writes independently and synchronize those changes with each other automatically.

### 11.3 Intra-Site Replication
**Intra-site replication** occurs between Domain Controllers located within the **same Active Directory Site** (connected by fast, reliable LAN links).
* **Trigger Mechanism:** Change Notification. When a change occurs on `DC01`, it waits **15 seconds** (to bundle rapid consecutive edits) and immediately sends a notification packet to its first replication partner (and 3 seconds between subsequent partners).
* **Compression:** **Uncompressed**, prioritizing low CPU overhead over bandwidth conservation because LAN bandwidth is plentiful.

### 11.4 Inter-Site Replication
**Inter-site replication** occurs between Domain Controllers located in **different Active Directory Sites** (typically separated by slower, costly WAN or VPN links).
* **Trigger Mechanism:** Scheduled Polling. Rather than immediate change notifications, Domain Controllers wait for a scheduled replication interval (default is every **180 minutes**, configurable to 15 minutes) before pulling updates across the Site Link.
* **Compression:** **Compressed** (reducing data size by roughly 85–90%) to minimize WAN bandwidth consumption.

```mermaid
graph LR
    subgraph SiteA["Site A: Headquarters (LAN)"]
        DC1["DC01 (Writable)"] <-->|"Intra-Site: 15s Notification<br/>Uncompressed RPC"| DC2["DC02 (Writable)"]
    end

    subgraph SiteB["Site B: Branch Office (LAN)"]
        DC3["DC03 (Writable)"] <-->|"Intra-Site: 15s Notification<br/>Uncompressed RPC"| DC4["DC04 (Writable)"]
    end

    DC1 <==>|"Inter-Site: Scheduled Polling (180m)<br/>Compressed Traffic over Site Link"| DC3
```

### 11.5 Knowledge Consistency Checker (KCC)
The **Knowledge Consistency Checker (KCC)** is a built-in background process running on every Domain Controller that automatically calculates and generates the optimal **replication topology** (who replicates with whom). 

Every 15 minutes, the KCC evaluates the network of Domain Controllers, sites, and site links, automatically creating **Connection Objects** so that:
* Within a site, DCs are arranged in a bidirectional **ring topology** ensuring no DC is more than **three replication hops** away from any other DC.
* If a Domain Controller goes offline or crashes, the KCC automatically recalculates and builds temporary connections around the failed server so replication never stops.
* For inter-site replication, one DC per site is elected as the **Inter-Site Topology Generator (ISTG)** to build connections between sites.

### 11.6 Core Replication Concepts
* **Replication Partners:** Two Domain Controllers that have a direct connection object configured to exchange directory updates.
* **Replication Topology:** The logical map of connections defining the paths updates travel across all Domain Controllers in a domain or forest.
* **Update Sequence Numbers (USNs):** A 64-bit monotonic counter maintained independently by *every* Domain Controller. Every time an attribute on an object is modified locally on `DC01`, `DC01` increments its local USN by 1 and stamps that USN onto the modified attribute. Replication partners simply ask, *"Give me everything with a USN higher than the last one I received from you."* (Note: USNs are strictly local to each DC and are never compared across different DCs).
* **Replication Metadata:** Hidden tracking stamps stored alongside every individual attribute of an object—including the attribute's **Version Number**, **Originating DC GUID**, **Originating USN**, and **Timestamp**—allowing attribute-level replication rather than replicating entire objects.
* **Replication Conflicts:** Occur when two administrators modify the exact same attribute on the exact same object on two different Domain Controllers simultaneously before replication completes. Active Directory resolves conflicts deterministically using a three-tier tie-breaker:
  1. Highest attribute **Version Number** wins.
  2. If version numbers tie, the latest **Timestamp** wins.
  3. If timestamps tie, the higher **DC Invocation ID (GUID)** wins.
* **Replication Latency:** The total time elapsed between a directory change being written on one Domain Controller and that change arriving at the furthest Domain Controller in the forest.
* **Connection Objects:** Active Directory objects created automatically by the KCC (or manually by an admin) representing a one-way inbound replication path from a source DC to a destination DC.

---

## 12. Global Catalog

The **Global Catalog (GC)** is a distributed directory data repository hosted on designated Domain Controllers (known as Global Catalog Servers) that enables fast, forest-wide searches without requiring clients to query Domain Controllers in every separate domain.

### What a Global Catalog Contains
* A **complete, writable replica** of all objects and all attributes from its **own home domain**.
* A **partial, read-only replica** of every object from **all other domains in the forest**, containing only the most commonly searched attributes (known as the **Partial Attribute Set (PAS)**, such as first name, last name, UPN, and email address).

### Critical Uses of the Global Catalog
1. **Forest-Wide Object Searches:** Allows a user in `sales.company.local` to search for a colleague or printer located in `hr.company.local` instantaneously.
2. **User Principal Name (UPN) Resolution:** When a user logs on using an email-style UPN (e.g., `sara@company.local`), the local Domain Controller may not know which domain in the forest owns Sara's account; it queries a Global Catalog to resolve the UPN to her home domain.
3. **Universal Group Membership Expansion during Logon:** In a multi-domain forest, a user might belong to Universal Groups defined in other domains. During logon, the authenticating Domain Controller **must** contact a Global Catalog to retrieve the user's Universal Group SIDs so it can build an accurate Access Token. (If no GC is reachable during logon, normal user logons fail, though Domain Admins are bypassed).
4. **Exchange & Enterprise Application Lookups:** Applications like Microsoft Exchange rely heavily on Global Catalogs to build the forest-wide Global Address List (GAL).

### Global Catalog Ports
* **TCP 3268:** Standard unencrypted LDAP queries directed specifically to the Global Catalog partition.
* **TCP 3269:** Global Catalog queries encrypted over SSL/TLS (GC over TLS).

---

## 13. FSMO Roles

While Active Directory uses multi-master replication for routine changes, certain critical architectural operations cannot be performed simultaneously on multiple servers without risking catastrophic database corruption or duplicate identifiers. To protect these operations, Microsoft created **five Flexible Single Master Operations (FSMO)** roles (pronounced *"fizz-mo"*), ensuring that only **one designated Domain Controller** holds authority for each specific task at any given moment.

### 13.1 Schema Master (Forest-Wide)
* **Responsibility:** The only Domain Controller permitted to process updates and extensions to the Active Directory **Schema** (such as adding new object classes or attributes when installing Exchange or SCCM).
* **Scope:** **1 per Forest.**

### 13.2 Domain Naming Master (Forest-Wide)
* **Responsibility:** Controls the addition or removal of domains within the forest, as well as adding or removing cross-references to external directories and application partitions. Prevents two administrators from simultaneously creating two domains with the exact same name.
* **Scope:** **1 per Forest.**

### 13.3 RID Master (Per Domain)
* **Responsibility:** Allocates sequential pools of **Relative Identifiers (RIDs)** (typically in blocks of 500 RIDs at a time) to every writable Domain Controller in the domain. When a DC creates a new user, group, or computer, it pulls a RID from its local pool to form the object's unique SID. Having a single RID Master guarantees that two DCs will never accidentally assign the exact same SID to two different accounts.
* **Scope:** **1 per Domain.**

### 13.4 PDC Emulator (Per Domain)
* **Responsibility:** The most heavily utilized FSMO role, acting as the primary authority for time-sensitive and legacy domain operations:
  * **Time Synchronization Hierarchy:** Acts as the authoritative time source for all Domain Controllers and clients in the domain (synchronizing with the forest root PDC Emulator, which syncs with an external NTP source).
  * **Password Change Handling:** Receives urgent replication of password changes immediately; if a user resets their password on `DC02` and immediately tries to log onto `DC03` before replication finishes, `DC03` forwards the failed attempt to the **PDC Emulator** to double-check if the password was just changed.
  * **Account Lockout Processing:** Processes account lockouts immediately to prevent an attacker from bypassing lockout thresholds by spraying passwords across different DCs.
  * **Group Policy Editing:** Serves as the default target Domain Controller when administrators edit GPOs in the Group Policy Management Console (preventing split-brain GPO edits).
  * **Legacy Compatibility:** Emulates a Windows NT 4.0 Primary Domain Controller for legacy clients.
* **Scope:** **1 per Domain.**

### 13.5 Infrastructure Master (Per Domain)
* **Responsibility:** Maintains references (phantoms) to objects located in *other* domains within a multi-domain forest. For example, if a user from `Domain A` is added to a Domain Local group in `Domain B`, and that user is later renamed or deleted in `Domain A`, the Infrastructure Master in `Domain B` updates the cross-domain reference so group memberships stay accurate.
* **Scope:** **1 per Domain.** *(Note: In a multi-domain forest, the Infrastructure Master should ideally not be placed on a Global Catalog server unless all DCs in the domain are Global Catalogs).*

### FSMO Roles Summary Table

| FSMO Role | Scope | Count | Primary Responsibility |
| :--- | :--- | :--- | :--- |
| **Schema Master** | Forest | 1 per Forest | Authorizes structural modifications to the forest-wide AD Schema. |
| **Domain Naming Master** | Forest | 1 per Forest | Authorizes adding/removing domains and application partitions in the forest. |
| **RID Master** | Domain | 1 per Domain | Distributes unique blocks of Relative Identifiers (RIDs) to DCs for SID creation. |
| **PDC Emulator** | Domain | 1 per Domain | Authoritative time sync, urgent password validation, account lockouts, GPO edits. |
| **Infrastructure Master** | Domain | 1 per Domain | Updates cross-domain object references (SIDs/DNs) across domain boundaries. |

---

## 14. Active Directory Trust Relationships

### 14.1 What Is a Trust?
A **Trust Relationship** is a verified authentication bridge established between two Active Directory domains or forests. A trust allows users in one domain (the **Trusted Domain**) to be authenticated and granted access to shared files, printers, and applications in another domain (the **Trusting Domain**).

### 14.2 Types of Trusts
* **Parent-Child Trust:** Automatically created when a child domain (e.g., `sales.company.local`) is added beneath a parent domain (`company.local`). Always **two-way and transitive**.
* **Tree-Root Trust:** Automatically created when a new domain tree with a different DNS root name (e.g., `subsidiary.org`) is added to an existing forest (`company.local`). Always **two-way and transitive**.
* **Shortcut Trust:** Manually created by administrators to shorten long Kerberos authentication referral paths between two distant domains sitting deep inside different trees of the same forest. **Transitive** (can be one-way or two-way).
* **External Trust:** Manually created between a domain in one forest and a specific single domain in an outside forest (or a legacy Windows NT 4.0 domain). Always **non-transitive** (can be one-way or two-way).
* **Forest Trust:** Manually created between the **root domains** of two separate Active Directory forests, enabling seamless authentication across all domains in both forests. **Transitive across all domains within the two forests** (can be one-way or two-way).
* **Realm Trust:** Connects a Windows Active Directory domain with a non-Windows **MIT Kerberos v5 realm** (such as a Linux/UNIX Kerberos infrastructure) for cross-platform interoperability.

### 14.3 Trust Directions
* **One-Way Trust:** Authentication flows in only **one direction**. If **Domain A trusts Domain B**, users in Domain B can access resources in Domain A, but users in Domain A *cannot* access resources in Domain B.
* **Two-Way Trust:** Authentication flows in **both directions**. Users in Domain A can access resources in Domain B, and users in Domain B can access resources in Domain A.

### 14.4 Transitive and Non-Transitive Trusts
* **Transitive Trust:** The trust relationship automatically extends to other domains connected via transitive trusts. If **Domain A trusts Domain B**, and **Domain B trusts Domain C**, then **Domain A automatically trusts Domain C**. (All internal forest trusts are transitive).
* **Non-Transitive Trust:** The trust relationship is strictly bounded to the two domains explicitly named in the trust. If **Domain A has a non-transitive trust with Domain B**, and **Domain B trusts Domain C**, **Domain A does NOT trust Domain C**. (External trusts are always non-transitive).

---

## 15. SYSVOL and NETLOGON

Every Domain Controller hosts two essential administrative file shares—`SYSVOL` and `NETLOGON`—that must remain healthy and synchronized for client computers to log on and process policies properly.

### 15.1 SYSVOL
**SYSVOL** (`C:\Windows\SYSVOL\sysvol\<domain>`) is a specialized shared folder replicated across **every Domain Controller in a domain**. It stores critical file-based domain configuration data that cannot live inside the `NTDS.dit` database:
* **Group Policy Templates (GPTs):** Registry `.pol` files, security templates, administrative templates, and GPO scripts.
* **Logon, Logoff, Startup, and Shutdown Scripts:** Executable scripts referenced by GPOs.
* **Staging and Replication Metadata:** Files used to coordinate folder synchronization.

#### SYSVOL Replication Engines: DFSR vs. FRS
* **DFS Replication (DFSR):** The modern, efficient replication engine introduced in Windows Server 2008 and mandatory in modern Windows Server versions. DFSR uses Remote Differential Compression (RDC) to replicate only the *changed blocks* inside modified files rather than recopying entire files.
* **File Replication Service (FRS):** The legacy replication engine from Windows 2000/2003. FRS was prone to database corruption (journal wrap errors) and recopied entire files whenever a tiny edit occurred. FRS is completely deprecated and removed in modern Windows Server releases.

### 15.2 NETLOGON
**NETLOGON** is a built-in administrative network share (`\\<DomainController>\NETLOGON`) that points directly to the `Scripts` subfolder inside the `SYSVOL` directory structure (`C:\Windows\SYSVOL\sysvol\<domain>\scripts`).

It is primarily used for:
* Hosting legacy user logon scripts configured directly on the **Profile** tab of a user's Active Directory account properties.
* Hosting the `Default User` network profile or system policies.
* Facilitating certain authentication and domain-location operations via the Netlogon service.

---

## 16. Active Directory Security

### 16.1 Why Is Active Directory Security Important?
Active Directory is the **"keys to the kingdom"** in an enterprise network. Because Active Directory governs authentication and authorization for virtually every workstation, file server, database, and cloud-synced identity in the organization, an attacker who compromises a single Domain Administrator account or Domain Controller gains complete, unrestricted control over the entire business infrastructure.

### 16.2 Password Policies
Domain Password Policies enforce baseline hygiene rules to prevent users from choosing weak, easily guessed passwords:
* **Minimum Password Length:** Requires passwords to contain at least $N$ characters (e.g., 12–16+ characters).
* **Password Complexity:** Requires passwords to combine characters from at least three of four categories (uppercase letters, lowercase letters, numbers, and special symbols) and exclude the user's account name.
* **Password History:** Remembers previous passwords (e.g., the last 24 passwords) so users cannot cycle back to an old password.
* **Maximum Password Age:** Forces passwords to expire after a set number of days (though modern NIST/Microsoft guidance favors long, unrotated passwords paired with MFA unless compromise is suspected).
* **Minimum Password Age:** Prevents users from changing their password 24 times in one minute just to bypass the Password History requirement.

*(Note: While the Default Domain Policy sets one baseline password policy per domain, **Fine-Grained Password Policies (FGPPs)** allow administrators to apply stricter rules—such as 20-character passwords—specifically to privileged groups like Domain Admins).*

### 16.3 Account Lockout Policy
Account Lockout Policies protect against automated online password-guessing attacks:
* **Account Lockout Threshold:** The maximum number of consecutive failed logon attempts allowed before the account is temporarily locked (e.g., 5 or 10 invalid attempts).
* **Account Lockout Duration:** How long the account remains locked before automatically unlocking (e.g., 15 or 30 minutes, or `0` requiring manual helpdesk intervention).
* **Reset Account Lockout Counter After:** How long Windows waits after a failed logon attempt before resetting the bad-password counter back to zero.

### 16.4 Least Privilege Principle
The **Principle of Least Privilege (PoLP)** dictates that every user, administrator, computer, and service account must be granted **only the bare minimum permissions strictly necessary** to perform its intended job function—and nothing more. Day-to-day IT tasks should never be performed using an all-powerful Domain Admin account; instead, permissions should be delegated to specific Organizational Units.

### 16.5 Privileged Accounts
**Privileged Accounts** hold elevated administrative authority over Active Directory and enterprise systems. Because they are top targets for attackers, they require strict isolation, Multi-Factor Authentication (MFA), and dedicated management workstations:
* **Domain Admins:** Full administrative control over all computers, users, and objects within a specific domain.
* **Enterprise Admins:** Forest-wide administrators capable of adding/removing domains and managing forest trusts (exists only in the forest root domain).
* **Schema Admins:** The only accounts authorized to modify the forest-wide Active Directory Schema (should remain empty until a schema update is actively performed).
* **Built-in Administrators / Account Operators / Backup Operators:** Highly sensitive built-in groups capable of modifying accounts or accessing Domain Controller backups.

### 16.6 Service Accounts
A **Service Account** is a dedicated user account created to run background Windows services, scheduled tasks, or enterprise applications (such as SQL Server or IIS web pools) rather than representing a human employee. Traditional user-based service accounts pose severe security risks because administrators often configure their passwords to **never expire** (to avoid breaking production applications) and frequently grant them excessive local or domain administrative rights.

### 16.7 Managed Service Accounts
To eliminate the risks of manually managed service account passwords, Microsoft introduced **Managed Service Accounts**, where Active Directory itself automatically generates complex 240-byte (about 120-character) passwords and rotates them seamlessly every 30 days with zero service downtime:
* **Standalone Managed Service Accounts (sMSA):** Designed for a single server; bound exclusively to one computer account and cannot be shared across multiple servers.
* **Group Managed Service Accounts (gMSA):** Designed for load-balanced server farms and clustered applications; allows multiple authorized servers (such as a cluster of web servers) to share the exact same managed identity and automatically retrieve its rotating password from the KDC.

### 16.8 Windows LAPS
**Windows Local Administrator Password Solution (Windows LAPS)** solves the classic "same local admin password on every PC" vulnerability. Windows LAPS automatically generates a unique, randomized, complex password for the built-in local `Administrator` account on every domain-joined workstation and server, rotates it on a regular schedule, and stores it encrypted directly inside that computer's Active Directory object (with strict ACLs and auditing controlling who can view it).

### 16.9 Active Directory Tier Model
The **Enterprise Access / Active Directory Tier Model** (a Microsoft administrative-isolation approach; the newer Enterprise Access Model builds on it) is an administrative isolation architecture designed to stop credential theft lateral movement. It divides enterprise assets into three strict security tiers based on sensitivity, enforcing one golden rule: **Higher-tier administrators must never log onto lower-tier machines** (where lower-tier administrators or malware could steal their cached credentials from memory).

```mermaid
graph TD
    subgraph T0["Tier 0: Identity & Control Plane (Highest Sensitivity)"]
        T0_Assets["Domain Controllers, AD CS, Entra Connect, Tier 0 PAWs"]
    end

    subgraph T1["Tier 1: Enterprise Servers & Applications"]
        T1_Assets["File Servers, SQL Databases, Exchange, Web Servers"]
    end

    subgraph T2["Tier 2: User Workstations & Endpoints (Highest Exposure)"]
        T2_Assets["Employee Laptops, Desktops, Helpdesk Workstations"]
    end

    T0 ---|"Strict Isolation Boundary: Tier 0 Admins NEVER log into Tier 1 or Tier 2"| T1
    T1 ---|"Strict Isolation Boundary: Tier 1 Server Admins NEVER log into Tier 2"| T2
```

* **Tier 0 (Control Plane):** Domain Controllers, Public Key Infrastructure (AD CS), identity sync servers, and Privileged Access Workstations (PAWs). Compromising Tier 0 equals compromising the entire enterprise.
* **Tier 1 (Data & Application Plane):** Member servers hosting critical business applications, databases, and file shares.
* **Tier 2 (User & Endpoint Plane):** Employee desktops, laptops, and mobile devices—the devices most exposed to phishing emails and web browsing malware.

---

## 17. Common Active Directory Attacks and Threats

Understanding common Active Directory attack techniques from a **defensive cybersecurity perspective** enables administrators and security analysts to harden configurations and detect malicious activity early.

### 17.1 Password Spraying
* **How It Works:** Instead of trying 10,000 passwords against one user (which triggers account lockout), an attacker takes **one or two common passwords** (e.g., `Spring2026!` or `Welcome123`) and tries them across **thousands of different domain user accounts**.
* **Security Impact:** Evades standard account lockout thresholds while reliably compromising weak user accounts.
* **Detection & Prevention:** Monitor for spikes in Event ID `4625` / `4771` across many distinct usernames from a single source IP; enforce strong password policies, banned-password lists, and Multi-Factor Authentication (MFA).

### 17.2 Brute Force Attack
* **How It Works:** An attacker rapidly attempts thousands of password combinations against a single targeted user account.
* **Security Impact:** Can compromise accounts with short or predictable passwords, or cause Denial of Service (DoS) by continuously locking out executive accounts.
* **Detection & Prevention:** Configure sensible Account Lockout Policies; monitor rapid bursts of Event ID `4625` and `4740` (Account Locked Out).

### 17.3 Kerberoasting
* **How It Works:** Any authenticated domain user can request a Kerberos **Service Ticket (TGS)** for any service account that has a **Service Principal Name (SPN)** registered in Active Directory. Because the Service Ticket is encrypted using the target service account's NTLM password hash, an attacker can export the ticket from memory and run offline GPU password-cracking tools against it without generating any failed logon alerts.
* **Security Impact:** If a service account uses a weak password and holds Domain Admin privileges, the attacker recovers the plaintext password offline and escalates to Domain Admin.
* **Detection & Prevention:** Migrate traditional service accounts to **gMSAs** (which use 240-byte random passwords); enforce 25+ character passwords on remaining SPN accounts; monitor Event ID `4769` for abnormal bursts of RC4-encrypted (`0x17`) service ticket requests.

### 17.4 AS-REP Roasting
* **How It Works:** By default, Kerberos requires **pre-authentication** (proving knowledge of the password before the KDC issues a TGT). If an administrator checks *"Do not require Kerberos preauthentication"* on a user account, an attacker can request a TGT for that user without knowing their password and crack the encrypted response material offline.
* **Security Impact:** Offline credential recovery without triggering account lockouts.
* **Detection & Prevention:** Audit all accounts to ensure *"Do not require Kerberos preauthentication"* is never enabled; monitor Event ID `4768` where `Pre-Authentication Type` is `0`.

### 17.5 Pass-the-Hash (PtH)
* **How It Works:** In the NTLM protocol, authentication proves knowledge of the user's **NT hash** rather than the plaintext password. If an attacker gains local administrator rights on a workstation and dumps cached NTLM password hashes from memory (LSASS), they can pass that hash directly to authenticate to other systems where that account has access—without ever needing to crack the plaintext password.
* **Security Impact:** Rapid lateral movement across workstations and servers sharing local administrator passwords.
* **Detection & Prevention:** Deploy **Windows LAPS** so every computer has a unique local admin password; enforce the **Tier Model** so privileged credentials are never cached on lower-tier machines; enable Windows Defender Credential Guard.

### 17.6 Pass-the-Ticket (PtT)
* **How It Works:** An attacker extracts valid Kerberos **TGTs** or **Service Tickets** from the memory of a compromised machine and injects them into their own session, impersonating the victim user across the network until the ticket expires.
* **Security Impact:** Seamless lateral movement and privilege escalation using legitimate Kerberos tickets.
* **Detection & Prevention:** Enable Credential Guard; enforce strict Tier isolation; monitor for Kerberos tickets being used from unexpected source IP addresses.

### 17.7 DCSync
* **How It Works:** Normally, Domain Controllers use the Directory Replication Service Remote Protocol (`MS-DRSR`) to synchronize password hashes with partner DCs. If an attacker compromises an account granted specific directory replication permissions (`DS-Replication-Get-Changes` and `DS-Replication-Get-Changes-All`), they can impersonate a Domain Controller and ask a real DC to replicate **every password hash in the entire domain** (including the `krbtgt` account) directly to their attack machine.
* **Security Impact:** Complete domain compromise without ever running code directly on a Domain Controller.
* **Detection & Prevention:** Strictly audit Access Control Lists on the domain root object to ensure *only* Domain Controllers possess replication permissions; monitor Event ID `4662` for replication GUID requests originating from non-DC IP addresses.

### 17.8 Golden Ticket Attack
* **How It Works:** If an attacker compromises the password hash of the **`krbtgt` account** (via DCSync or NTDS.dit theft), they possess the master signing key of the entire domain's KDC. Using this key, the attacker can forge fraudulent **Ticket Granting Tickets (TGTs)** offline for any real or fictitious user, embedding Domain Admin and Enterprise Admin SIDs inside the ticket, valid for years.
* **Security Impact:** Persistent, near-unstoppable administrative access across the entire domain/forest.
* **Detection & Prevention:** Protect Tier 0 rigorously; rotate the `krbtgt` password **twice** (waiting at least 10 hours between rotations so old tickets expire) if a Tier 0 compromise occurs; monitor for TGTs with abnormal lifetimes (>10 hours) or anomalies in Event ID `4769`.

### 17.9 Silver Ticket Attack
* **How It Works:** Similar to a Golden Ticket, except the attacker compromises the password hash of a specific **application or server account** (such as a SQL Server or file server) rather than `krbtgt`. The attacker then forges a **Service Ticket** directly for that specific server without communicating with a Domain Controller at all.
* **Security Impact:** Undetected administrative access to the compromised target server, bypassing KDC logging.
* **Detection & Prevention:** Use gMSAs for services; enable PAC validation on services; enforce strong host-level auditing on critical Tier 1 servers.

### 17.10 Group Policy Abuse
* **How It Works:** If an attacker gains write/modify permissions over a Group Policy Object linked to a sensitive OU (or the Domain root), they can edit the GPO to deploy a malicious scheduled task, add a rogue user to the local `Administrators` group, or execute malicious startup scripts on every computer governed by that GPO.
* **Security Impact:** Instant mass deployment of malware or privilege escalation across hundreds or thousands of domain machines.
* **Detection & Prevention:** Strictly restrict GPO edit permissions; audit `SYSVOL` modifications and directory changes (Event ID `5136`) on `groupPolicyContainer` objects.

### Summary of Essential Defensive Controls
* Enforce the **Principle of Least Privilege** and **Active Directory Tier Model**.
* Protect Tier 0 assets (Domain Controllers, `krbtgt`, AD CS) with Privileged Access Workstations (PAWs) and MFA.
* Deploy **gMSAs** and **Windows LAPS** to eliminate static, shared passwords.
* Restrict directory replication permissions strictly to Domain Controllers.
* Disable legacy protocols (NTLMv1, SMBv1, weak RC4 Kerberos ciphers).
* Enable comprehensive Windows Security Auditing and forward logs to a SIEM.

---

## 18. Active Directory Auditing and Event IDs

Windows Domain Controllers and member machines record detailed security telemetry in the **Windows Security Event Log**. Properly configuring Advanced Audit Policies and ingesting these events into a centralized Security Information and Event Management (SIEM) platform is vital for visibility.

### Essential Active Directory Security Event IDs

| Event ID | Category | Description & Security Significance |
| :--- | :--- | :--- |
| **4624** | Logon | **Successful logon:** Records user identity, Logon Type (e.g., Type 2 Interactive, Type 3 Network, Type 10 RDP), and source IP address. |
| **4625** | Logon | **Failed logon:** Critical for detecting password spraying, brute-force attempts, and misconfigured service accounts. |
| **4634** | Logoff | **Account logged off:** Marks the termination of an authenticated logon session. |
| **4648** | Logon | **Logon using explicit credentials:** Triggered when a user or process runs a command as another user (e.g., `runas` or scheduled tasks). |
| **4672** | Privilege Use | **Special privileges assigned to a new logon:** Indicates an account with administrative privileges (e.g., `SeDebugPrivilege`) just logged on. |
| **4720** | Account Mgmt | **User account created:** Tracks the creation of new accounts (helps spot unauthorized backdoor accounts). |
| **4722** | Account Mgmt | **User account enabled:** Alerts when a previously disabled account is reactivated. |
| **4723** | Account Mgmt | **Attempt to change an account password:** Logged when a user changes their own password. |
| **4724** | Account Mgmt | **Attempt to reset an account password:** Logged when an administrator resets someone else's password. |
| **4725** | Account Mgmt | **User account disabled:** Tracks account offboarding or suspension. |
| **4726** | Account Mgmt | **User account deleted:** Tracks permanent deletion of user objects. |
| **4728** | Group Mgmt | **Member added to a security-enabled global group:** High priority if the target group is `Domain Admins`. |
| **4729** | Group Mgmt | **Member removed from a security-enabled global group:** Tracks privilege removal. |
| **4732** | Group Mgmt | **Member added to a security-enabled local group:** Tracks additions to Domain Local groups or local `Administrators`. |
| **4733** | Group Mgmt | **Member removed from a security-enabled local group:** Tracks removals from local groups. |
| **4740** | Account Mgmt | **User account locked out:** Identifies the exact `Caller Computer Name` responsible for locking out an account. |
| **4756** | Group Mgmt | **Member added to a security-enabled universal group:** High priority if the target group is `Enterprise Admins` or `Schema Admins`. |
| **4757** | Group Mgmt | **Member removed from a security-enabled universal group:** Tracks removals from universal groups. |
| **4768** | Kerberos | **Kerberos Ticket Granting Ticket (TGT) requested:** Logs initial Kerberos authentication, encryption type, and pre-auth status. |
| **4769** | Kerberos | **Kerberos service ticket (TGS) requested:** Essential for detecting Kerberoasting spikes (`0x17` RC4 encryption). |
| **4771** | Kerberos | **Kerberos pre-authentication failed:** Equivalent to a failed password attempt in Kerberos; key indicator for password spraying. |
| **4776** | Credential Val | **NTLM credential validation:** Logged on a Domain Controller whenever legacy NTLM authentication is used. |
| **5136** | DS Access | **Directory object modified:** Tracks granular attribute-level changes to AD objects (such as GPO links or user attributes). |
| **5137** | DS Access | **Directory object created:** Logs creation of new directory objects when Directory Service Changes auditing is enabled. |
| **5141** | DS Access | **Directory object deleted:** Logs deletion of directory objects. |

### Why Auditing Matters Across Security and IT Roles
* **SOC Analysts:** Monitor real-time alerts generated by these Event IDs (e.g., an immediate alert whenever Event ID `4728` adds someone to `Domain Admins` or Event ID `4740` locks out a VIP executive).
* **Incident Responders:** Reconstruct the exact timeline of an intrusion—tracing which workstation an attacker compromised first (`4624`), how they moved laterally (`4648`), and which backdoor accounts they created (`4720`).
* **Threat Hunters:** Proactively query historical logs looking for subtle anomalies that bypass automated alerts, such as unusual `4769` service ticket encryption types or abnormal NTLM usage (`4776`).
* **Active Directory Administrators:** Diagnose operational outages, pinpoint which rogue laptop is locking out an employee's account (`4740`), and verify who modified an Organizational Unit or GPO (`5136`).

### Importance of Log Governance
* **Auditing Policies:** By default, Windows does not log detailed Directory Service Access (`5136`) or Kerberos Service Ticket (`4769`) events; administrators must explicitly enable Advanced Audit Policies via Group Policy.
* **Log Retention:** Domain Controllers generate massive volumes of security logs. Without adequate log sizing and archiving, local Security logs can overwrite themselves within hours, erasing forensic evidence.
* **Event Correlation & Centralized Monitoring:** Forwarding logs in real time to a centralized SIEM prevents attackers from covering their tracks by clearing local Event Logs on a Domain Controller and allows correlation across multiple DCs simultaneously.

---

## 19. Active Directory Backup and Recovery

### 19.1 Why Backup Is Important
Active Directory is a critical tier-zero infrastructure dependency. Hardware failures, ransomware attacks, accidental deletion of an entire Organizational Unit, or schema corruption can instantly halt business operations across the entire enterprise. Regular, tested backups ensure the business can survive catastrophic failures.

### 19.2 System State Backup
A **System State Backup** captures all operating system components required to restore a Domain Controller's identity and directory services:
* The Active Directory database (`NTDS.dit`) and its transaction log files.
* The `SYSVOL` directory structure.
* The Windows Registry and COM+ Class Registration database.
* Boot files and system files.
* Certificate Services database (if AD CS is installed on the server).

### 19.3 Authoritative Restore
An **Authoritative Restore** is used when an administrator **accidentally deletes or corrupts directory objects** (such as deleting the entire `Finance` OU), and that deletion has already replicated to all other Domain Controllers.
* **How It Works:** After restoring a System State backup onto an isolated Domain Controller (booted into Directory Services Restore Mode), the administrator marks the specific restored objects as **authoritative**. Windows artificially increments the objects' **Attribute Version Numbers** by `100,000` per day elapsed since the backup. When the DC comes back online, its higher version numbers overwrite the deletion across every other Domain Controller in the domain.

### 19.4 Non-Authoritative Restore
A **Non-Authoritative Restore** is the standard method used when **a single Domain Controller suffers hardware failure**, while other healthy Domain Controllers in the domain remain intact.
* **How It Works:** The administrator restores the System State backup onto the rebuilt Domain Controller. Because the restored data has older Update Sequence Numbers (USNs) than the surviving Domain Controllers, the restored DC simply pulls all recent changes that occurred since the backup was taken from its healthy replication partners.

### 19.5 Tombstone
When an object is deleted in Active Directory (without the AD Recycle Bin enabled), it is not immediately erased from the database. Instead, it is stripped of most of its attributes, moved to a hidden `Deleted Objects` container, and marked as a **Tombstone** (`isDeleted=TRUE`). 

The tombstone remains in the database for the **Tombstone Lifetime** (typically **180 days** in modern Windows Server forests) so that deletion updates have ample time to replicate to offline or remote Domain Controllers. Once the Tombstone Lifetime expires, a background process called **Garbage Collection** permanently purges the object from disk.

### 19.6 Active Directory Recycle Bin
The **Active Directory Recycle Bin** is an optional forest-wide feature that dramatically simplifies accidental object recovery. When enabled, deleted objects preserve **all of their attributes, group memberships, and linked values** in a `Deleted Objects` state during the Deleted Object Lifetime (default 180 days). Administrators can restore accidentally deleted users or OUs with all group memberships intact within seconds without rebooting a Domain Controller. *(Note: While immensely convenient, the AD Recycle Bin does not protect against ransomware, database corruption, or disaster recovery scenarios, and never replaces offline System State backups).*

### 19.7 Forest Recovery
**Forest Recovery** is the comprehensive, last-resort disaster recovery procedure executed when an entire Active Directory forest is rendered unusable—such as during a catastrophic ransomware attack that compromises every Domain Controller simultaneously. It involves isolating the network, restoring one healthy Domain Controller per domain from clean offline backups, cleaning up metadata for dead DCs, resetting the `krbtgt` password twice, and rebuilding remaining Domain Controllers from scratch.

---

## 20. Advanced Active Directory Concepts

### 20.1 Read-Only Domain Controller (RODC)
A **Read-Only Domain Controller (RODC)** is a specialized Domain Controller introduced in Windows Server 2008 designed for **physically insecure remote locations** (such as retail stores, construction sites, or small branch offices lacking dedicated locked server rooms).

Key architectural characteristics include:
* **Read-Only Database:** Holds a complete copy of `NTDS.dit`, but **cannot accept direct write changes**. Any password change or directory edit must be forwarded to a writable Hub Domain Controller.
* **Unidirectional Replication:** Replication flows strictly *inbound* from writable DCs to the RODC—never outbound—preventing a compromised RODC from injecting malicious changes into the rest of the forest.
* **Credential Caching Controls & Password Replication Policy (PRP):** By default, an RODC **stores zero user or computer passwords** in its database. Administrators configure a **Password Replication Policy (PRP)** explicitly listing which specific branch-office users are permitted to have their credentials cached locally on the RODC so they can log on even if the WAN link goes down. If an RODC is physically stolen, administrators immediately know exactly which subset of passwords were cached and need resetting.
* **Administrator Role Separation:** Allows a local branch technician to be delegated local administrative rights over the RODC server hardware to perform maintenance without granting them Domain Admin privileges.

### 20.2 Functional Levels
**Active Directory Functional Levels** act as version locks that determine which advanced Active Directory features are available and which older versions of Windows Server are permitted to run as Domain Controllers.

* **Domain Functional Level (DFL):** Controls features scoped to a single domain (such as Fine-Grained Password Policies or DFSR SYSVOL replication). Every Domain Controller in that domain must run at least the Windows Server version matching the DFL.
* **Forest Functional Level (FFL):** Controls features scoped across the entire forest (such as the Active Directory Recycle Bin or Privileged Access Management). Every domain in the forest must be at a DFL equal to or higher than the FFL.
* **Compatibility & Feature Availability:** Raising a functional level unlocks modern security and administrative capabilities, but typically cannot be rolled back once raised (with very few exceptions).

### 20.3 Active Directory Certificate Services (AD CS)
**Active Directory Certificate Services (AD CS)** is a separate Windows Server role that provides an internal enterprise **Public Key Infrastructure (PKI)**. While separate from AD DS, AD CS integrates tightly with Active Directory to issue, manage, and revoke X.509 digital certificates for users, computers, and network devices.

Common uses of AD CS include:
* **Smart Card and Certificate-Based Authentication:** Replacing passwords with cryptographic certificates for user logons.
* **Wi-Fi (802.1X) and VPN Authentication:** Ensuring only domain-issued laptops with valid machine certificates can connect to corporate wireless or VPN networks.
* **LDAPS and Internal HTTPS Encryption:** Securing internal web applications and LDAP traffic with trusted internal TLS certificates.
* **Code Signing and Document Encryption:** Signing internal PowerShell scripts and encrypting sensitive emails (S/MIME).

### 20.4 LDAP
The **Lightweight Directory Access Protocol (LDAP)** is an open, industry-standard application protocol used by clients and applications to query, read, and modify directory services over TCP/IP. Active Directory uses LDAP (on **TCP/UDP Port 389**) as its primary programmatic interface for directory searches and object management.

Core LDAP operations include:
* **Bind:** Authenticating the client session to the directory server.
* **Search:** Querying the directory using filters (e.g., `(&(objectClass=user)(department=IT))`).
* **Compare:** Checking whether an object holds a specific attribute value.
* **Add / Modify / Delete:** Creating, updating, or removing directory objects.

### 20.5 LDAPS
**LDAP over SSL/TLS (LDAPS)** wraps standard LDAP traffic inside an encrypted TLS tunnel (operating on **TCP Port 636**), protecting sensitive directory queries and simple-bind credentials from network eavesdropping and man-in-the-middle tampering.

### 20.6 Distinguished Name (DN)
A **Distinguished Name (DN)** is a unique, hierarchical path string that identifies the exact location of an object within the Active Directory tree—much like a full file path (`C:\Users\Kashif\file.txt`), except written in reverse order from the specific object up to the root domain.

* **Example:** `CN=Kashif,OU=IT,DC=kashiflab,DC=local`
  * **`CN` (Common Name):** Identifies the specific leaf object or standard container (`CN=Kashif`).
  * **`OU` (Organizational Unit):** Identifies the Organizational Unit holding the object (`OU=IT`).
  * **`DC` (Domain Component):** Identifies the DNS components of the domain name (`DC=kashiflab,DC=local`).

### 20.7 Object GUID
An **Object GUID (Globally Unique Identifier)** is a permanent, 128-bit hexadecimal value (`objectGUID` attribute) assigned to every Active Directory object upon creation. Unlike a Distinguished Name (which changes if a user is moved to a different OU) or a SID (which changes if a user is migrated to a different domain), an **Object GUID never changes** for the entire lifetime of the object.

### 20.8 SID and RID
* **SID (Security Identifier):** Uniquely identifies a security principal across the enterprise and is embedded inside Access Control Lists (ACLs) and Access Tokens.
* **RID (Relative Identifier):** The final numeric segment of a SID (e.g., `500` for the built-in Administrator, `502` for `krbtgt`, or `1105` for a standard user) that uniquely distinguishes an individual account within its home domain.

### 20.9 NTDS.dit
**`NTDS.dit`** (*New Technology Directory Services Directory Information Tree*) is the physical file on a Domain Controller's hard drive (located by default in `C:\Windows\NTDS\ntds.dit`) that stores the entire Active Directory database—including all user accounts, computer accounts, groups, schema definitions, and password hashes.

### 20.10 Extensible Storage Engine (ESE)
The **Extensible Storage Engine (ESE)** (also known as JET Blue) is the high-performance, indexed sequential access method (ISAM) database engine developed by Microsoft that powers `NTDS.dit`. ESE uses write-ahead transaction logging (`edb.log` files) to guarantee database integrity and rapid crash recovery even if a Domain Controller loses power unexpectedly.

---

## 21. Important Active Directory Ports

Seamless communication between domain-joined clients, member servers, and Domain Controllers depends on specific network ports remaining open across internal firewalls and VLANs.

| Service / Protocol | Port Number | Transport Protocol | Role & Dependency in Active Directory |
| :--- | :--- | :--- | :--- |
| **DNS** | `53` | TCP / UDP | Resolves hostnames and queries SRV records to locate Domain Controllers. |
| **Kerberos** | `88` | TCP / UDP | Handles initial TGT authentication (`AS`) and Service Ticket issuance (`TGS`). |
| **NTP / W32Time** | `123` | UDP | Synchronizes system clocks across domain clients and DCs (mandatory for Kerberos). |
| **RPC Endpoint Mapper** | `135` | TCP | Directs clients to the dynamic high TCP ports used by Active Directory replication and management services. |
| **LDAP** | `389` | TCP / UDP | Handles directory searches, object updates, and DC Locator LDAP pings (`CLDAP`). |
| **SMB** | `445` | TCP | Provides access to `SYSVOL` and `NETLOGON` shares for Group Policy downloads and logon scripts. |
| **Kerberos Password Change** | `464` | TCP / UDP | Enables domain users and computers to securely change or reset passwords. |
| **LDAPS** | `636` | TCP | Encrypts LDAP directory traffic using SSL/TLS. |
| **Global Catalog (GC)** | `3268` | TCP | Handles forest-wide directory searches and UPN resolution against Global Catalog servers. |
| **Global Catalog over TLS** | `3269` | TCP | Encrypts Global Catalog queries using SSL/TLS. |
| **Dynamic RPC** | `49152–65535` | TCP | Ephemeral high port range used for Active Directory replication, LSA, SAM, and Netlogon RPC calls. |

> **Architecture Note:** Exact firewall rules depend on the Windows Server version (older Windows Server 2003 systems used ports `1025–5000` for Dynamic RPC, whereas Windows Server 2008 and newer use `49152–65535`), network segmentation, and whether optional services like AD CS or DHCP are co-hosted.

---

## 22. Active Directory Troubleshooting Concepts

When troubleshooting Active Directory issues, methodical diagnosis relies on understanding the underlying architectural dependencies—most notably **DNS**, **Time Synchronization**, and **Replication**.

### 22.1 DNS Problems
Because DNS is the foundation of Active Directory service location, misconfigured DNS settings (such as pointing a domain client to a public ISP DNS server like `8.8.8.8` instead of an internal Domain Controller) cause immediate systemic symptoms:
* **Domain Controllers cannot be located:** Clients fail to find SRV records via the DC Locator.
* **Domain logons fail:** Users receive *"There are currently no logon servers available to service the logon request"* or slow logons falling back to cached credentials.
* **Domain joining fails:** Attempting to join a new PC to `kashiflab.local` fails with *"An Active Directory Domain Controller (AD DC) for the domain could not be contacted."*
* **Group Policy processing fails:** Clients cannot locate a DC to download GPO templates from `SYSVOL`.

### 22.2 Authentication Problems
Authentication failures prevent users or services from verifying their identity:
* **Incorrect credentials:** Typos, expired passwords, or disabled accounts.
* **Kerberos ticket failures:** Duplicate or missing Service Principal Names (SPNs) causing Kerberos to fail or fall back to NTLM.
* **Time synchronization problems:** If a client's system clock drifts more than **5 minutes** away from the Domain Controller's clock, Kerberos rejects authentication with `KRB_AP_ERR_SKEW` (clock skew too great) to prevent replay attacks.
* **Account lockouts:** Users blocked from logging on after exceeding the Account Lockout Threshold.
* **NTLM compatibility issues:** Legacy applications failing when NTLM authentication is restricted by security policies.

### 22.3 Replication Problems
Replication failures occur when Domain Controllers lose synchronization (often due to DNS errors, expired tombstone lifetimes, or firewall blocks):
* **Inconsistent directory data:** A new user created on `DC01` does not appear when an administrator opens Active Directory Users and Computers connected to `DC02`.
* **Unsynchronized changes:** Group membership updates or OU moves take hours to appear—or never arrive.
* **Inconsistent authentication behavior:** A user's new password works when authenticating against `DC01` but fails when authenticating against `DC03`.

### 22.4 Group Policy Problems
Group Policy issues prevent desired configurations from reaching target endpoints:
* **Policies are not applied:** Caused by broken `SYSVOL` replication (DFSR errors), unreachable Domain Controllers, or DNS failures.
* **Users receive incorrect settings:** Caused by misunderstanding **LSDOU precedence**, accidental **Block Inheritance** flags, or **Enforced** parent GPOs overriding child OU settings.
* **Computer restrictions are not enforced:** Caused by linking a User Configuration GPO to an OU containing only Computer objects (or vice versa), or improper Security/WMI filtering.

### 22.5 Account Lockout Problems
Repeated, mysterious account lockouts for legitimate users are one of the most common helpdesk escalations and are almost always caused by **automated processes caching an old password** after the user changes their password:
* **Incorrect saved credentials:** Old passwords stored inside Windows **Credential Manager** or mapped network drives configured to reconnect using saved credentials.
* **Old passwords stored in Windows Services:** Services configured to run under a user's domain account rather than a Managed Service Account.
* **Scheduled tasks using outdated credentials:** Automated tasks running under a user's account with a cached old password.
* **Mobile devices / disconnected sessions:** Smartphones trying to sync corporate email with an old password, or disconnected Remote Desktop (RDP) sessions still open on a jump server.

---

## 23. Responsibilities of an Active Directory Administrator

An Active Directory administrator serves as the custodian of the organization's core identity and access infrastructure. Daily and strategic responsibilities include:

* **User Lifecycle Management:** Onboarding new hires, modifying role attributes, and promptly disabling/offboarding departing employees.
* **Computer Account Management:** Maintaining domain-joined workstations and servers and purging stale, inactive computer accounts.
* **Group & Access Governance:** Implementing Role-Based Access Control (AGDLP) and regularly auditing group memberships.
* **Organizational Unit Maintenance:** Designing and maintaining a clean, scalable OU structure supporting least-privilege delegation.
* **Group Policy Administration:** Creating, testing, documenting, and troubleshooting GPOs across computer and user baselines.
* **Domain Controller Health Monitoring:** Tracking CPU, memory, disk space (`NTDS.dit` and `SYSVOL` drives), and core service availability.
* **DNS & DHCP Maintenance:** Ensuring Active Directory-integrated DNS zones, reverse zones, scavenging, and authorized DHCP scopes remain healthy.
* **Replication Monitoring:** Regularly verifying intra-site and inter-site replication health across all Domain Controllers and FSMO role holders.
* **Privileged Account Protection:** Enforcing the Tier Model, MFA, PAWs, and tight controls over Domain/Enterprise Admins.
* **Security Event Auditing:** Reviewing SIEM alerts and security logs for suspicious authentication, lockouts, and directory modifications.
* **Backup & Disaster Recovery Readiness:** Verifying daily System State backups and periodically testing recovery procedures.
* **Incident Investigation:** Diagnosing authentication failures, GPO misfires, and account lockout sources.
* **Security Hardening & Patching:** Applying monthly Windows Server security updates and disabling obsolete protocols.

---

## 24. Important Comparisons

### 24.1 Active Directory vs LDAP
Beginners frequently confuse **Active Directory** and **LDAP** as competing products, when in reality one is a **product** and the other is a **protocol** used to talk to that product.

| Aspect | Active Directory (AD DS) | LDAP |
| :--- | :--- | :--- |
| **Definition** | A full-featured **directory service implementation** developed by Microsoft. | An open, vendor-neutral **directory access protocol** (RFC 4511). |
| **Primary Role** | Stores, replicates, secures, and manages directory objects, policies, and identities. | Defines the rules and messages clients use to query and modify a directory over TCP/IP. |
| **Authentication** | Provides enterprise authentication via Kerberos and NTLM. | Supports simple/SASL binds, but relies on the underlying directory to validate credentials. |
| **Ecosystem** | Proprietary to Microsoft Windows Server. | Supported across Windows AD, OpenLDAP, FreeIPA, Red Hat Directory Server, and macOS Open Directory. |
| **Management Features** | Includes Group Policy, multi-master replication, FSMO roles, and Kerberos KDC. | Provides purely directory read/write/search operations; has no concept of Group Policy. |

### 24.2 AD DS vs Microsoft Entra ID
**Microsoft Entra ID** (formerly known as **Azure Active Directory**) is Microsoft's cloud-based Identity and Access Management (IAM) service. Despite sharing the historical "Active Directory" name, Entra ID is **not** a cloud-hosted version of AD DS—it is a fundamentally different, modern cloud architecture designed for SaaS applications and mobile devices.

| Feature | Active Directory Domain Services (AD DS) | Microsoft Entra ID (formerly Azure AD) |
| :--- | :--- | :--- |
| **Deployment Model** | Traditionally on-premises Windows Servers (or IaaS VMs). | Multi-tenant, cloud-native SaaS service hosted by Microsoft. |
| **Core Protocols** | Kerberos, LDAP, NTLM, SMB, DNS. | REST APIs, OAuth 2.0, OpenID Connect (OIDC), SAML 2.0, WS-Federation. |
| **Hierarchy Structure** | Hierarchical Forests, Trees, Domains, and Organizational Units (OUs). | Flat cloud **Tenants** organized using Administrative Units and Groups (no OUs or Forests). |
| **Device Management** | Native **Group Policy Objects (GPOs)** and domain joins. | Cloud MDM solutions like **Microsoft Intune** and Entra Join. |
| **Primary Purpose** | Managing on-premises Windows networks, file servers, and internal legacy apps. | Managing cloud identities, Microsoft 365, SaaS apps, Conditional Access, and Zero Trust MFA. |

*(Note: Most enterprise organizations operate a **Hybrid Identity** model, running on-premises AD DS and synchronizing identities to Microsoft Entra ID using **Microsoft Entra Connect**).*

### 24.3 Active Directory vs Samba Active Directory
**Samba** is an open-source software suite that provides seamless file, print, and SMB interoperability between Linux/UNIX systems and Windows clients. Since Samba 4.0, Samba also includes an open-source implementation of an **Active Directory-compatible Domain Controller**.

| Aspect | Microsoft Active Directory (AD DS) | Samba Active Directory |
| :--- | :--- | :--- |
| **Platform** | Proprietary; runs exclusively on **Microsoft Windows Server**. | Open-source (GPLv3); runs on **Linux, FreeBSD, and UNIX** systems. |
| **Compatibility** | The authoritative reference implementation of Active Directory. | Replicates Windows Server 2008 R2 / 2012 R2 / 2016 functional levels (with ongoing updates). |
| **Administration** | Managed natively via Windows RSAT tools, PowerShell `ActiveDirectory` module, and Windows Admin Center. | Managed via Linux CLI (`samba-tool`) as well as standard Windows RSAT tools (ADUC, GPMC) connected remotely. |
| **Protocol Support** | Full native support for Kerberos, LDAP, SMB3, RPC, DFSR, and AD CS. | Implements MIT/Heimdal Kerberos, LDAP, SMB, and RPC; lacks native DFSR (requires `rsync`/`csync2` workarounds for `SYSVOL`). |
| **Common Use Cases** | Enterprise networks of all sizes requiring full Microsoft support, complex multi-forest trusts, and modern Windows Server features. | Small-to-medium Linux-centric organizations, budget-conscious deployments, or educational labs avoiding Windows Server licensing costs. |

### 24.4 Domain vs Workgroup
* **Centralized Identity Management:** In a **Domain**, user accounts and passwords are stored once in a central Active Directory database, providing Single Sign-On across all computers. In a **Workgroup**, every computer maintains its own isolated local account database, forcing users to manage separate logins per machine.
* **Authentication:** In a **Domain**, authentication is handled centrally by Domain Controllers using Kerberos tickets. In a **Workgroup**, each individual computer authenticates logons locally using its own Security Accounts Manager (SAM) database.
* **Security Policy:** In a **Domain**, administrators push uniform security rules, password policies, and software configurations automatically via Group Policy Objects (GPOs). In a **Workgroup**, security settings must be configured manually one machine at a time.
* **Administration & Scalability:** A **Workgroup** is practical only for tiny peer-to-peer networks (under 10–15 devices) due to high manual overhead, whereas a **Domain** is engineered to scale effortlessly to hundreds of thousands of users and endpoints with centralized auditing and delegated administration.

---

# PART C - HARDENING, TROUBLESHOOTING AND PRACTICE

---

## 25. Hardening Checklist

### 25.1 What Is Hardening?
**Hardening** means making a system **harder to attack** by removing what is not needed and tightening what stays. A fresh Windows Server installation is built to be *easy to use*, not *as secure as possible*. Hardening closes that gap.

### 25.2 Five Core Principles

| Principle | Meaning | Simple Example |
| :--- | :--- | :--- |
| **Least privilege** | Give only the access needed, nothing extra | A helpdesk user can reset passwords, but is not a Domain Admin |
| **Defense in depth** | Use many layers so one failure is not fatal | Firewall + passwords + auditing + backups |
| **Reduce attack surface** | Remove unused services, ports and software | Disable SMBv1 and the Print Spooler on the DC |
| **Patch regularly** | Updates fix known holes | Monthly Windows Updates |
| **Separate duties** | Admin accounts are only for admin work | Do not read email or browse the web as a Domain Admin |

```mermaid
graph TD
    A["Layer 1: Physical and VM security"] --> B["Layer 2: Network firewall and segmentation"]
    B --> C["Layer 3: Patched and hardened OS"]
    C --> D["Layer 4: Strong accounts, MFA, least privilege"]
    D --> E["Layer 5: Group Policy security baseline"]
    E --> F["Layer 6: Auditing, logging and alerting"]
    F --> G["Layer 7: Tested backups and recovery"]
```

### 25.3 Hardening Checklist for Our Lab
Tick each item as you complete it. The "How" column shows a command or place to do it.

| # | Area | Action | Why | How |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **Accounts** | Use a separate admin account for admin work | Limits damage if a daily account is stolen | Create `ali.admin` in an Admin OU |
| 2 | **Accounts** | Keep Domain Admins group very small | Fewer powerful targets | `Get-ADGroupMember "Domain Admins"` |
| 3 | **Accounts** | Disable accounts nobody uses | Old accounts are easy entry points | `Disable-ADAccount -Identity user` |
| 4 | **Passwords** | Minimum length 12 or more, complexity on | Stops easy guessing | GPO: Account Policies |
| 5 | **Passwords** | Account lockout (about 5 attempts) | Slows password-guessing | GPO: Account Lockout Policy |
| 6 | **Passwords** | Use LAPS for local admin passwords | Every PC gets a different admin password | Windows LAPS |
| 7 | **Network** | Keep Windows Defender Firewall **on** | Blocks unwanted connections | `Get-NetFirewallProfile` |
| 8 | **Network** | Disable SMBv1 | Old, insecure file-sharing protocol | `Set-SmbServerConfiguration -EnableSMB1Protocol $false` |
| 9 | **Network** | Require SMB and LDAP signing | Stops tampering on the wire | GPO: Security Options |
| 10 | **Network** | Restrict RDP to a specific group, use NLA | Remote Desktop is a favorite target | System Properties, Remote |
| 11 | **DC** | Do not browse the web or read email on a DC | The DC is the "keys to the kingdom" | Policy and habit |
| 12 | **DC** | Disable Print Spooler on DCs | A DC does not need to print | `Stop-Service Spooler; Set-Service Spooler -StartupType Disabled` |
| 13 | **DC** | Remove roles and software you do not need | Smaller attack surface | Server Manager |
| 14 | **Legacy** | Limit NTLM, prefer Kerberos | NTLM is weaker | GPO: Restrict NTLM |
| 15 | **Time** | Keep time accurate (PDC Emulator is the source) | Kerberos breaks with more than 5 minutes difference | `w32tm /query /status` |
| 16 | **Patching** | Install Windows Updates on a schedule | Closes known vulnerabilities | Windows Update |
| 17 | **Recovery** | Enable the AD Recycle Bin | Undo accidental deletions | `Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target kashiflab.local` |
| 18 | **Recovery** | Take System State backups and test restores | Backups never tested are only hopes | `wbadmin start systemstatebackup -backupTarget:E:` |
| 19 | **Auditing** | Turn on Advanced Audit Policy | You cannot investigate what you did not log | GPO: Advanced Audit Policy |
| 20 | **Auditing** | Make the Security log larger, send logs to a SIEM | Attackers may clear local logs | Event Viewer, Wazuh |
| 21 | **Protection** | Put high-value admins in the **Protected Users** group | Blocks weak credential methods for them | `Add-ADGroupMember "Protected Users" -Members ali.admin` |
| 22 | **DSRM** | Store the Directory Services Restore Mode password safely | Needed for AD recovery | Password vault |

> **How to explain this to your teacher:** "I hardened the lab in three groups: identity (accounts and passwords), network (firewall, SMB, RDP) and visibility (auditing and backups)."

### 25.4 Check Your Work
Run these on DC01 to prove your hardening to others (and to take screenshots):

```powershell
# Is SMBv1 off?
Get-SmbServerConfiguration | Select EnableSMB1Protocol

# Is the firewall on for all profiles?
Get-NetFirewallProfile | Select Name, Enabled

# Who is in Domain Admins?
Get-ADGroupMember "Domain Admins" | Select Name, SamAccountName

# Is the audit policy active?
auditpol /get /category:*

# Is the Recycle Bin enabled?
Get-ADOptionalFeature -Filter 'Name -like "Recycle*"' | Select Name, EnabledScopes
```

---

## 26. Troubleshooting Method and Commands

### 26.1 A Method That Works for Almost Every Problem
Good troubleshooting is **not guessing**. It is testing one step at a time, from the bottom up.

```mermaid
flowchart TD
    S["Problem reported"] --> D["1. Define it: what, who, since when?"]
    D --> N{"2. Can the PC reach<br/>its own IP and the gateway or DC by IP?"}
    N -- No --> N1["Fix network: cable, adapter, IP, mask, VM network mode"]
    N -- Yes --> R{"3. Does the name resolve?<br/>nslookup dc01.kashiflab.local"}
    R -- No --> R1["Fix DNS: client DNS must be the DC"]
    R -- Yes --> P{"4. Is the service port open?<br/>Test-NetConnection DC -Port 389"}
    P -- No --> P1["Fix firewall or stopped service"]
    P -- Yes --> A{"5. Do login, time and permissions work?"}
    A -- No --> A1["Check time, account lockout, group membership, GPO"]
    A -- Yes --> L["6. Read the Event Viewer logs"]
    N1 --> V["7. Retest and document the fix"]
    R1 --> V
    P1 --> V
    A1 --> V
    L --> V
```

**Golden rules:**
1. **Change one thing at a time**, then retest.
2. **Start simple:** cable and IP first, advanced settings last.
3. **Read the error message carefully.** It often tells you the answer.
4. **Write down** what you tried and what fixed it.

### 26.2 Network Commands

| Command | What It Does | What to Look For |
| :--- | :--- | :--- |
| `ipconfig /all` | Shows IP, mask, gateway, DNS, DHCP details | Correct IP? DNS = DC? `169.254.x.x` means DHCP failed |
| `ipconfig /release` then `/renew` | Drops and re-requests a DHCP address | Did you get an address from the right scope? |
| `ipconfig /flushdns` | Clears the local DNS cache | Use after changing DNS records |
| `ipconfig /registerdns` | Re-registers the PC's name in DNS | Fixes missing A records |
| `ping 192.168.10.10` | Tests reachability by **IP** | Reply = network path works |
| `ping dc01.kashiflab.local` | Tests reachability by **name** | IP works but name fails = DNS problem |
| `tracert 192.168.10.10` | Shows each hop on the path | Where does it stop? |
| `arp -a` | Shows IP-to-MAC table | Same MAC for two IPs can mean a conflict |
| `netstat -ano` | Shows open ports and connections | Is the service listening? |
| `Test-NetConnection dc01 -Port 389` | Tests a **specific port** | `TcpTestSucceeded : True` means open |

### 26.3 DNS Commands

| Command | What It Does | What to Look For |
| :--- | :--- | :--- |
| `nslookup kashiflab.local` | Asks DNS for the domain | Should return the DC's IP |
| `nslookup dc01.kashiflab.local` | Looks up a host | Correct IP returned? |
| `nslookup -type=SRV _ldap._tcp.dc._msdcs.kashiflab.local` | Looks for the **SRV** records AD needs | If empty, clients cannot find the DC |
| `Resolve-DnsName dc01.kashiflab.local` | PowerShell DNS lookup | Same as above, nicer output |
| `dcdiag /test:dns` | Full DNS health test for the DC | All tests should say `passed` |

### 26.4 Active Directory Commands

| Command | What It Does | What to Look For |
| :--- | :--- | :--- |
| `dcdiag` | General health check of the Domain Controller | Any line saying `failed` |
| `dcdiag /v` | Same, with full detail | Read the failed test's explanation |
| `repadmin /replsummary` | Summary of replication between DCs | `fails` column should be 0 |
| `repadmin /showrepl` | Detailed replication status | Last success time |
| `nltest /dsgetdc:kashiflab.local` | Which DC is this client using? | Does it find a DC and the right site? |
| `nltest /sc_verify:kashiflab.local` | Checks the PC's secure channel with the domain | Success means trust is fine |
| `Test-ComputerSecureChannel -Repair` | Repairs a broken "trust relationship" | Returns `True` when fixed |
| `klist` | Shows your Kerberos tickets | TGT present and not expired? |
| `klist purge` | Deletes cached tickets | Use after group membership changes |
| `w32tm /query /status` | Shows time source and sync status | Source = the DC? Offset small? |
| `w32tm /resync` | Forces a time sync | Fixes Kerberos clock-skew errors |
| `whoami /groups` | Shows your current group memberships | Is the expected group listed? |
| `Get-ADUser ali.khan -Properties LockedOut` | Checks if an account is locked | `LockedOut : True` |
| `Unlock-ADAccount ali.khan` | Unlocks the account | Account works again |

### 26.5 Group Policy Commands

| Command | What It Does | What to Look For |
| :--- | :--- | :--- |
| `gpupdate /force` | Refreshes Group Policy now | No errors shown |
| `gpresult /r` | Lists the GPOs applied to the user and computer | Is your GPO in "Applied"? |
| `gpresult /h report.html` | Full HTML report | Shows the **winning** GPO for each setting |
| `Get-GPO -All` | Lists all GPOs in the domain | Status enabled? |

### 26.6 File Share and Permission Commands

| Command | What It Does | What to Look For |
| :--- | :--- | :--- |
| `Get-SmbShare` | Lists shares on the server | Does the share exist? |
| `Get-SmbShareAccess -Name Company` | Shows **share** permissions | Who has Change or Full? |
| `icacls C:\Shares\Company` | Shows **NTFS** permissions | Does the group have Modify? |
| `net use` | Lists mapped drives on the client | Is `S:` connected? |
| `Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625} -MaxEvents 5` | Latest failed logins | Which account and which source computer? |

### 26.7 Problem Table (Symptom to Cause to Fix)

| Symptom | Most Likely Cause | How to Confirm | Fix |
| :--- | :--- | :--- | :--- |
| **Cannot join the domain** | Client DNS is not the DC | `ipconfig /all`, `nslookup kashiflab.local` | Set the client DNS to `192.168.10.10` |
| **"Domain controller could not be contacted"** | DNS or wrong VM network | `ping` the DC by IP | Put both VMs on the same internal network |
| **Kerberos or login errors** | Clock difference over 5 minutes | `w32tm /query /status` | `w32tm /resync` |
| **"Trust relationship failed"** | Broken computer secure channel | `nltest /sc_verify:kashiflab.local` | `Test-ComputerSecureChannel -Repair` |
| **GPO not applying** | Wrong OU, filtered, or not refreshed | `gpresult /r` | Fix link, `gpupdate /force` |
| **Cannot open a share** | Share or NTFS denies | Check both layers | Fix the **stricter** layer |
| **PC shows `169.254.x.x`** | Cannot reach DHCP | `ipconfig /all` | Check DHCP service, scope and network mode |
| **Account keeps locking** | Old password saved somewhere | Event 4740 shows the caller computer | Clear Credential Manager, mapped drives, services |
| **Very slow logon** | DNS wrong or too many GPOs | Time the logon, check DNS | Fix DNS, simplify GPOs |
| **Changes do not appear on another DC** | Replication problem | `repadmin /replsummary` | Fix DNS and connectivity first |

---

## 27. Common Conflicts and How to Resolve Them

A **conflict** happens when two things try to use or define the same thing. Conflicts are one of the most common causes of "mystery" problems.

### 27.1 IP Address Conflict
* **What it is:** Two devices have the **same IP address**.
* **Typical cause:** A device was given a static IP that is also inside the DHCP range, so DHCP later gave the same address to another device.
* **Symptoms:** Windows shows "There is an IP address conflict". Connections drop on and off. `arp -a` shows two MACs for one IP.
* **Fix:**
  1. Find the duplicate with `arp -a` or `ipconfig /all`.
  2. Keep static addresses **outside** the DHCP scope (ours: static `.1`-`.99`, DHCP `.100`-`.200`).
  3. Use **DHCP exclusions** or **reservations** for important devices.

### 27.2 Rogue DHCP Server
* **What it is:** An **unauthorized** DHCP server hands out wrong addresses, DNS servers or gateways.
* **Typical cause:** Someone plugs in a home router, or a VM has its own DHCP service switched on.
* **Symptoms:** Clients get `192.168.1.x` addresses instead of `192.168.10.x`, cannot find the domain, or are secretly pointed to a malicious DNS server.
* **Fix:**
  1. Run `ipconfig /all` and read the **DHCP Server** line to find who answered.
  2. Switch off or unplug the rogue device.
  3. Windows DHCP servers must be **authorized in AD**, which stops rogue *Windows* DHCP servers. For routers and Linux boxes, use **DHCP snooping** on managed switches.

```mermaid
sequenceDiagram
    participant C as New Client
    participant G as Real DHCP (DC01)
    participant R as Rogue DHCP (unknown router)

    C->>G: DHCPDISCOVER (broadcast to everyone)
    C->>R: DHCPDISCOVER (same broadcast)
    R-->>C: OFFER: IP 192.168.1.50, DNS 8.8.8.8 (wrong)
    G-->>C: OFFER: IP 192.168.10.101, DNS 192.168.10.10 (correct)
    Note over C: The client usually takes the first offer it receives
    C->>R: REQUEST (accepts the wrong offer)
    Note over C: Cannot find the domain, because DNS is wrong
```

### 27.3 DNS Conflict
* **What it is:** The client uses the **wrong DNS server**, often a public one like `8.8.8.8`.
* **Symptoms:** The domain cannot be found, the join fails, and logons are slow.
* **Fix:** In a domain, clients use **only** the Domain Controller's DNS. Add `8.8.8.8` as a **forwarder on the DC**, never on the client.

### 27.4 Duplicate Computer Name
* **What it is:** Two machines have the same name (often after cloning a VM).
* **Symptoms:** The second machine fails to join, or the first one suddenly loses its domain trust.
* **Fix:** Give every machine a unique name **before** joining. After a clone, rename it first.

### 27.5 Duplicate SID (Cloned Machines)
* **What it is:** A **SID** (Security Identifier) is meant to be unique. Copying a VM without preparing it can leave two machines with the same local identity.
* **Why it matters:** Cloned machines can share names, secure-channel secrets and local accounts. This causes strange domain and permission behavior.
* **Fix:**
  1. **Best practice:** Run **Sysprep** before cloning a Windows VM, or just install a fresh VM.
  2. Never clone a *Domain Controller* by copying its disk.
* **Snapshot warning for DCs:** Reverting a DC to an older snapshot makes its AD database go **back in time**. With only **one** DC (our lab) this is safe. With **two or more** DCs it can cause **USN rollback**, which breaks replication. Hyper-V and VMware have a safety feature (VM-Generation ID) for this, but VirtualBox does not offer it, so avoid reverting snapshots on a DC in multi-DC labs.

### 27.6 Share Permission vs NTFS Permission Conflict
* **What it is:** The share layer and the NTFS layer say different things.
* **Rule:** The **most restrictive** result wins.

| Share Permission | NTFS Permission | User Gets |
| :--- | :--- | :--- |
| Full Control | Read | **Read** |
| Read | Modify | **Read** |
| Change | Modify | **Modify** (Change and Modify are equal) |
| Change | No access | **No access** |

* **Best practice:** Set the share to *Change* for the group, then control the real access with **NTFS** permissions.
* **Tool:** In folder properties, **Security**, **Advanced**, **Effective Access** shows the final result for any user.

### 27.7 Permission Conflict Between Groups
* **What it is:** A user is in several groups with different rights.
* **Rules:**
  1. Allow permissions from all groups are **added together**.
  2. An explicit **Deny** beats any Allow.
  3. Remember the user's token is built **at logon**. After adding someone to a group, they must **log off and on** (or run `klist purge`).

### 27.8 Group Policy Conflict
* **What it is:** Two GPOs set the **same setting differently**.
* **Rule:** **LSDOU** order, and the **last one processed wins**. A GPO marked **Enforced** wins over everything below it.
* **Fix:**
  1. Run `gpresult /h report.html` and look for the **Winning GPO**.
  2. Check **link order** (the lowest number has the highest priority).
  3. Check **Block Inheritance** and **Enforced** flags.
  4. Use clear GPO names, one purpose per GPO.

### 27.9 Time Conflict
* **What it is:** Clocks differ by more than **5 minutes**.
* **Symptoms:** Kerberos errors, failed logons, or "clock skew" messages.
* **Fix:** Keep the **PDC Emulator** (our DC01) as the time source. Run `w32tm /resync` on clients. Check the VM time zone and host time.

### 27.10 Replication Conflict
* **What it is:** Two admins change the same attribute on two DCs before replication finishes.
* **How AD resolves it:** The highest **version number** wins, then the latest **timestamp**, then the higher **invocation ID** (see [Section 11.6](#116-core-replication-concepts)).
* **Prevention:** Make changes on one DC when possible (for example the PDC Emulator for GPOs).

### 27.11 Quick Conflict Summary

| Conflict | Detect With | Fix |
| :--- | :--- | :--- |
| IP address | `arp -a` | Exclusions, reservations, separate static range |
| Rogue DHCP | `ipconfig /all` (DHCP Server line) | Remove it, authorize only the real server, DHCP snooping |
| DNS | `ipconfig /all` | Client DNS = DC only, public DNS as a forwarder |
| Computer name | Join error | Rename before joining |
| Duplicate SID | Strange trust errors after cloning | Sysprep or reinstall |
| Share vs NTFS | Effective Access tab | Stricter layer wins, so fix that layer |
| Group permissions | `whoami /groups` | Remember Deny wins, refresh the token |
| GPO | `gpresult /h` | LSDOU, Enforced, link order |
| Time | `w32tm /query /status` | `w32tm /resync` |

---

## 28. Self-Test Questions

Try to answer **before** opening the answer. Click the arrow to reveal it.

### Part A: Networking

<details>
<summary><b>Q1.</b> What is the difference between a client and a server?</summary>

A **client** requests a service and a **server** provides it. Example: a Windows 11 PC (client) asks the Domain Controller (server) to verify a login.
</details>

<details>
<summary><b>Q2.</b> What is the difference between a workgroup and a domain?</summary>

In a workgroup every PC keeps its own accounts and rules (peer-to-peer). In a domain, accounts and rules are stored centrally on a Domain Controller and apply to all joined PCs.
</details>

<details>
<summary><b>Q3.</b> What does the subnet mask 255.255.255.0 (/24) mean, and how many usable hosts does it give?</summary>

The first three octets are the network part and the last octet is the host part. It gives **254** usable host addresses.
</details>

<details>
<summary><b>Q4.</b> Name the three private IP ranges.</summary>

`10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16` (defined by RFC 1918).
</details>

<details>
<summary><b>Q5.</b> A PC shows 169.254.10.4. What does that mean?</summary>

It is an **APIPA** address. The PC could not reach a DHCP server and gave itself an address. Check the DHCP service, the scope and the network connection.
</details>

<details>
<summary><b>Q6.</b> What is the difference between NAT and PAT?</summary>

NAT translates private IPs to public IPs. **PAT** is a type of NAT where **many private devices share one public IP**, separated by **port numbers**. Home routers use PAT.
</details>

<details>
<summary><b>Q7.</b> Why can a private IP not be used directly on the internet?</summary>

Private addresses are reused by millions of networks, so they are not unique worldwide. Internet routers do not route them.
</details>

<details>
<summary><b>Q8.</b> What is the difference between a switch and a router?</summary>

A switch connects devices **inside one network** (using MAC addresses). A router connects **different networks** (using IP addresses).
</details>

<details>
<summary><b>Q9.</b> Why did we choose "Internal Network" in VirtualBox?</summary>

It isolates the lab from the home network, so the DC cannot hand out DHCP or DNS to real devices, and lab VMs can still talk to each other.
</details>

<details>
<summary><b>Q10.</b> What is the difference between TCP and UDP?</summary>

TCP sets up a connection and guarantees delivery (web, SMB, LDAP). UDP just sends without a guarantee and is faster (DNS queries, DHCP).
</details>

### Part B: Active Directory

<details>
<summary><b>Q11.</b> What are the three main jobs of Active Directory?</summary>

**Authentication** (who are you?), **authorization** (what can you access?) and **administration** (managing settings with Group Policy).
</details>

<details>
<summary><b>Q12.</b> Which Windows Server version introduced Active Directory?</summary>

**Windows 2000 Server**, replacing the Windows NT 4.0 domain model.
</details>

<details>
<summary><b>Q13.</b> Why must a domain client use the DC as its DNS server?</summary>

Clients find the Domain Controller using DNS **SRV records**. Only the DC's DNS holds them. A public DNS server like `8.8.8.8` does not know your domain.
</details>

<details>
<summary><b>Q14.</b> What is the difference between an OU and a group?</summary>

An **OU** organizes objects and is used to apply Group Policy and delegate control. A **group** is used to assign permissions. A user is in one OU but can be in many groups.
</details>

<details>
<summary><b>Q15.</b> Explain AGDLP.</summary>

**A**ccounts go into **G**lobal groups, global groups go into **D**omain **L**ocal groups, and domain local groups receive the **P**ermissions on the resource.
</details>

<details>
<summary><b>Q16.</b> Explain DORA in DHCP.</summary>

**D**iscover (client shouts), **O**ffer (server proposes an address), **R**equest (client accepts), **A**cknowledge (server confirms the lease).
</details>

<details>
<summary><b>Q17.</b> Why does a Windows DHCP server need to be "authorized" in AD?</summary>

To stop **rogue** Windows DHCP servers. An unauthorized DHCP service will not hand out leases.
</details>

<details>
<summary><b>Q18.</b> What does LSDOU mean? Which setting wins in a conflict?</summary>

Local, Site, Domain, OU, which is the order GPOs are processed. The **last processed wins**, so the OU setting beats the domain setting. An **Enforced** GPO cannot be overridden by lower levels.
</details>

<details>
<summary><b>Q19.</b> What does Block Inheritance do, and how can it be overridden?</summary>

It stops parent GPOs from flowing into that OU. A parent GPO set to **Enforced** ignores it.
</details>

<details>
<summary><b>Q20.</b> A share has Full Control and NTFS has Read. What can the user do?</summary>

Only **Read**. When accessing over the network, the **most restrictive** of share and NTFS permissions wins.
</details>

<details>
<summary><b>Q21.</b> A user is in a group with Allow and another with Deny on the same folder. What happens?</summary>

**Deny wins.**
</details>

<details>
<summary><b>Q22.</b> Why does Kerberos need the clocks to be within 5 minutes?</summary>

Kerberos uses **time stamps** to prevent replay attacks. If the clock difference is too large, the ticket looks invalid and authentication fails.
</details>

<details>
<summary><b>Q23.</b> Name the five FSMO roles and which are forest-wide.</summary>

**Schema Master** and **Domain Naming Master** (forest-wide). **RID Master**, **PDC Emulator** and **Infrastructure Master** (per domain).
</details>

### Part C: Blue Team

<details>
<summary><b>Q24.</b> Which Event IDs show a failed logon, an account lockout and a user being created?</summary>

**4625** (failed logon), **4740** (account locked out), **4720** (user account created).
</details>

<details>
<summary><b>Q25.</b> Which Event ID means the audit log was cleared, and why is it suspicious?</summary>

**1102**. Attackers often clear logs to hide their actions. This is why logs should also be sent to a central SIEM.
</details>

<details>
<summary><b>Q26.</b> List five hardening steps for a domain controller.</summary>

Examples: keep Domain Admins small, use strong password and lockout policy, disable SMBv1, turn on the firewall, enable auditing, patch regularly, disable Print Spooler, take tested backups, do not browse the web on the DC.
</details>

<details>
<summary><b>Q27.</b> A user cannot join a PC to the domain. What are the first three things you check?</summary>

1. The VM is on the same internal network and can `ping` the DC by IP.
2. The client's DNS is the DC (`ipconfig /all`).
3. `nslookup kashiflab.local` returns the DC's IP.
</details>

<details>
<summary><b>Q28.</b> What command shows which GPOs were applied, and what command refreshes policy?</summary>

`gpresult /r` (or `/h report.html`) shows applied GPOs. `gpupdate /force` refreshes them.
</details>

<details>
<summary><b>Q29.</b> A client says "The trust relationship between this workstation and the primary domain failed". How do you fix it?</summary>

Check with `nltest /sc_verify:kashiflab.local`, then repair with `Test-ComputerSecureChannel -Repair -Credential <admin>`. If that fails, rejoin the domain.
</details>

<details>
<summary><b>Q30.</b> Why is reverting a snapshot of a Domain Controller risky?</summary>

It rolls the AD database back in time. With multiple DCs this can cause **USN rollback** and break replication. With a single DC (our lab) it is safe.
</details>

> **Study tip:** Try to rebuild the lab a second time using only your notes. If you can explain *why* each step is needed, you know the topic.

---


## 29. Official Learning References

For deeper architectural specifications, protocol documentation, and authoritative administrative guidance, consult the official Microsoft Learn documentation:

* **Microsoft Learn – Active Directory Domain Services Overview:**  
  [https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
* **Microsoft Learn – Active Directory Domain Services Documentation:**  
  [https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)
* **Microsoft Learn – Group Policy Overview:**  
  [https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
* **Microsoft Learn – Active Directory Replication Concepts:**  
  [https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/replication/active-directory-replication-concepts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/replication/active-directory-replication-concepts)
* **Microsoft Learn – Kerberos Authentication Overview:**  
  [https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
* **Microsoft Learn – DNS Support for Active Directory:**  
  [https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/dns-support-for-active-directory-technical-reference](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/dns-support-for-active-directory-technical-reference)