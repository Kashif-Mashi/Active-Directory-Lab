# Phase 4 - DNS and DHCP

[🏠 Back to README](../../README.md) · [← Phase 03: Install AD DS and Create the Domain](../phase-03-install-ad-ds/README.md) · [Phase 05: OUs, Users and Groups →](../phase-05-ous-users-groups/README.md)

---

## 4.0 Goal and Plan

| Part | What I did |
| :--- | :--- |
| **DNS** | Looked at the zones and SRV records that Active Directory created, added a **reverse lookup zone** for `192.168.10.0/24`, and tested DNS with my own test record |
| **DHCP** | Installed the DHCP role, **authorized** it in Active Directory, and created the scope `KashifLab-LAN` |

| DHCP setting | Value |
| :--- | :--- |
| Scope name | `KashifLab-LAN` |
| Scope ID | `192.168.10.0` |
| Address range | `192.168.10.100` to `192.168.10.200` |
| Subnet mask | `255.255.255.0` |
| Lease duration | 8 days |
| DNS server given to clients | `192.168.10.10` |
| DNS domain given to clients | `kashiflab.local` |
| Static range (not handed out) | `192.168.10.1` to `192.168.10.99` |

> 📘 **Theory for this phase:** read the DNS and DHCP sections in [THEORY.md](../../THEORY.md): record types, SRV records, reverse lookup, and the DHCP **DORA** process (Discover, Offer, Request, Acknowledge).

---

## 4.1 Open DNS Manager

**What these screenshots show:**

* In **Server Manager**, I opened **Tools** and clicked **DNS**.
* **DNS Manager** shows the server `DC01` with its folders: **Forward Lookup Zones**, **Reverse Lookup Zones**, **Trust Points**, **Conditional Forwarders**, and the server settings **Root Hints** and **Forwarders**.

![Server Manager, Tools, DNS](../../screenshots/phase-04-dns-and-dhcp/1.png)

![DNS Manager, the DC01 folders](../../screenshots/phase-04-dns-and-dhcp/2.png)

---

## 4.2 What Active Directory Created in DNS

> ⚠️ **Look only, never edit.** These records were created **automatically** when I promoted the server in Phase 3. Clients use them to find the Domain Controller. If I change or delete them, logons and domain joins can break.

**What these screenshots show:**

* **Forward Lookup Zones** has two zones, both type **Active Directory-Integrated Primary**, status **Running**, DNSSEC **Not Signed**:
  * `_msdcs.kashiflab.local`
  * `kashiflab.local`
* **`_msdcs.kashiflab.local`** has the folders `dc`, `domains`, `gc` and `pdc`, plus the zone's SOA and NS records and a **CNAME alias** whose name is a long GUID pointing to `dc01.kashiflab.local`. Other domain controllers use this GUID alias to find this DC for replication.
* **`kashiflab.local`** has the folders `_msdcs`, `_sites`, `_tcp`, `_udp`, `DomainDnsZones` and `ForestDnsZones`, the **SOA** and **NS** records, and the **Host (A)** records for the zone itself and for `dc01`, both `192.168.10.10`.
* **`_tcp`** holds the **SRV (Service Location)** records. The Data column reads `[priority][weight][port] host`:

| SRV record | Data | Service |
| :--- | :--- | :--- |
| `_gc` | `[0][100][3268] dc01.kashiflab.local` | Global Catalog |
| `_kerberos` | `[0][100][88] dc01.kashiflab.local` | Kerberos logon |
| `_kpasswd` | `[0][100][464] dc01.kashiflab.local` | Password changes |
| `_ldap` | `[0][100][389] dc01.kashiflab.local` | Directory (LDAP) |

* **`_udp`** holds `_kerberos` (port 88) and `_kpasswd` (port 464).
* **`_sites > Default-First-Site-Name > _tcp`** repeats `_gc`, `_kerberos` and `_ldap`, so a client in this site finds a DC **in its own site** first.
* **`DomainDnsZones`** and **`ForestDnsZones`** each have `_sites > Default-First-Site-Name > _tcp` with an `_ldap` record. These are used for the AD-integrated DNS partitions.

> 📘 **Why this matters:** a PC joining the domain does not know the DC's name. It asks DNS for the SRV records and gets the DC's name, port and IP. If the SRV records are missing, nothing in the domain works.

![Forward Lookup Zones](../../screenshots/phase-04-dns-and-dhcp/3.png)

![Inside _msdcs.kashiflab.local](../../screenshots/phase-04-dns-and-dhcp/4.png)

![Inside kashiflab.local](../../screenshots/phase-04-dns-and-dhcp/5.png)

![_sites Default-First-Site-Name _tcp](../../screenshots/phase-04-dns-and-dhcp/6.png)

