# 📘 Active Directory Theory Guide

> Read this **before** the practical lab. It explains the *why* and the *how it works* in simple language.
> Practical steps: [README.md](README.md) · Part of the [Blue-Team-Handbook](https://github.com/Kashif-Mashi/Blue-Team-Handbook)

---

## 📑 Contents

1. [The Big Picture: Client and Server](#1-the-big-picture-client-and-server)
2. [What is Active Directory?](#2-what-is-active-directory)
3. [History of Active Directory](#3-history-of-active-directory)
4. [Why Organizations Use It](#4-why-organizations-use-it)
5. [Why Windows? Why Not Something Else?](#5-why-windows-why-not-something-else)
6. [AD Building Blocks](#6-ad-building-blocks)
7. [Networking Basics You Need](#7-networking-basics-you-need)
8. [DNS](#8-dns-domain-name-system)
9. [DHCP](#9-dhcp-dynamic-host-configuration-protocol)
10. [OUs, Users and Groups](#10-ous-users-and-groups)
11. [Group Policy (GPO)](#11-group-policy-gpo)
12. [File Sharing and Permissions](#12-file-sharing-and-permissions)
13. [Authentication: Kerberos and NTLM](#13-authentication-kerberos-and-ntlm)
14. [Auditing](#14-auditing)
15. [Hardening](#15-hardening)
16. [Troubleshooting and Common Conflicts](#16-troubleshooting-and-common-conflicts)
17. [Glossary](#17-glossary)
18. [Self-Test Questions](#18-self-test-questions)
19. [Where to Learn More](#19-where-to-learn-more)

---

## 1. The Big Picture: Client and Server

### The client-server model

| Term | Meaning | Example |
|------|---------|---------|
| **Server** | A computer that *provides* a service | Domain controller, file server, web server |
| **Client** | A computer that *asks for* a service | Your Windows 11 laptop |
| **Service** | The job being offered | Login, name lookup, file storage |

> 🍽️ **Restaurant analogy:** The client is the customer, the server is the kitchen, and the network is the waiter carrying orders back and forth.

### Why this matters for AD

Without a server, every computer keeps its own list of users. If a company has 500 PCs, an admin would have to create the same user 500 times.

| | Workgroup (no server) | Domain (with Active Directory) |
|---|---|---|
| Where accounts live | On each PC separately | On the domain controller, once |
| Login | Only on that PC | On **any** domain PC |
| Password change | PC by PC | One place |
| Rules and settings | Set by hand on every PC | Pushed from the server (Group Policy) |
| Good for | Home, under 10 PCs | Companies, schools, labs |

---

## 2. What is Active Directory?

**Active Directory (AD)** is Microsoft's **directory service**. A directory service is like a **phone book for a network**: a central database that stores information about users, computers, groups, printers and shared folders, and answers the questions "Who is this?" and "What are they allowed to do?"

AD does **three main jobs**, sometimes called AAA:

| Job | Question it answers | AD feature |
|-----|--------------------|------------|
| **Authentication** | Who are you? | Kerberos / NTLM login |
| **Authorization** | What can you access? | Groups and permissions |
| **Administration** | How should your PC behave? | Group Policy |

The part of AD you install on a server is **Active Directory Domain Services (AD DS)**. The server that runs it is called a **Domain Controller (DC)**.

---

## 3. History of Active Directory

| Year | Event | Why it matters |
|------|-------|----------------|
| **1988** | X.500 directory standard | The original idea of a global "phone book" |
| **1993** | Kerberos v5 standardized (MIT's Project Athena work) | Secure ticket-based login, later used by AD |
| **1993-1996** | Windows NT domains | Windows' first domain system. Flat structure, hard to scale |
| **1993-1995** | LDAP created as a lightweight X.500 access method | The language AD uses to query the directory |
| **1999-2000** | **Windows 2000 Server** introduces AD | Hierarchical, DNS-based, scalable. The big change |
| **2003** | Windows Server 2003 | Forest trusts, better replication |
| **2008** | Windows Server 2008 | Read-Only Domain Controllers (RODC), fine-grained password policies |
| **2008 R2** | AD Recycle Bin | Recover deleted objects |
| **2012** | Windows Server 2012 | Dynamic Access Control, easier DC cloning |
| **2016** | Windows Server 2016 | Privileged Access Management ideas, time-limited group membership |
| **2019** | Windows Server 2019 | Same AD functional level as 2016 (the highest level is 2016) |
| **2023** | Azure AD renamed **Microsoft Entra ID** | The cloud identity service. Different product, works with on-premises AD |

**Before AD (NT domains):** a flat list of up to tens of thousands of objects, one primary controller that mattered most, no real hierarchy.
**After AD:** a tree of objects, multiple writable controllers, DNS integration, and Group Policy.

> ⚠️ **Do not confuse:** *Active Directory (on-premises)* and *Microsoft Entra ID (cloud)* are different products. Many companies use both together (hybrid).

---

## 4. Why Organizations Use It

| Benefit | Plain explanation |
|---------|-------------------|
| **Single sign-on** | One username and password for the PC, shared folders, printers, intranet |
| **Central management** | Create, disable or reset an account once, in one place |
| **Group Policy** | Enforce settings on thousands of PCs without touching them |
| **Security** | Password rules, lockouts, and logs of who did what |
| **Scalability** | Works for 10 users or 100,000 |
| **Easy onboarding / offboarding** | New hire: add to group. Leaver: disable account, access gone everywhere |
| **Integration** | Exchange, SharePoint, SQL, many third-party apps use AD logins |

**Real example:** A new employee joins HR. The admin creates one account and adds it to the `GG-HR` group. The employee logs into any PC, sees the HR shared drive, and gets the company wallpaper and password rules automatically.

---

## 5. Why Windows? Why Not Something Else?

Several products can provide directory services. The choice depends on the environment.

| Option | What it is | Strength | Weakness |
|--------|-----------|----------|----------|
| **Windows Server AD DS** | Microsoft's native directory | Best Windows client support, Group Policy, huge ecosystem, widely used in industry | Licensing cost, Windows-focused |
| **Samba (as AD DC)** | Open-source AD-compatible server on Linux | Free, works with Windows clients | Fewer features, harder to manage, less common |
| **OpenLDAP** | Open-source LDAP directory | Flexible, free | No built-in Windows-style Group Policy, more manual work |
| **FreeIPA** | Linux identity management | Strong for Linux environments | Windows support is limited |
| **Microsoft Entra ID** | Cloud identity | No servers to run, good for cloud apps | Not a full replacement for on-prem Group Policy and file services |

### Reasons to choose Windows AD for this project

1. **Most companies use it.** Learning it matches what you will see in real jobs (help desk, sysadmin, SOC, security engineering).
2. **Native support.** Windows 10/11 clients join a Windows domain easily.
3. **Group Policy** is built in and very powerful.
4. **Best learning value for blue team.** Because AD is so common, it is also a **major target for attackers**. Defenders must understand how it works to protect it and read its logs.
5. **Free to practice.** Microsoft provides evaluation editions for labs.

> 💬 **Honest note:** Windows AD is not "better" in every case. A small Linux-only company may choose FreeIPA, and a cloud-first company may rely on Entra ID. AD wins where Windows PCs and Group Policy are central.

---

## 6. AD Building Blocks

### 6.1 Logical structure (how it is organized)

```
Forest  (security boundary, the whole thing)
 └── Tree  (one or more domains sharing a name space)
      └── Domain  (kashiflab.local)
           └── Organizational Unit (OU)
                └── Objects (users, computers, groups)
```

| Term | Meaning |
|------|---------|
| **Object** | Any item in AD: user, computer, group, printer |
| **Attribute** | A property of an object (name, email, phone) |
| **Domain** | A boundary for administration and policy. Example: `kashiflab.local` |
| **Tree** | Domains that share a DNS name space (`kashiflab.local`, `hr.kashiflab.local`) |
| **Forest** | One or more trees. The top security boundary |
| **OU** | A folder inside a domain used to organize objects and apply policy |
| **Schema** | The rulebook defining what object types and attributes exist |
| **Global Catalog (GC)** | A searchable index of objects from the whole forest |

### 6.2 Physical structure (where things are)

| Term | Meaning |
|------|---------|
| **Domain Controller (DC)** | The server running AD DS |
| **Site** | A group of well-connected subnets (like an office location). Controls replication traffic |
| **Replication** | DCs copying changes to each other so they stay in sync |
| **RODC** | Read-Only DC for risky or remote locations |

### 6.3 Important files and data

| Item | What it is |
|------|-----------|
| **NTDS.dit** | The AD database file on every DC. Protect it carefully |
| **SYSVOL** | A shared folder on DCs that holds Group Policy files and logon scripts |
| **NETLOGON** | Share used for logon scripts |

### 6.4 FSMO roles (special jobs)

Most AD changes can be written on any DC, but five jobs belong to one DC at a time:

| Role | Scope | Job |
|------|-------|-----|
| **Schema Master** | Forest | Controls changes to the schema |
| **Domain Naming Master** | Forest | Adds or removes domains |
| **RID Master** | Domain | Hands out ID blocks so new objects get unique SIDs |
| **PDC Emulator** | Domain | Time source, password change priority, account lockout handling |
| **Infrastructure Master** | Domain | Keeps cross-domain references correct |

In a one-DC lab, your single DC holds all five.

### 6.5 Why DNS is required

AD clients find the domain controller through **DNS records**, not by guessing. If DNS is broken, logins and domain join fail. See [DNS](#8-dns-domain-name-system).

---

## 7. Networking Basics You Need

### 7.1 IP addresses

An **IP address** identifies a device on a network, like a house address. Example: `192.168.10.10`.

A **subnet mask** (for example `255.255.255.0`, written `/24`) tells which part of the address is the *network* and which is the *device*.

### 7.2 Public vs private IPs

| Type | Who uses it | Reachable from the internet? |
|------|-------------|------------------------------|
| **Public IP** | Unique on the whole internet. Given by your ISP | Yes |
| **Private IP** | Used inside homes, offices, labs. Reused everywhere | No (not directly) |

**Private ranges (RFC 1918):**

| Range | CIDR | Typical use |
|-------|------|-------------|
| `10.0.0.0` to `10.255.255.255` | `10.0.0.0/8` | Large companies |
| `172.16.0.0` to `172.31.255.255` | `172.16.0.0/12` | Medium networks |
| `192.168.0.0` to `192.168.255.255` | `192.168.0.0/16` | Homes, small offices, **this lab** |

> `169.254.x.x` is an **APIPA** address: a device gives itself this when DHCP fails. Seeing it means "I could not get an address."

### 7.3 Internal vs external networks

| | Internal (LAN) | External (WAN / internet) |
|---|---|---|
| What it is | Your trusted private network | Everything outside, including the internet |
| Addresses | Private | Public |
| Trust level | Higher, but not unlimited | Untrusted |
| Example | Your lab `192.168.10.0/24` | A website on the internet |

A **firewall** sits at the border and decides what may cross.

### 7.4 NAT and PAT

Private addresses cannot go on the internet, so a router **translates** them.

| Term | Meaning | Simple example |
|------|---------|----------------|
| **NAT** (Network Address Translation) | Replaces a private source IP with a public one | Many devices share a public address |
| **Static NAT** | One private IP maps to one public IP, permanently | A web server needing a fixed public address |
| **Dynamic NAT** | Private IPs borrow from a pool of public IPs | Rare today |
| **PAT** (Port Address Translation, "NAT overload") | **Many private IPs share ONE public IP**, told apart by port numbers | **Your home Wi-Fi router** |

**How PAT works:** Laptop `192.168.1.5:50001` and phone `192.168.1.6:50002` both visit a website. The router sends both out as `PublicIP:60001` and `PublicIP:60002`, remembers which is which in a table, and sends replies back to the right device.

### 7.5 VirtualBox network modes (used in this lab)

| Mode | VM can reach internet | VMs can reach each other | Host can reach VM | Used for |
|------|----------------------|--------------------------|-------------------|----------|
| **NAT** | Yes | No | No (port forwarding needed) | Simple internet access |
| **NAT Network** | Yes | Yes | No | Several VMs plus internet |
| **Bridged** | Yes | Yes | Yes (acts like a real device on your LAN) | Making a VM visible on your real network |
| **Internal Network** | No | **Yes** | No | **Isolated lab** (our choice) |
| **Host-only** | No | Yes | Yes | Lab plus host access |

**Why we chose Internal Network:** a domain controller should not accidentally hand out addresses or answer on your home network. Isolation keeps the lab safe and clean.

### 7.6 Common ports to know

| Port | Protocol | Service |
|------|----------|---------|
| 53 | TCP/UDP | DNS |
| 67 / 68 | UDP | DHCP (server / client) |
| 88 | TCP/UDP | Kerberos |
| 123 | UDP | Time (NTP) |
| 135 | TCP | RPC |
| 389 | TCP/UDP | LDAP |
| 445 | TCP | SMB (file sharing) |
| 464 | TCP/UDP | Kerberos password change |
| 636 | TCP | LDAP over SSL (LDAPS) |
| 3268 / 3269 | TCP | Global Catalog / over SSL |
| 3389 | TCP | Remote Desktop (RDP) |

---

## 8. DNS (Domain Name System)

### 8.1 What is it?

DNS translates **names** to **IP addresses**, like a contacts app: you tap "Ali" and the phone dials the number.

`dc01.kashiflab.local` → `192.168.10.10`

### 8.2 How a lookup works (simple version)

1. Client asks its configured DNS server: "What is the IP of `dc01.kashiflab.local`?"
2. If the DNS server is **authoritative** for that zone (your DC is), it answers directly.
3. If not, it asks other DNS servers (via **forwarders** or root servers) and caches the answer.
4. The client receives the IP and connects.

### 8.3 Key terms

| Term | Meaning |
|------|---------|
| **Zone** | A portion of the DNS name space managed by a server |
| **Forward lookup zone** | Name → IP |
| **Reverse lookup zone** | IP → name |
| **Forwarder** | Where the DNS server sends questions it cannot answer (e.g., `8.8.8.8`) |
| **Cache** | Saved answers for faster replies |
| **TTL** | How long an answer may be cached |

### 8.4 Common record types

| Record | Meaning | Example |
|--------|---------|---------|
| **A** | Name → IPv4 | `dc01` → `192.168.10.10` |
| **AAAA** | Name → IPv6 | |
| **CNAME** | Alias to another name | `files` → `dc01` |
| **MX** | Mail server | |
| **PTR** | IP → name (reverse) | |
| **NS** | Name server for the zone | |
| **SRV** | Where to find a *service* | **Used by AD to locate DCs** (`_ldap._tcp`, `_kerberos._tcp`) |

### 8.5 How DNS and AD work together

When a client logs in, it asks DNS: "Which server provides `_ldap._tcp.dc._msdcs.kashiflab.local`?" DNS answers with the DC's name. That is how it finds a domain controller.

> 🔑 **Golden rule:** Domain clients must use the **domain controller's DNS** only. Never mix in `8.8.8.8` as a client DNS server in a domain. Use it as a **forwarder** on the DC instead.

---

## 9. DHCP (Dynamic Host Configuration Protocol)

### 9.1 What is it?

DHCP **automatically gives IP settings** to devices, so nobody has to type them in by hand.

It hands out: **IP address, subnet mask, default gateway, DNS server(s), domain name.**

### 9.2 The DORA process

| Step | Name | What happens |
|------|------|--------------|
| 1 | **D**iscover | New device shouts: "Is there a DHCP server?" (broadcast) |
| 2 | **O**ffer | Server replies: "You can have `192.168.10.101`." |
| 3 | **R**equest | Device says: "Yes, I'd like that address." |
| 4 | **A**cknowledge | Server confirms and starts the **lease** |

### 9.3 Key terms

| Term | Meaning |
|------|---------|
| **Scope** | The range of addresses the server may hand out (`.100` to `.200`) |
| **Lease** | How long a device may keep an address (Windows default is 8 days) |
| **Exclusion** | Addresses inside the range that are never given out |
| **Reservation** | A fixed address always given to one specific device (by MAC address) |
| **Options** | Extra info sent: gateway, DNS, domain name |
| **Authorization** | In a domain, a DHCP server must be **authorized in AD** before it works. This protects against rogue DHCP servers |

### 9.4 Static vs DHCP

| | Static IP | DHCP |
|---|---|---|
| Used for | Servers (DC, file server, printers) | Normal PCs and phones |
| Why | Address must never change | Easy to manage |
| Risk | Typing mistakes, IP conflicts | Rogue DHCP server hands wrong settings |

### 9.5 DNS and DHCP together

DHCP can tell the DNS server about new clients so their names are registered. DNS and DHCP are different jobs: **DHCP gives the address, DNS gives the name lookup.**

---

## 10. OUs, Users and Groups

### 10.1 Organizational Unit (OU)

An OU is a **folder inside the domain**. Use it to:
1. **Organize** objects (IT, HR, Students).
2. **Apply Group Policy** to a specific set of objects.
3. **Delegate** limited admin rights (e.g., help desk can reset passwords only in one OU).

### 10.2 OU vs Group (very common exam question)

| | OU | Group |
|---|----|-------|
| Purpose | Organize and apply **policy** | Assign **permissions** |
| Can contain | Users, computers, groups, other OUs | Users, computers, other groups |
| Used for | GPO linking, delegation | Access to files, printers, apps |
| A user can be in | **One** OU only | **Many** groups |
| Analogy | Which **department room** you sit in | Which **access cards** you hold |

### 10.3 User accounts

| Type | Use |
|------|-----|
| **Standard user** | Daily work |
| **Admin account** | Management only. Use a separate account from your daily one |
| **Service account** | Runs an application |
| **Built-in Administrator** | Powerful default account. Protect it, avoid daily use |

### 10.4 Group types and scopes

| By type | Meaning |
|---------|---------|
| **Security group** | Can be used for permissions |
| **Distribution group** | Email lists only |

| By scope | Contains members from | Used on |
|----------|----------------------|---------|
| **Domain Local** | Anywhere in the forest | Resources in its own domain |
| **Global** | Its own domain only | Anywhere in the forest |
| **Universal** | Anywhere in the forest | Anywhere (stored in Global Catalog) |

### 10.5 Best practice: AGDLP

> **A**ccounts go into **G**lobal groups, global groups go into **D**omain **L**ocal groups, and domain local groups get the **P**ermissions.

In a small lab you can simplify to: *users → global group → permission*. The lab uses this simplified model.

---

## 11. Group Policy (GPO)

### 11.1 What is it?

A **Group Policy Object (GPO)** is a **bundle of settings** that AD applies automatically to users and computers. It lets one admin control thousands of PCs.

Examples: minimum password length, block USB drives, set wallpaper, map network drives, disable Control Panel.

### 11.2 Where GPOs apply

GPOs are **linked** to a **Site, Domain, or OU**. They apply to the users and computers inside.

### 11.3 Processing order: LSDOU

| Order | Level |
|-------|-------|
| 1 | **L**ocal policy on the PC |
| 2 | **S**ite |
| 3 | **D**omain |
| 4 | **O**U (parent first, then child) |

**Later wins** when two settings conflict. So an OU setting overrides a domain setting.

### 11.4 Controlling conflicts

| Feature | What it does |
|---------|-------------|
| **Inheritance** | Child OUs receive parent OU policies |
| **Block Inheritance** | A child OU ignores parent policies |
| **Enforced** | A parent GPO **cannot be overridden or blocked** by lower levels |
| **Link order** | If several GPOs are linked to one OU, the **lowest number** has highest priority |
| **Security filtering** | Apply a GPO only to certain users or groups |
| **WMI filtering** | Apply only if a condition is true (e.g., Windows 11 only) |

### 11.5 Computer vs User settings

| | Computer Configuration | User Configuration |
|---|-----------------------|--------------------|
| Applies | At **boot** | At **logon** |
| Follows | The **computer** | The **user** |
| Example | Password policy, firewall | Wallpaper, drive mapping |

### 11.6 Policies vs Preferences

| | Policies | Preferences |
|---|---------|-------------|
| Enforced? | **Yes**, user cannot change | No, user can change it back |
| Example | Disable Control Panel | Map a drive, set a default printer |

### 11.7 Where GPOs live and when they refresh

- Stored in two parts: **Group Policy Container** (in AD) and **Group Policy Template** (files in SYSVOL).
- Refresh: at startup/logon, then about **every 90 minutes** (random offset up to 30 minutes) on PCs, and every **5 minutes** on domain controllers.
- Force it: `gpupdate /force`.
- Check results: `gpresult /r` or `gpresult /h report.html`.

---

## 12. File Sharing and Permissions

### 12.1 Two layers of permission

When a folder is shared over the network, **both** layers are checked.

| Layer | Applies to | Levels |
|-------|-----------|--------|
| **Share permissions** | Only access over the network | Read, Change, Full Control |
| **NTFS permissions** | Local **and** network access | Read, Write, Modify, Read & Execute, Full Control, and more |

> 🔑 **The most restrictive result wins.** If Share = Full Control but NTFS = Read, the user gets **Read**.

### 12.2 Rules to remember

1. **Permissions add up.** If you are in two groups, you get the **combined** rights.
2. **Deny beats Allow.** An explicit Deny overrides any Allow.
3. **Inheritance.** Subfolders inherit from the parent unless you disable it.
4. **Use groups, not individual users.** Easier to manage and audit.
5. **Least privilege.** Give only what is needed, nothing extra.

### 12.3 Good practice workflow

1. Create the folder.
2. Share it with a broad Change permission for a group.
3. Control the real access with **NTFS** permissions.
4. Assign permissions to **groups**, never to people one by one.
5. Test with a real user and check **Effective Access** (Advanced Security Settings, Effective Access tab).

---

## 13. Authentication: Kerberos and NTLM

### 13.1 Kerberos (default in AD)

Kerberos uses **tickets** instead of sending passwords around. Simplified story:

1. **Login:** You prove who you are to the DC (its Key Distribution Center, KDC). You receive a **Ticket Granting Ticket (TGT)**, like a wristband at a festival.
2. **Access a service:** You show the TGT and ask for a ticket to, say, a file server. You receive a **service ticket**.
3. **Use it:** You show the service ticket to the file server, which trusts it because the DC issued it.

**Needs:** working DNS, and **clocks within 5 minutes** of each other.

### 13.2 NTLM (older fallback)

An older challenge-response method. Used when Kerberos is not possible (for example, connecting by IP address). Weaker, so many organizations limit or disable it.

### 13.3 LDAP

The **protocol used to query the directory** ("find user ali.khan"). Use **LDAPS (636)** for encrypted lookups.

---

## 14. Auditing

### 14.1 What and why

**Auditing** means recording important events so you can answer: **who did what, when, and from where?**

| Goal | Example |
|------|---------|
| **Detect attacks** | Many failed logons in a short time |
| **Investigate incidents** | Who added a user to Domain Admins? |
| **Prove compliance** | Show regulators who accessed what |
| **Catch mistakes** | Who deleted that account? |

### 14.2 Where logs are

**Event Viewer** → Windows Logs → **Security** (most important), System, Application.

### 14.3 Event IDs worth memorizing

| Event ID | Meaning |
|----------|---------|
| **4624** | Successful logon |
| **4625** | Failed logon |
| **4634 / 4647** | Logoff |
| **4648** | Logon using explicit credentials |
| **4672** | Special privileges assigned (admin-level logon) |
| **4720** | User account created |
| **4722 / 4725** | Account enabled / disabled |
| **4724 / 4723** | Password reset / change attempt |
| **4726** | User account deleted |
| **4728 / 4732 / 4756** | Member added to a security group (global / local / universal) |
| **4740** | Account locked out |
| **4768 / 4769** | Kerberos ticket requested (TGT / service) |
| **4776** | NTLM credential validation |
| **1102** | Audit log cleared (suspicious!) |

**Logon types inside 4624/4625:** `2` interactive (at the keyboard), `3` network (file share), `10` Remote Desktop.

### 14.4 Good audit habits

- Turn on **Advanced Audit Policy** through a GPO for domain controllers.
- **Increase log size** so old events are not overwritten too fast.
- **Send logs to a central place** (SIEM such as Wazuh), because attackers may clear local logs.
- **Alert** on patterns: many 4625s, 4740, 1102, new members in admin groups.
- Review regularly. Logs nobody reads do not protect anyone.

---

## 15. Hardening

**Hardening** = reducing the ways a system can be attacked by removing what is unnecessary and tightening what remains.

### 15.1 Core principles

| Principle | Meaning |
|-----------|---------|
| **Least privilege** | Only the access needed, nothing more |
| **Defense in depth** | Several layers, so one failure is not fatal |
| **Reduce attack surface** | Remove unused services, ports, software |
| **Patch regularly** | Updates close known holes |
| **Separate duties** | Admin accounts are not used for email or browsing |

### 15.2 Practical AD hardening checklist

| Area | Action |
|------|--------|
| **Accounts** | Separate admin and daily accounts. Few members in Domain Admins. Disable unused accounts |
| **Passwords** | Length of 12 or more, lockout policy, no password reuse across accounts |
| **Policy** | Account lockout, audit policy, restrict removable media |
| **Network** | Windows Firewall on, block unneeded ports, disable SMBv1, restrict RDP to a group |
| **Domain controllers** | Do not browse the web or read email on a DC. Limit who can log on locally |
| **Patching** | Install Windows Updates on schedule |
| **Backup** | Regular **system state backup**, tested restores |
| **Recovery** | Enable the AD Recycle Bin |
| **Monitoring** | Audit policy plus central log collection |
| **Time** | Keep the DC's time source reliable (Kerberos depends on it) |

### 15.3 Why AD hardening matters

A domain controller is the "keys to the kingdom": whoever controls it controls every account. That is why defenders protect it first.

---

## 16. Troubleshooting and Common Conflicts

### 16.1 Method (works for almost any problem)

1. **Define** the problem exactly. What happened, since when, to whom?
2. **Check the basics:** cable or adapter, IP, DNS, time.
3. **Work up the layers:** can it ping the IP? can it resolve the name? can it reach the port?
4. **Change one thing at a time** and retest.
5. **Check logs** (Event Viewer).
6. **Document** the fix.

### 16.2 Essential commands

| Command | Use |
|---------|-----|
| `ipconfig /all` | Show IP, DNS, DHCP details |
| `ping <ip>` / `ping <name>` | Test reachability and name resolution |
| `nslookup <name>` | Test DNS |
| `Test-NetConnection <host> -Port 389` | Test a specific port |
| `tracert <host>` | See the path to a destination |
| `gpupdate /force` | Refresh Group Policy |
| `gpresult /r` | See which GPOs applied |
| `dcdiag` | Health check of a domain controller |
| `repadmin /replsummary` | Check AD replication |
| `nltest /dsgetdc:kashiflab.local` | Which DC does this client use? |
| `w32tm /query /status` | Check time sync |
| `whoami /groups` | See your group memberships |
| `netstat -an` | See open connections and listening ports |

### 16.3 Problem table

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Cannot join domain | Client DNS is not the DC | Set DNS to the DC, retest `nslookup` |
| "Domain not found" | Wrong network or DNS | Check adapters, zones, SRV records |
| Login fails, Kerberos error | Time difference over 5 minutes | `w32tm /resync`, fix time source |
| GPO not applying | Wrong OU, filtered, not refreshed | Check link, `gpupdate /force`, `gpresult` |
| Cannot access share | Share or NTFS denies | Check **both**, use Effective Access |
| Machine shows `169.254.x.x` | DHCP unreachable | Check DHCP service, scope, network connection |
| Account keeps locking | Old saved password on a device or script | Find source via event 4740 (caller computer) |
| Slow logins | DNS misconfiguration, many GPOs | Fix DNS, review GPOs |

### 16.4 Common conflicts and how to resolve them

| Conflict | Why it happens | Resolution |
|----------|----------------|------------|
| **IP address conflict** | Two devices have the same IP (static vs DHCP overlap) | Use **exclusions or reservations** for static addresses |
| **Rogue DHCP server** | Another device (router, VM) hands out addresses | Disable it, authorize only the real DHCP server in AD |
| **Duplicate computer name** | Cloned VMs share a name | Rename the machine before joining |
| **Duplicate SID** | VM cloned without sysprep | Use Sysprep or rebuild |
| **DNS conflict** | Client uses an outside DNS like `8.8.8.8` | Only the DC as client DNS, use forwarders |
| **GPO conflict** | Two policies set the same item differently | Remember **LSDOU**, link order, Enforced. Use `gpresult` to see the winner |
| **Permission conflict** | User is in several groups with different rights | Rights are **cumulative**, but **Deny wins**. Check Effective Access |
| **Share vs NTFS conflict** | Layers disagree | The **most restrictive** wins |
| **Name conflict (NetBIOS/DNS)** | Same name used twice | Pick unique names, avoid reusing the domain name |

---

## 17. Glossary

| Term | Short meaning |
|------|---------------|
| **AD DS** | Active Directory Domain Services, the directory role |
| **ACL** | Access Control List, the list of who can do what on an object |
| **DC** | Domain Controller |
| **DHCP** | Auto-assigns IP settings |
| **DNS** | Name-to-IP translation |
| **FQDN** | Fully Qualified Domain Name, e.g., `dc01.kashiflab.local` |
| **GPO** | Group Policy Object |
| **Kerberos** | Ticket-based authentication protocol |
| **LDAP** | Protocol to query a directory |
| **NAT / PAT** | Address translation, many-to-one with ports |
| **NTFS** | Windows file system with detailed permissions |
| **OU** | Organizational Unit |
| **SID** | Security Identifier, the unique ID of an account |
| **SIEM** | Central log collection and analysis tool |
| **SMB** | Protocol for file sharing |
| **SYSVOL** | DC share holding policies and scripts |

---

## 18. Self-Test Questions

Try answering before checking the sections above.

1. What is the difference between a **workgroup** and a **domain**?
2. Name the three jobs of Active Directory.
3. In what year did Active Directory first appear, and in which Windows version?
4. Why must a domain client use the **DC as its DNS server**?
5. What is the difference between **OU** and **Group**?
6. Explain **LSDOU**. Which setting wins in a conflict?
7. What does **Enforced** do on a GPO?
8. Explain DORA in DHCP.
9. How is **PAT** different from basic NAT? Where do you see PAT at home?
10. Share permission is **Full Control** and NTFS is **Read**. What can the user do?
11. What happens when a user has Allow in one group and Deny in another?
12. Which Event IDs show a failed logon, an account lockout and a log being cleared?
13. List five hardening steps for a domain controller.
14. A PC shows `169.254.10.4`. What does that mean and what do you check?
15. Why does Kerberos fail when clocks differ by more than five minutes?
16. Why is **Internal Network** a good choice in VirtualBox for an AD lab?

---

## 19. Where to Learn More

- **Microsoft Learn**: search "Active Directory Domain Services overview" and "Group Policy overview" on `learn.microsoft.com`
- **Microsoft docs**: Windows Server security auditing and event reference
- **Practice**: rebuild this lab twice. The second time, do it without the guide.
- **Next steps in this book**: Windows Event Logs and SIEM (Wazuh), network security basics, and defending Active Directory

---

> Understand the *why*, then practice the *how*.
>
> Back to the [practical lab guide](README.md) · Part of the [Blue-Team-Handbook](https://github.com/Kashif-Mashi/Blue-Team-Handbook)