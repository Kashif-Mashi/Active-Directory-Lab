# Phase 9 - Kali Linux: Verify and Scan the Lab

[🏠 Back to README](../../README.md) · [← Phase 08: Join the Windows 11 Client](../phase-08-windows11-client-join/README.md) · [Phase 10: Blue Team Audit and Hardening →](../phase-10-blue-team-audit-harden/README.md)

> 🐉 **The Kali Linux installation is not shown in this phase.** I skipped it to keep this phase short. If you want the complete installation steps, follow my guide here:
> [Chapter 4 – Installing Kali Linux (PDF)](https://github.com/Kashif-Mashi/Blue-Team-Handbook/blob/main/Security-Operations/Kali%20Linux%20Guide/Chapter%204%20%E2%80%93%20Installing%20Kali%20Linux.pdf)
> This phase starts **after** Kali is installed and can boot to the desktop.

> ⚠️ **Only my own lab.** Every scan in this phase targets `192.168.10.0/24`, the isolated Internal Network `adlab`. I never scan a network that I do not own.

---

## 9.0 Goal and Plan

Until now I checked the lab from the inside. In this phase I look at it from the outside, like a person on the same network would. This is the first step of blue team work: **know what an outsider can see**, and then check that the logs show it.

| Item | Value |
| :--- | :--- |
| VM | `KALI01` (Kali Linux), VirtualBox VM named `Kali client` |
| Hostname and user | `kali`, user `kashif` |
| Resources | 2048 MB RAM, 2 CPU, 20 GB disk, 128 MB video memory |
| Network | Internal Network `adlab` |
| IP address | `192.168.10.30/24` (fixed, outside the DHCP range `.100` to `.200`) |
| DNS server | `192.168.10.10` (`DC01`), search domain `kashiflab.local` |
| Target | `DC01` at `192.168.10.10` |

**Terms used in this phase:**

| Term | Meaning |
| :--- | :--- |
| **Nmap** | A tool that finds live hosts and open ports on a network |
| **Host discovery (`-sn`)** | Checks which addresses answer, without scanning ports |
| **Port** | A numbered door on a computer. An open port means a service is listening |
| **SRV record** | A DNS record that tells a client where a service lives, for example the LDAP server of the domain |
| **SMB** | The protocol Windows uses for file shares (ports 139 and 445) |
| **Null / anonymous session** | Connecting to SMB without a user name and password |
| **Event ID 4625** | Windows Security log entry: *an account failed to log on* |
| **Logon Type** | How the logon was tried. `2` = at the keyboard, `3` = over the network, `7` = unlocking the screen |
| **Sub Status** | The exact reason for a failed logon, for example `0xC000006A` = wrong password |

> 📘 **Theory for this phase:** read the **Network Scanning** and **Windows Logging** sections in [THEORY.md](../../THEORY.md).

---

## 9.1 Prepare and Start Kali

**What these screenshots show:**

* In the VirtualBox Manager the `Kali client` VM is selected. Its details show **Base Memory 2048 MB**, **2 processors**, **Video Memory 128 MB** (raised from 16 MB so the desktop runs smoothly) and **Adapter 1: Internal Network `adlab`**.
* `DC01` is already **Running**. `Window client` stays **Saved**, so it uses no RAM. Only `DC01` and `KALI01` need to run in this phase.
* In the second screenshot `Kali client` is **Running**.

![Kali client settings, powered off, Internal Network adlab](../../screenshots/phase-09-kali-verify-scan/1.png)

![Kali client running](../../screenshots/phase-09-kali-verify-scan/2.png)

---

## 9.2 Give Kali a Fixed IP Address

**What these screenshots show:**

* In a terminal, `ip a` shows `eth0` with **`192.168.10.101/24`**, marked **dynamic**. This is a DHCP lease from `DC01` (the scope starts at `.100`).
* `nmcli con show` lists the connection **`Wired connection 1`** on `eth0`.
* I changed it to a manual address with `nmcli con mod`: address `192.168.10.30/24`, DNS `192.168.10.10`, search domain `kashiflab.local`. `sudo` asked for my password (hidden). There is **no gateway**, because the lab has no router.
* `nmcli con up` printed **Connection successfully activated**.
* A second `ip a` shows `eth0` with **`192.168.10.30/24`**, now without the word *dynamic*.

![ip a with a DHCP address and nmcli commands](../../screenshots/phase-09-kali-verify-scan/3.png)

![ip a with the fixed address 192.168.10.30](../../screenshots/phase-09-kali-verify-scan/4.png)

```bash
ip a
nmcli con show
sudo nmcli con mod "Wired connection 1" ipv4.method manual \
  ipv4.addresses 192.168.10.30/24 ipv4.dns 192.168.10.10 \
  ipv4.dns-search kashiflab.local
sudo nmcli con up "Wired connection 1"
ip a
```

---

## 9.3 Test the Connection and DNS

**What this screenshot shows:**

* `ping -c 4 192.168.10.10` got 4 replies out of 4, **0% packet loss**, `ttl=128` (a Windows machine) and about 1.5 ms.
* `nslookup kashiflab.local 192.168.10.10` answered from `192.168.10.10#53` and returned `192.168.10.10` for the domain name.
* `nslookup -type=SRV _ldap._tcp.kashiflab.local 192.168.10.10` returned **`dc01.kashiflab.local`** on port **389**. This is the record a client uses to find a domain controller.
* I then created a working folder `~/lab` for the scan results and started the first Nmap scan.

![ping, nslookup, SRV record and the start of nmap](../../screenshots/phase-09-kali-verify-scan/5.png)

```bash
ping -c 4 192.168.10.10
nslookup kashiflab.local 192.168.10.10
nslookup -type=SRV _ldap._tcp.kashiflab.local 192.168.10.10
mkdir ~/lab && cd ~/lab
```

---

## 9.4 Find Hosts and Open Ports with Nmap

**What this screenshot shows:**

* **Host discovery:** `sudo nmap -sn 192.168.10.0/24 -oN hosts.txt` scanned 256 addresses in about 2 seconds and found **2 hosts up**: `Dc01.kashiflab.local` (`192.168.10.10`) and `192.168.10.30` (Kali itself). `CLIENT01` does not show because that VM is saved.
* **Port scan:** I scanned only the ports an AD domain controller normally uses, with service detection (`-sV`), and saved the result to `dc01-ports.txt`.

| Port | State | What Nmap found | What it is for |
| :--- | :--- | :--- | :--- |
| 53 | open | Simple DNS Plus | Domain names |
| 88 | open | Microsoft Windows Kerberos | Login tickets |
| 135 | open | Microsoft Windows RPC | Windows internal calls |
| 139 | open | netbios-ssn | Old file sharing name service |
| 389 | open | Microsoft Windows Active Directory LDAP (Domain: `kashiflab.local`) | Directory queries |
| 445 | open | microsoft-ds | SMB file shares |
| 464 | open | kpasswd5 | Password change |
| 593 | open | RPC over HTTP | Windows internal calls |
| 636 | open | tcpwrapped | LDAP over SSL |
| 3268 | open | Microsoft Windows Active Directory LDAP | Global Catalog |
| 3269 | open | tcpwrapped | Global Catalog over SSL |
| 3389 | **filtered** | ms-wbt-server | Remote Desktop, blocked by the Windows firewall |

* The service info line says **Host: DC01; OS: Windows**. Nmap also read the domain name `kashiflab.local` and the site `Default-First-Site-Name` from the LDAP service. So anyone on the network can learn the domain name.
* `tcpwrapped` on 636 and 3269 means the port accepted the connection and closed it. This often happens when no certificate is installed for LDAP over SSL.

![nmap host discovery and the AD port scan](../../screenshots/phase-09-kali-verify-scan/6.png)

```bash
sudo nmap -sn 192.168.10.0/24 -oN hosts.txt
sudo nmap -sV -p 53,88,135,139,389,445,464,593,636,3268,3269,3389 192.168.10.10 -oN dc01-ports.txt
```

---

## 9.5 Check the File Shares from Kali

**What these screenshots show:**

* **Without a login:** `smbclient -L //192.168.10.10 -N` printed *Anonymous login successful*, but the share list is **empty**. The server allows the anonymous connection, but it does not list any share to it.
* **With `ali.raza`:** after typing the password at the prompt, the list shows `ADMIN$`, `C$`, `HR`, `IPC$`, `IT`, `NETLOGON`, `Public`, `Sales` and `SYSVOL`. `HR` is in the list because the share permission is open to `Authenticated Users` (Phase 6). Access-Based Enumeration hides files **inside** a share, not the share name.
* The lines *Reconnecting with SMB1* and *Unable to connect with SMB1* are good news: **SMB1 is not available** on `DC01`.
* **`IT` share:** `ali.raza` can open it and `ls` shows `readme.txt` and `test.txt`. The 0 byte `test.txt` is the file I created from `CLIENT01` in Phase 8, so the same data is seen from two machines.
* **`HR` share:** the share opens, but `ls` returns **`NT_STATUS_ACCESS_DENIED listing \*`**. The NTFS permission from Phase 6 stops `ali.raza`.
* **Wrong password:** `smbclient -L` with a wrong password for `ali.raza` fails with **`NT_STATUS_LOGON_FAILURE`**. I did this on purpose to create a log entry (see 9.6). Then I repeated it with the right password and the share list came back.
* I typed every password at the prompt. It is never written in the command, in my notes or in a screenshot.

![smbclient anonymous login and the share list for ali.raza](../../screenshots/phase-09-kali-verify-scan/7.png)

![IT share allowed, HR share denied, wrong password fails](../../screenshots/phase-09-kali-verify-scan/8.png)

![HR share denied and the share list after the right password](../../screenshots/phase-09-kali-verify-scan/9.png)

```bash
smbclient -L //192.168.10.10 -N
smbclient -L //192.168.10.10 -U 'KASHIFLAB\ali.raza'
smbclient //192.168.10.10/IT -U 'KASHIFLAB\ali.raza'
smbclient //192.168.10.10/HR -U 'KASHIFLAB\ali.raza'
```

> 💡 Run these commands **one at a time**. If you paste all four together, the password prompts mix up.

---

## 9.6 What `DC01` Logged

Every failed logon from Kali is a **4625** event in the Security log of `DC01`. I read them with `Get-WinEvent`.

### The wrong password for `ali.raza`

**What this screenshot shows:**

* Time `12:57:10 PM`, **Logon Type 3** (network).
* Account that failed: **`ali.raza`**, domain **`KASHIFLAB`**.
* Status `0xC000006D` with **Sub Status `0xC000006A`**: the user exists but the **password is wrong**.
* Network information: workstation name **`KALI`**, source address **`192.168.10.30`**. The log shows exactly where the attempt came from.
* Authentication package **NTLM**.

![Event 4625 for ali.raza from KALI](../../screenshots/phase-09-kali-verify-scan/10.png)

### The user name that does not exist

**What this screenshot shows:**

* Time `12:52:29 PM`, Logon Type 3.
* Account that failed: **`kashif`** in the domain **`WORKGROUP`**, Sub Status **`0xC0000064`**: this user **does not exist** on the domain.
* Workstation `KALI`, source `192.168.10.30`.
* This is most likely the anonymous check from 9.5: when no user is given, `smbclient` sends the current Linux user name (`kashif`).

![Event 4625 for kashif from KALI](../../screenshots/phase-09-kali-verify-scan/11.png)

### A typing mistake on DC01 itself

**What these screenshots show:**

* Time `12:40:42 PM`, **Logon Type 7** (unlock).
* Account that failed: **`Administrator`** in `KASHIFLAB`, Sub Status `0xC000006A` (wrong password).
* Workstation `DC01`, source address **`127.0.0.1`**, process `svchost.exe`, logon process `User32`.
* This is **not an attack**. It is me typing the wrong password when I unlocked the `DC01` screen. The local address `127.0.0.1` and Logon Type 7 show that it came from the machine itself.

![Event 4625 for Administrator from DC01 itself](../../screenshots/phase-09-kali-verify-scan/12.png)

![Rest of the same event, logon process User32](../../screenshots/phase-09-kali-verify-scan/13.png)

### One table for all events

**What this screenshot shows:**

A short PowerShell script reads the last five 4625 events and prints only the useful fields: time, user, domain, logon type, sub status, workstation and source IP.

| Time | User | Domain | Type | Sub Status | Workstation | Source IP | Meaning |
| :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 12/12 12:57:10 PM | `ali.raza` | KASHIFLAB | 3 | `0xc000006a` | KALI | `192.168.10.30` | Wrong password from Kali (my test) |
| 12/12 12:52:29 PM | `kashif` | WORKGROUP | 3 | `0xc0000064` | KALI | `192.168.10.30` | User does not exist, from Kali |
| 12/12 12:40:42 PM | `Administrator` | KASHIFLAB | 7 | `0xc000006a` | DC01 | `127.0.0.1` | My typing mistake at the DC01 lock screen |
| 12/10 5:16:41 PM | `Administrator` | KASHIFLAB | 7 | `0xc000006a` | DC01 | `127.0.0.1` | Same, earlier |
| 12/10 12:19:37 PM | `Administrator` | DC01 | 2 | `0xc000006a` | DC01 | `127.0.0.1` | Wrong password at the DC01 keyboard, earlier |

![Table of the last five 4625 events](../../screenshots/phase-09-kali-verify-scan/14.png)

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625} -MaxEvents 5 | ForEach-Object {
  $d=@{}; ([xml]$_.ToXml()).Event.EventData.Data | ForEach-Object { $d[$_.Name]=$_.'#text' }
  [pscustomobject]@{Time=$_.TimeCreated; User=$d.TargetUserName; Domain=$d.TargetDomainName; Type=$d.LogonType; SubStatus=$d.SubStatus; Workstation=$d.WorkstationName; SourceIP=$d.IpAddress}
} | Format-Table -AutoSize
```

> 💡 **How a defender reads this:** *Source IP* and *Workstation* tell where it came from. *Logon Type* tells how. *Sub Status* tells why: `0xC000006A` (user exists, wrong password) versus `0xC0000064` (user does not exist). Many `0xC0000064` events from one IP usually mean someone is guessing user names.

---

## 9.7 Results and Findings

| Test | Expected | Result | Screenshots |
| :--- | :--- | :-: | :-: |
| Kali has the fixed address `192.168.10.30` | Address set, DNS `192.168.10.10` | ✅ | 3, 4 |
| `ping` and `nslookup` to `DC01` | Replies and name resolves | ✅ | 5 |
| SRV record for LDAP | `dc01.kashiflab.local` port 389 | ✅ | 5 |
| Host discovery | `DC01` and Kali found | ✅ | 6 |
| AD ports on `DC01` | DNS, Kerberos, LDAP, SMB open | ✅ | 6 |
| RDP (3389) from outside | Blocked | ✅ filtered | 6 |
| SMB1 | Not available | ✅ | 7 |
| `IT` share as `ali.raza` | Allowed | ✅ | 8 |
| `HR` share as `ali.raza` | Access denied | ✅ | 8, 9 |
| Failed logon is logged | 4625 with the IP of Kali | ✅ | 10, 11, 14 |
| Anonymous LDAP query (`ldapsearch`, optional) | Not tested | ⏳ Not done | none |

**What I found, and what Phase 10 should look at:**

| Observation | Why it matters | Idea for Phase 10 |
| :--- | :--- | :--- |
| Failed logons were logged, but **no account got locked** | The account lockout threshold is `0` (Phase 5), so wrong passwords never lock an account | Set a lockout threshold and watch for Event 4740 |
| Anonymous SMB connection is accepted, with an empty share list | The server talks to anyone, but gives away nothing | Check the anonymous access settings |
| Share names (`HR`, `IT`, `Sales`) are visible to any signed-in user | Names leak a little, the data is still protected by NTFS | Accept, or tighten share permissions |
| Domain name and site are readable from LDAP | Normal for a domain controller | Accept, nothing to fix |
| LDAP over SSL (636, 3269) returns `tcpwrapped` | Probably no certificate is installed | Optional, for a real network |
| SMB1 is off and RDP is filtered | Good defaults | Keep them |

---

## 9.8 Snapshots

**What these screenshots show:**

* I took a snapshot named **`Phase9-kali-ready`** of `DC01` (the VM window title shows it was still running).
* The VirtualBox Manager then lists `Dc-01` with the snapshot `Phase9-kali-ready`, `Window client` still on `Phase8-client-joined`, and `Kali client` with its own `Phase9-kali-ready` snapshot. All three VMs are in the **Saved** state.

![Take Snapshot dialog on DC01, Phase9-kali-ready](../../screenshots/phase-09-kali-verify-scan/15.png)

![VirtualBox Manager with the snapshots and Saved states](../../screenshots/phase-09-kali-verify-scan/16.png)

---

## 9.9 Things to Watch in This Phase

| Problem | What happens | Fix |
| :--- | :--- | :--- |
| Kali is still on DHCP | It gets `192.168.10.101` and the address can change | Set the fixed address `192.168.10.30` with `nmcli` |
| Connection name is different | `nmcli con mod` says the connection is not found | Run `nmcli con show` and use the real name |
| Several commands pasted at once | Password prompts get mixed up | Run `smbclient` commands one at a time |
| Kali is on the Internal Network | No internet, so `apt install` fails | Install tools first, or switch the adapter to NAT for a moment and back to `adlab` |
| `CLIENT01` is not shown in host discovery | The VM is saved, so it is not on the network | Start it if you want to scan it |
| Kali and `DC01` show different time zones | Times in the logs look different | Compare the minute and the source IP, not the hour |
| Snapshot name typed with a trailing dot | The Kali snapshot is listed as `Phase9-kali-ready.` | Rename it in the Snapshots tab and remove the dot |
| Not enough RAM | VirtualBox shows `VERR_NO_PAGE_MEMORY` | Run only `DC01` and `KALI01`, and keep the client saved |

---

## 9.10 All Commands Used in This Phase

**On `KALI01` (terminal):**

```bash
ip a
nmcli con show
sudo nmcli con mod "Wired connection 1" ipv4.method manual \
  ipv4.addresses 192.168.10.30/24 ipv4.dns 192.168.10.10 \
  ipv4.dns-search kashiflab.local