![_tcp SRV records](../../screenshots/phase-04-dns-and-dhcp/7.png)

![_udp SRV records](../../screenshots/phase-04-dns-and-dhcp/8.png)

![DomainDnsZones SRV record](../../screenshots/phase-04-dns-and-dhcp/9.png)

![ForestDnsZones SRV record](../../screenshots/phase-04-dns-and-dhcp/10.png)

---

## 4.3 Create the Reverse Lookup Zone

**What a reverse zone does:** a normal (forward) lookup turns a **name into an IP**. A **reverse lookup** turns an **IP into a name** using **PTR** records. Many tools and logs use reverse lookup, so a good lab has one.

**What this screenshot shows:**

* I created a reverse zone for the lab network and a PTR record for the Domain Controller:

```powershell
Add-DnsServerPrimaryZone -NetworkId "192.168.10.0/24" -ReplicationScope Domain
Add-DnsServerResourceRecordPtr -Name "10" -ZoneName "10.168.192.in-addr.arpa" -PtrDomainName "dc01.kashiflab.local"
Get-DnsServerZone | Select ZoneName, ZoneType
```

* The zone list now includes **`10.168.192.in-addr.arpa`**. The other zones are `_msdcs.kashiflab.local`, `kashiflab.local`, `TrustAnchors`, and the built-in `0.in-addr.arpa`, `127.in-addr.arpa` and `255.in-addr.arpa`. All are type **Primary**.
* `nslookup 192.168.10.10` now returns **`Name: dc01.kashiflab.local`**, so reverse lookup works.
* `nslookup kashiflab.local` returns **`192.168.10.10`**.

> ℹ️ **About the "Server: UnKnown" line:** both `nslookup` commands still print *DNS request timed out* and *Server: UnKnown, Address: ::1*. This is `nslookup` trying to find the **name of the DNS server it is asking**, and it is asking the IPv6 loopback address `::1`, which has no PTR record. It does **not** mean DNS is broken: the answers (`dc01.kashiflab.local`, `192.168.10.10`) are correct. If I wanted to remove the line, I could set the adapter's DNS server to `192.168.10.10` instead of `127.0.0.1`, but I left it as it is.

![Reverse zone created, PTR record and nslookup](../../screenshots/phase-04-dns-and-dhcp/11.png)

---

## 4.4 Test DNS With My Own Record

**What these screenshots show:**

* I added a test **Host (A)** record named `testpc` pointing to `192.168.10.50`, then looked it up two ways:

```powershell
Add-DnsServerResourceRecordA -Name "testpc" -ZoneName "kashiflab.local" -IPv4Address 192.168.10.50
nslookup testpc.kashiflab.local
Resolve-DnsName dc01.kashiflab.local
```

* `nslookup testpc.kashiflab.local` returned **`192.168.10.50`**, so a new record is answered immediately.
* `Resolve-DnsName dc01.kashiflab.local` returned both an **AAAA** record (IPv6, `fe80::...`) and an **A** record (**`192.168.10.10`**), each with a TTL of 1200 seconds.
* To keep the lab clean, I deleted the test record. My first command had a typing mistake, `--RRType` with two dashes, and PowerShell refused it: *Cannot validate argument on parameter 'RRType'. The argument "--RRType" does not belong to the set ...* The corrected command, with one dash, ran with no output, which means success:

```powershell
Remove-DnsServerResourceRecord -ZoneName "kashiflab.local" --RRType A -Name "testpc" -Force     # wrong
Remove-DnsServerResourceRecord -ZoneName "kashiflab.local" -RRType A -Name "testpc" -Force      # correct
```
![Add the test record and look it up](../../screenshots/phase-04-dns-and-dhcp/12.png)

![Remove the test record](../../screenshots/phase-04-dns-and-dhcp/13.png)

---

## 4.5 Install the DHCP Role

**What DHCP does:** it gives every client an IP address, mask, DNS server and domain name automatically, so I do not type them by hand on each PC.

**What these screenshots show:**

* I opened a **new 64-bit PowerShell as Administrator**. The title bar must say `Administrator: Windows PowerShell`, without "(x86)". The DNS commands above ran in a window titled *Windows PowerShell (x86)*, but `Install-WindowsFeature` was **not recognized** there, because the 32-bit shell does not have the server management cmdlets.
* To check which kind of window I had, I ran `[Environment]::Is64BitProcess`. My first try had a typo (`[Enviornment]`), which gave *Unable to find type*. The corrected command printed **`True`**.
* The DHCP role then installed. The result is **Success: True**, **Restart Needed: No**, **Exit Code: Success**, feature result `{DHCP Server, DHCP Server Tools}`.