sudo nmcli con up "Wired connection 1"

ping -c 4 192.168.10.10
nslookup kashiflab.local 192.168.10.10
nslookup -type=SRV _ldap._tcp.kashiflab.local 192.168.10.10

mkdir ~/lab && cd ~/lab
sudo nmap -sn 192.168.10.0/24 -oN hosts.txt
sudo nmap -sV -p 53,88,135,139,389,445,464,593,636,3268,3269,3389 192.168.10.10 -oN dc01-ports.txt

smbclient -L //192.168.10.10 -N
smbclient -L //192.168.10.10 -U 'KASHIFLAB\ali.raza'
smbclient //192.168.10.10/IT -U 'KASHIFLAB\ali.raza'
smbclient //192.168.10.10/HR -U 'KASHIFLAB\ali.raza'
```

**On `DC01` (PowerShell as Administrator):**

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625} -MaxEvents 3 | Format-List TimeCreated, Message

Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625} -MaxEvents 5 | ForEach-Object {
  $d=@{}; ([xml]$_.ToXml()).Event.EventData.Data | ForEach-Object { $d[$_.Name]=$_.'#text' }
  [pscustomobject]@{Time=$_.TimeCreated; User=$d.TargetUserName; Domain=$d.TargetDomainName; Type=$d.LogonType; SubStatus=$d.SubStatus; Workstation=$d.WorkstationName; SourceIP=$d.IpAddress}
} | Format-Table -AutoSize
```

---

## 9.11 What I Learned

* **An outsider sees a lot.** Without any login, Nmap told me the open ports, that this is a Windows domain controller, and the domain name.
* **Closed and filtered ports help.** SMB1 is off and RDP is blocked, so there is less to attack.
* **Permissions work from another machine too.** `ali.raza` could open `IT` and was denied on `HR`, the same result as on `CLIENT01`.
* **Windows logs the source.** Event 4625 gives the user, the reason, the logon type, the workstation name and the IP address of the attacker.
* **Sub Status tells the story.** `0xC000006A` means the user exists with a wrong password. `0xC0000064` means the user does not exist.
* **Not every failed logon is an attack.** Three of the five events were my own typing mistakes on `DC01`. A defender must read the source and the logon type before reacting.
* **Logging without a lockout is not enough.** The wrong passwords were recorded, but nothing stopped unlimited guessing. This is the first job for Phase 10.

---

[🏠 Back to README](../../README.md) · [← Phase 08: Join the Windows 11 Client](../phase-08-windows11-client-join/README.md) · [Phase 10: Blue Team Audit and Hardening →](../phase-10-blue-team-audit-harden/README.md)