```powershell
[Environment]::Is64BitProcess
Install-WindowsFeature DHCP -IncludeManagementTools
```
![64-bit check and the install running](../../screenshots/phase-04-dns-and-dhcp/14.png)

![DHCP role installed, Success True](../../screenshots/phase-04-dns-and-dhcp/15.png)

---

## 4.6 Authorize DHCP in Active Directory

**Why authorize:** in a domain, a DHCP server does not hand out addresses until Active Directory **authorizes** it. This stops a rogue DHCP server (someone plugging in a router or running DHCP on a laptop) from giving out wrong addresses.

**What these screenshots show:**

* My first try, `Add-DhcpServerInc`, was a typo and PowerShell said *the term 'Add-DhcpServerInc' is not recognized*. The correct name ends in **InDC**.
* `netsh dhcp add securitygroups` printed *Command completed successfully*. It creates the **DHCP Administrators** and **DHCP Users** groups.
* `Restart-Service dhcpserver` printed two *"Waiting for service 'DHCP Server (dhcpserver)' to start..."* warnings. This is normal while the service restarts.
* `Get-DhcpServerInDC` lists **`192.168.10.10  dc01.kashiflab.local`**, which proves the server is authorized.

```powershell
Add-DhcpServerInDC -DnsName "dc01.kashiflab.local" -IPAddress 192.168.10.10
netsh dhcp add securitygroups
Restart-Service dhcpserver
Get-DhcpServerInDC
```
![Authorize the server](../../screenshots/phase-04-dns-and-dhcp/16.png)

![Get-DhcpServerInDC shows dc01](../../screenshots/phase-04-dns-and-dhcp/17.png)

---

## 4.7 Create the Scope and Set the Options

**What a scope is:** the pool of addresses the DHCP server may give out, plus the settings that go with them.

**What these screenshots show:**

* I created the scope **`KashifLab-LAN`**, `192.168.10.100` to `192.168.10.200`, mask `255.255.255.0`, lease **8 days**, State **Active**.
* I set the options every client receives: **DNS server `192.168.10.10`** and **DNS domain `kashiflab.local`**. There is no router in this lab, so I did not set a gateway.
* `Get-DhcpServerv4Scope` confirms the scope: ScopeId `192.168.10.0`, mask `255.255.255.0`, State **Active**, Start `192.168.10.100`, End `192.168.10.200`, Lease `8.00:00:00`.
* `Get-DhcpServerv4OptionValue` lists the options that clients will get:

| OptionId | Name | Value |
| :---: | :--- | :--- |
| 51 | Lease | `691200` seconds (8 days) |
| 15 | DNS Domain Name | `kashiflab.local` |
| 6 | DNS Servers | `192.168.10.10` |

```powershell
Add-DhcpServerv4Scope -Name "KashifLab-LAN" -StartRange 192.168.10.100 -EndRange 192.168.10.200 -SubnetMask 255.255.255.0 -LeaseDuration 8.00:00:00 -State Active
Set-DhcpServerv4OptionValue -ScopeId 192.168.10.0 -DnsServer 192.168.10.10 -DnsDomain "kashiflab.local"
Get-DhcpServerv4Scope
Get-DhcpServerv4OptionValue -ScopeId 192.168.10.0
```
![Create the scope and set the options](../../screenshots/phase-04-dns-and-dhcp/18.png)

![Scope and options verified](../../screenshots/phase-04-dns-and-dhcp/19.png)

---

## 4.8 Check DHCP in the DHCP Console

**What these screenshots show:**

* In **Server Manager > Tools** the **DHCP** console is now listed, and the dashboard shows **Roles: 4** (AD DS, DHCP, DNS, File and Storage Services). The yellow warning on the flag is the DHCP post-install notice. I did the same work (authorization and security groups) with commands in section 4.6.
* In the DHCP console, `dc01.kashiflab.local > IPv4 > Scope [192.168.10.0] KashifLab-LAN` is **active**, with the **Address Pool** (`192.168.10.100` to `192.168.10.200`) and **Scope Options** (006 DNS Servers, 015 DNS Domain Name).

![Server Manager, Tools, DHCP](../../screenshots/phase-04-dns-and-dhcp/20.png)

![DHCP console, scope active](../../screenshots/phase-04-dns-and-dhcp/21.png)

![Address Pool and Scope Options](../../screenshots/phase-04-dns-and-dhcp/22.png)

---

## 4.9 Snapshot

I took a VirtualBox snapshot named **`Phase4-dns-dhcp-ready`** (**Machine > Take Snapshot**). If a later phase goes wrong, I can return to a working DNS and DHCP setup in seconds.

![Snapshot Phase4-dns-dhcp-ready](../../screenshots/phase-04-dns-and-dhcp/23.png)

---

## 4.10 How the DHCP Test Will Work Later

DHCP follows the four steps **DORA**:

1. **Discover:** a new client shouts "is there a DHCP server?" (broadcast).
2. **Offer:** the server offers an address from the scope.
3. **Request:** the client says "I accept that address."
4. **Acknowledge:** the server confirms the lease.

The real test happens in **Phase 8**, when the Windows 11 client is connected to the `adlab` network. It should receive an address in `192.168.10.100` to `192.168.10.200` with DNS `192.168.10.10`, and then join the domain. **Rules for this lab:** static addresses stay in `.1` to `.99`, and I must **not** enable VirtualBox's own DHCP server on `adlab`, because two DHCP servers on one network cause a rogue DHCP conflict.

---

## 4.11 Problems I Met in This Phase

| Problem | Cause | Fix |
| :--- | :--- | :--- |
| `nslookup` still shows *Server: UnKnown* after creating the reverse zone | `nslookup` asks `::1` (IPv6 loopback) for its own name, and there is no PTR for it | Harmless. The answers are correct. Optional: set the adapter DNS to `192.168.10.10` |
| `Remove-DnsServerResourceRecord ... --RRType` fails | Two dashes instead of one | Use `-RRType A` |
| `Install-WindowsFeature` is not recognized | The 32-bit **Windows PowerShell (x86)** window does not have the server management cmdlets | Open the 64-bit **Windows PowerShell** as Administrator and check `[Environment]::Is64BitProcess` returns `True` |
| `[Enviornment]` gives *Unable to find type* | Typo in `Environment` | `[Environment]::Is64BitProcess` |
| `Add-DhcpServerInc` is not recognized | Typo, the name ends in `InDC` | `Add-DhcpServerInDC` |
| Waiting-for-service warnings after `Restart-Service dhcpserver` | The service is restarting | Normal. Wait, then run `Get-DhcpServerInDC` |

---

## 4.12 All Commands Used in This Phase

```powershell
# DNS: reverse zone and PTR record
Add-DnsServerPrimaryZone -NetworkId "192.168.10.0/24" -ReplicationScope Domain
Add-DnsServerResourceRecordPtr -Name "10" -ZoneName "10.168.192.in-addr.arpa" -PtrDomainName "dc01.kashiflab.local"
Get-DnsServerZone | Select ZoneName, ZoneType
nslookup 192.168.10.10
nslookup kashiflab.local

# DNS: test record, then remove it
Add-DnsServerResourceRecordA -Name "testpc" -ZoneName "kashiflab.local" -IPv4Address 192.168.10.50
nslookup testpc.kashiflab.local
Resolve-DnsName dc01.kashiflab.local
Remove-DnsServerResourceRecord -ZoneName "kashiflab.local" -RRType A -Name "testpc" -Force

# DHCP: install (in a 64-bit PowerShell)
[Environment]::Is64BitProcess
Install-WindowsFeature DHCP -IncludeManagementTools

# DHCP: authorize in AD, create security groups, restart, verify
Add-DhcpServerInDC -DnsName "dc01.kashiflab.local" -IPAddress 192.168.10.10
netsh dhcp add securitygroups
Restart-Service dhcpserver
Get-DhcpServerInDC

# DHCP: scope and options
Add-DhcpServerv4Scope -Name "KashifLab-LAN" -StartRange 192.168.10.100 -EndRange 192.168.10.200 -SubnetMask 255.255.255.0 -LeaseDuration 8.00:00:00 -State Active
Set-DhcpServerv4OptionValue -ScopeId 192.168.10.0 -DnsServer 192.168.10.10 -DnsDomain "kashiflab.local"
Get-DhcpServerv4Scope
Get-DhcpServerv4OptionValue -ScopeId 192.168.10.0
```

---

## 4.13 What I Learned

* **AD and DNS are tied together.** The SRV records (`_ldap`, `_kerberos`, `_gc`, `_kpasswd`) are how clients find the Domain Controller. Never edit them by hand.
* A **forward zone** turns names into IPs, a **reverse zone** turns IPs into names (PTR records).
* A DHCP scope is a **pool plus options**: the pool is the address range, and the options give clients the DNS server and domain.
* A DHCP server must be **authorized in Active Directory** before it works, which protects the network from rogue DHCP servers.
* The **32-bit PowerShell** window lacks some server cmdlets. Always check the window title.
* Small typing mistakes (`--RRType`, `InDC`, `Environment`) are the most common PowerShell errors, and the error text tells you what is wrong.

---

[🏠 Back to README](../../README.md) · [← Phase 03: Install AD DS and Create the Domain](../phase-03-install-ad-ds/README.md) · [Phase 05: OUs, Users and Groups →](../phase-05-ous-users-groups/README.md)