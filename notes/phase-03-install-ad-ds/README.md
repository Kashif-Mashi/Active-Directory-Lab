# Phase 3 - Install Windows Server, Install AD DS and Create the Domain

[🏠 Back to README](../../README.md) · [← Phase 02: Domain Controller VM](../phase-02-domain-controller-vm/README.md) · [Phase 04: DNS and DHCP →](../phase-04-dns-and-dhcp/README.md)

---

## 3.0 Goal and Plan

| Item | Value |
| :--- | :--- |
| Server | `DC01`, Windows Server 2019 Standard Evaluation (Desktop Experience) |
| VM settings | 2048 MB RAM, 2 CPUs, 40 GB dynamic disk, Hyper-V paravirtualization, Nested Paging |
| Lab network | Internal Network `adlab`, `192.168.10.0/24` |
| Server IP | `192.168.10.10` (static), DNS `127.0.0.1` |
| Domain (forest root) | `kashiflab.local` |
| NetBIOS name | `KASHIFLAB` |
| Roles installed | Active Directory Domain Services (AD DS) and DNS |

> 📘 **Theory for this phase:** read the Active Directory sections in [THEORY.md](../../THEORY.md): domain controller, forest and domain, and how DNS SRV records let clients find a Domain Controller.

---

## 3.1 Start the VM and Boot the Installer

**What these screenshots show:**

* In the VirtualBox Manager I selected `Dc01` and clicked **Start**. The status changes to **Starting**, and the details panel confirms the settings used for this install: Base Memory **2048 MB**, **2** processors, Acceleration **Nested Paging, Hyper-V Paravirtualization**, a **40 GB** `Dc01.vdi` disk, the Server 2019 ISO on SATA Port 1, **Adapter 1: Internal Network `adlab`**, and **Adapter 2: NAT**.
* The VM boots from the ISO: first the black **Loading files...** bar, then the **Windows logo**.
* **Windows Setup** opens with the language page: Language **English (United States)**, Time and currency format **English (United States)**, Keyboard **US**. I clicked **Next**, then **Install now**.
* Setup shows **Setup is starting** for a short while. This is the screen that used to freeze before I fixed the host (see [Troubleshooting](../troubleshooting/README.md)). This time it moved on in seconds.

**📸 Screenshot 1: VirtualBox Manager, Dc01 starting**

![VirtualBox Manager, Dc01 starting](../../screenshots/phase-03-install-ad-ds/1.png)

**📸 Screenshot 2: Loading files**

![Loading files](../../screenshots/phase-03-install-ad-ds/2.png)

**📸 Screenshot 3: Windows logo while booting the installer**

![Windows logo while booting the installer](../../screenshots/phase-03-install-ad-ds/3.png)

**📸 Screenshot 4: Windows Setup, language and keyboard**

![Windows Setup, language and keyboard](../../screenshots/phase-03-install-ad-ds/4.png)

**📸 Screenshot 5: Install now**

![Install now](../../screenshots/phase-03-install-ad-ds/5.png)

**📸 Screenshot 6: Setup is starting**

![Setup is starting](../../screenshots/phase-03-install-ad-ds/6.png)

---

## 3.2 Choose the Edition, Installation Type and Disk

**What these screenshots show:**

* **Select the operating system you want to install.** Four evaluation editions are listed:
  1. Windows Server 2019 Standard Evaluation (Server Core)
  2. Windows Server 2019 Standard Evaluation **(Desktop Experience)**
  3. Windows Server 2019 Datacenter Evaluation (Server Core)
  4. Windows Server 2019 Datacenter Evaluation (Desktop Experience)

  I selected **row 2, Standard Evaluation (Desktop Experience)**. The screenshot shows the list when it first appears, with the first row highlighted by default. The full graphical desktop in section 3.4 proves the Desktop Experience edition was installed.

> ⚠️ **Pick the right edition.** The entries without "(Desktop Experience)" are **Server Core**: no desktop, only a command line. The description text under the list says so. For this lab, where every step needs a screenshot, use the Desktop Experience entry.

* **Which type of installation do you want?** **Upgrade** is unavailable on a blank disk, so I chose **Custom: Install Windows only (advanced)**.
* **Where do you want to install Windows?** A single `Drive 0 Unallocated Space`, **40.0 GB** total and **40.0 GB** free. I selected it and clicked **Next**. Setup creates the partitions itself.

**📸 Screenshot 7: Select the operating system**

![Select the operating system](../../screenshots/phase-03-install-ad-ds/7.png)

**📸 Screenshot 8: Which type of installation**

![Which type of installation](../../screenshots/phase-03-install-ad-ds/8.png)

**📸 Screenshot 9: Where to install Windows (40 GB)**

![Where to install Windows (40 GB)](../../screenshots/phase-03-install-ad-ds/9.png)

---

## 3.3 Installation, Restart and Administrator Password

**What these screenshots show:**

* **Installing Windows:** the steps are *Copying Windows files*, *Getting files ready for installation*, *Installing features*, *Installing updates* and *Finishing up*. The screenshot shows the first step ticked and the second at 0%.
* **Windows needs to restart to continue:** a countdown ("Restarting in 4 seconds"). I did not press any key at the "Press any key to boot from CD or DVD" prompt after the restart, so the VM booted from the new disk.
* **Customize settings:** the built-in `Administrator` account needs a password. I typed it twice and clicked **Finish**. (Use a strong password, store it safely and never put it in screenshots or notes.)

**📸 Screenshot 10: Installing Windows**

![Installing Windows](../../screenshots/phase-03-install-ad-ds/10.png)

**📸 Screenshot 11: Windows needs to restart**

![Windows needs to restart](../../screenshots/phase-03-install-ad-ds/11.png)

**📸 Screenshot 12: Customize settings, Administrator password**

![Customize settings, Administrator password](../../screenshots/phase-03-install-ad-ds/12.png)

---

## 3.4 First Sign-in and Server Manager

**What these screenshots show:**

* The **lock screen** says *Press Ctrl+Alt+Delete to unlock*. A normal `Ctrl + Alt + Del` would go to my laptop, not the VM.
* In the VM window I used **Input > Keyboard > Insert Ctrl-Alt-Del** (host shortcut: `Right Ctrl + Del`).
* The sign-in screen shows the **Administrator** account. I typed the password and pressed Enter.
* Windows shows a **Networks** panel asking whether this PC should be discoverable by other PCs and devices on the network. Server Manager starts loading behind it.
* **Server Manager** opens with a *Try managing servers with Windows Admin Center* pop-up (I ticked "Don't show this message again" and closed it). The dashboard shows **Roles: 1** (File and Storage Services). The red **Services 1** under Local Server is normal on a fresh install.

**📸 Screenshot 13: Lock screen**

![Lock screen](../../screenshots/phase-03-install-ad-ds/13.png)

**📸 Screenshot 14: Input, Keyboard, Insert Ctrl-Alt-Del**

![Input, Keyboard, Insert Ctrl-Alt-Del](../../screenshots/phase-03-install-ad-ds/14.png)

**📸 Screenshot 15: Administrator sign-in**

![Administrator sign-in](../../screenshots/phase-03-install-ad-ds/15.png)

**📸 Screenshot 16: Network discovery question**

![Network discovery question](../../screenshots/phase-03-install-ad-ds/16.png)

**📸 Screenshot 17: Server Manager first start**

![Server Manager first start](../../screenshots/phase-03-install-ad-ds/17.png)

---

## 3.5 Rename the Server

**What these screenshots show:**

* I opened **PowerShell as Administrator**: Start menu, typed `power`, right-click **Windows PowerShell**, **Run as administrator**. All the commands in this phase run **inside the VM**, never on my laptop.
* My first attempts used the wrong parameter name and PowerShell refused them. The correct parameter is **`-NewName`**, not `-NetName`.

```powershell
Rename-Computer -NetName "DC01" -Restart      # wrong: parameter does not exist
Rename-Computer -NetName "DC-01" -Restart     # wrong
Rename-Computer -NetName "Dc-01" -Restart     # wrong
Rename-Computer -NewName "Dc01" -Restart      # correct
```

The error was: *"A parameter cannot be found that matches parameter name 'NetName'."* The last command renamed the computer and restarted it. Computer names are not case-sensitive. Active Directory later shows the name in capitals as `DC01`.

**📸 Screenshot 18: Start menu, Run as administrator**

![Start menu, Run as administrator](../../screenshots/phase-03-install-ad-ds/18.png)

**📸 Screenshot 19: The rename command typed with the wrong parameter**

![The rename command typed with the wrong parameter](../../screenshots/phase-03-install-ad-ds/19.png)

**📸 Screenshot 20: The errors and the corrected command**

![The errors and the corrected command](../../screenshots/phase-03-install-ad-ds/20.png)

---

## 3.6 Static IP, DNS and Time Zone

**Why a fixed IP:** a Domain Controller must always be at the same address, because every client uses it for DNS and logon.

**What these screenshots show:**

* `Get-NetAdapter` lists two network cards. Because I recreated the VM, the MAC addresses differ from Phase 1, so I checked the current ones:

| Adapter name | MAC address | Role |
| :--- | :--- | :--- |
| `Ethernet` | `08-00-27-00-A8-EC` | Adapter 1, internal network `adlab` |
| `Ethernet 2` | `08-00-27-03-6A-AA` | Adapter 2, NAT |

* My first try, `Get-NetAdapter -AddressFamily IPv4`, failed, because `-AddressFamily` belongs to a different command. The right command is **`Get-NetIPAddress`**:
  * `Ethernet 2` has `10.0.3.15`, so it is the **NAT** card (`10.0.3.x` because it is the second NAT adapter).
  * `Ethernet` has `169.254.56.254`, an **APIPA** address, so it is the internal card with no DHCP server yet.
* I set the static IP on the internal card (`Ethernet`), then DNS and the time zone:

```powershell
Get-NetAdapter | Select Name, MacAddress, Status
Get-NetIPAddress -AddressFamily IPv4 | Select InterfaceAlias, IPAddress
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.10.10 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
Set-TimeZone -Id "Pakistan Standard Time"
```

* `New-NetIPAddress` prints the address twice, once for the `ActiveStore` (AddressState *Tentative*) and once for the `PersistentStore` (AddressState *Invalid*). This is normal and settles after a moment.
* DNS is `127.0.0.1` because **this server will be its own DNS server**.
* `ipconfig /all` verifies it. Host Name `Dc01`. Adapter `Ethernet`: DHCP Enabled **No**, IPv4 **192.168.10.10**, mask **255.255.255.0**, DNS Servers **127.0.0.1**. Adapter `Ethernet 2`: DHCP Yes, `10.0.3.15`, gateway `10.0.3.2`.

**📸 Screenshot 21: Adapters, MAC addresses and IPs (and a wrong-parameter error)**

![Adapters, MAC addresses and IPs](../../screenshots/phase-03-install-ad-ds/21.png)

**📸 Screenshot 22: Static IP, DNS and time zone commands**

![Static IP, DNS and time zone commands](../../screenshots/phase-03-install-ad-ds/22.png)

**📸 Screenshot 23: `ipconfig /all` showing 192.168.10.10**

![ipconfig /all showing 192.168.10.10](../../screenshots/phase-03-install-ad-ds/23.png)

---

## 3.7 Remove the NAT Adapter and Install the AD DS Role

**Why remove the NAT card:** a Domain Controller with two network cards registers both addresses in DNS. The NAT address (`10.0.3.15`) is wrong for the domain, and clients on the lab network could get it and fail to log on. So the DC must have only the lab network card.

**What these screenshots show:**

* I switched off **Adapter 2** in the VirtualBox VM settings. Because the card no longer exists, `Disable-NetAdapter -Name "Ethernet 2"` correctly answers *"No MSFT_NetAdapter objects found with property 'Name' equal to 'Ethernet 2'"*, and `Get-NetAdapter` now shows only `Ethernet` (`08-00-27-00-A8-EC`, Up).
* Then I installed the **Active Directory Domain Services** role with its management tools. The progress bar shows the install running (24%), and it ends with **Success: True**, **Restart Needed: No**, **Exit Code: Success** and the feature result `{Active Directory Domain Services, Group P...}`.

```powershell
Disable-NetAdapter -Name "Ethernet 2" -Confirm:$false      # error expected: card already removed
Get-NetAdapter | Select Name, MacAddress, Status
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

**📸 Screenshot 24: AD DS role installing (24%)**

![AD DS role installing (24%)](../../screenshots/phase-03-install-ad-ds/24.png)

**📸 Screenshot 25: AD DS role installed, Success True**

![AD DS role installed, Success True](../../screenshots/phase-03-install-ad-ds/25.png)

---

## 3.8 Promote the Server to a Domain Controller

**What this step does:** installing the role only copies the software. **Promotion** creates the new forest and domain, builds the Active Directory database (`NTDS.dit`), the `SYSVOL` share and the DNS zone `kashiflab.local`, and makes this server the Domain Controller.

**What these screenshots show:**

* The command asks for the **DSRM password** (Directory Services Restore Mode, the recovery password). The characters do not appear while typing. It is **separate** from the Administrator password, so keep it safe.
* I made two typing mistakes before the correct command worked:

| Attempt | What I typed | Error |
| :---: | :--- | :--- |
| 1 | `Install-ADDForest ...` | *The term 'Install-ADDForest' is not recognized as the name of a cmdlet.* The correct name is **Install-ADD**S**Forest** (with an S) |
| 2 | `Install-ADDSForest -Domain ...` | *Parameter name 'Domain' is ambiguous. Possible matches: -DomainName -DomainMode -DomainNetbiosName.* Use the full name **-DomainName** |
| 3 | `Install-ADDSForest -DomainName ...` | Worked |

* The correct command:

```powershell
Install-ADDSForest -DomainName "kashiflab.local" -DomainNetbiosName "KASHIFLAB" -InstallDns:$true -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM password") -Force
```

* PowerShell first runs **Validating environment and user input** (*All tests completed successfully*), then **Installing new forest**.
* Two warnings appear. Both are **normal for a lab**:
  * *Windows Server 2019 domain controllers have a default for "Allow cryptography algorithms compatible with Windows NT 4.0"* (Microsoft KB 942564). It is a security default that blocks weak algorithms. No action needed.
  * *A delegation for this DNS server cannot be created because the authoritative parent zone cannot be found.* The name `.local` has no parent DNS zone in the real internet, so there is nothing to delegate from.
* After a few minutes the server shows **Applying computer settings** and restarts by itself.

**📸 Screenshot 26: DSRM password prompt (first attempt, mistyped command)**

![DSRM password prompt, first attempt](../../screenshots/phase-03-install-ad-ds/26.png)

**📸 Screenshot 27: The two command errors and the correct command with warnings**

![The two command errors and the correct command with warnings](../../screenshots/phase-03-install-ad-ds/27.png)

**📸 Screenshot 28: Installing the new forest**

![Installing the new forest](../../screenshots/phase-03-install-ad-ds/28.png)

**📸 Screenshot 29: Applying computer settings (restart)**

![Applying computer settings](../../screenshots/phase-03-install-ad-ds/29.png)

---

## 3.9 First Sign-in to the Domain

**What this screenshot shows:**

* The sign-in screen now says **`KASHIFLAB\Administrator`**. The Administrator is no longer a *local* account. It is now the **Domain Administrator** of the new domain, and it uses the same password as before.
* A small yellow warning mark on the network icon appears because the lab network has no internet access. It is normal on an internal network.

**📸 Screenshot 30: Sign-in as KASHIFLAB\Administrator**

![Sign-in as KASHIFLAB\Administrator](../../screenshots/phase-03-install-ad-ds/30.png)

---

## 3.10 Verify the Domain

I ran these checks in PowerShell:

```powershell
Get-ADDomain | Select Name, DNSRoot, NetBIOSName
Get-ADDomainController | Select Name, IPv4Address, Site
dcdiag /q
nslookup kashiflab.local
nslookup -type=SRV _ldap._tcp.dc._msdcs.kashiflab.local
```

**What the result shows:**

| Check | Result | Meaning |
| :--- | :--- | :--- |
| `Get-ADDomain` | Name `kashiflab`, DNSRoot `kashiflab.local`, NetBIOSName `KASHIFLAB` | The domain exists with the right names |
| `Get-ADDomainController` | Name `DC01`, IPv4 `192.168.10.10`, Site `Default-First-Site-Name` | DC01 is the Domain Controller, in the default AD site |
| `dcdiag /q` | Only a **DFSREvent** warning: *There are warning or error events within the last 24 hours after the SYSVOL has been shared.* | Normal right after promotion: the SYSVOL replication service logs warnings while it starts for the first time. There is no second DC, so nothing is actually failing. I will re-run `dcdiag` later |
| `nslookup kashiflab.local` | Address `192.168.10.10` | DNS resolves the domain to the DC |
| `nslookup` first line | *DNS request timed out. Server: UnKnown, Address: ::1* | `nslookup` tries to find the **name** of the DNS server by reverse lookup, and there is no reverse lookup zone yet. I fix this in [Phase 4](../phase-04-dns-and-dhcp/README.md) |
| SRV record `_ldap._tcp.dc._msdcs.kashiflab.local` | priority 0, weight 100, port **389**, svr hostname `dc01.kashiflab.local`, address `192.168.10.10` | This is the record that tells clients **where the Domain Controller is**. Clients find the DC through this SRV record |

> 📘 **Why the SRV record matters:** a domain-joined PC does not know the DC's name in advance. It asks DNS for `_ldap._tcp.dc._msdcs.<domain>` and gets back the DC's name, port and IP. If this record is missing, logons and domain joins fail. See the DNS SRV section in [THEORY.md](../../THEORY.md).

**📸 Screenshot 31: Domain, Domain Controller, dcdiag and nslookup checks**

![Domain, Domain Controller, dcdiag and nslookup checks](../../screenshots/phase-03-install-ad-ds/31.png)

---

## 3.11 Active Directory Users and Computers

**What these screenshots show:**

* I opened **Server Manager** from the Start menu.
* The dashboard now shows **Roles: 3**: **AD DS**, **DNS**, and File and Storage Services. The AD DS and DNS tiles both show green *Manageability*.
* In **Tools** I opened **Active Directory Users and Computers**. The menu also lists the other AD tools I will use later: Active Directory Administrative Center, Domains and Trusts, Sites and Services, DNS, and Group Policy Management.
* The console shows the domain **`kashiflab.local`** (type Domain) and **Saved Queries**. In the next phase I will create Organizational Units, users and groups inside this domain.

**📸 Screenshot 32: Opening Server Manager from the Start menu**

![Opening Server Manager from the Start menu](../../screenshots/phase-03-install-ad-ds/32.png)

**📸 Screenshot 33: Server Manager, Tools menu, Active Directory Users and Computers**

![Server Manager, Tools menu, Active Directory Users and Computers](../../screenshots/phase-03-install-ad-ds/33.png)

**📸 Screenshot 34: Active Directory Users and Computers showing kashiflab.local**

![Active Directory Users and Computers showing kashiflab.local](../../screenshots/phase-03-install-ad-ds/34.png)

### Snapshot

Take a VirtualBox snapshot: **Machine, Take Snapshot**, named `Phase3-domain-created`. If a later phase goes wrong, I can return to a working domain in seconds.

---

## 3.12 Problems I Met in This Phase

| Problem | Cause | Fix |
| :--- | :--- | :--- |
| `A parameter cannot be found that matches parameter name 'NetName'` | Wrong parameter name | Use `Rename-Computer -NewName` |
| `Get-NetAdapter -AddressFamily` fails | `-AddressFamily` is a parameter of `Get-NetIPAddress`, not `Get-NetAdapter` | Use `Get-NetIPAddress -AddressFamily IPv4` |
| Old MAC address from Phase 1 did not match | I recreated the VM, so VirtualBox gave it new MAC addresses | Read the current MACs with `Get-NetAdapter` and use the card with `169.254.x.x` (the internal one) |
| `Disable-NetAdapter` says the adapter is not found | Adapter 2 was already removed in VirtualBox | Expected. Check with `Get-NetAdapter` |
| `Install-ADDForest` is not recognized | Typed the name without the **S** | `Install-ADDSForest` |
| `Parameter name 'Domain' is ambiguous` | Abbreviation matches three parameters | Use the full `-DomainName` |
| DNS delegation warning during promotion | `.local` has no parent zone | Ignore it. It is expected |
| `dcdiag` DFSREvent warning | SYSVOL replication service was just started | Expected right after promotion. Re-check later |
| `nslookup` shows *Server: UnKnown* and a timeout | No reverse lookup zone yet | Create the reverse zone in Phase 4 |

---

## 3.13 All Commands Used in This Phase

```powershell
# 1. Rename the computer (inside the VM)
Rename-Computer -NewName "Dc01" -Restart

# 2. Find the network cards and their IP addresses
Get-NetAdapter | Select Name, MacAddress, Status
Get-NetIPAddress -AddressFamily IPv4 | Select InterfaceAlias, IPAddress

# 3. Static IP, DNS and time zone on the internal card
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.10.10 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
Set-TimeZone -Id "Pakistan Standard Time"
ipconfig /all

# 4. Install the AD DS role
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

# 5. Create the new forest and domain
Install-ADDSForest -DomainName "kashiflab.local" -DomainNetbiosName "KASHIFLAB" -InstallDns:$true -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM password") -Force

# 6. Verify (after the restart, signed in as KASHIFLAB\Administrator)
Get-ADDomain | Select Name, DNSRoot, NetBIOSName
Get-ADDomainController | Select Name, IPv4Address, Site
dcdiag /q
nslookup kashiflab.local
nslookup -type=SRV _ldap._tcp.dc._msdcs.kashiflab.local
```

---

## 3.14 What I Learned

* A Domain Controller needs a **static IP** and should have **only the lab network card**, otherwise a wrong address gets registered in DNS.
* **AD DS and DNS go together.** The DC creates the `kashiflab.local` DNS zone so clients can find it through **SRV records**.
* **Installing the role** and **promoting the server** are two different steps.
* The **DSRM password** is a separate recovery password. Keep it safe.
* PowerShell errors are readable. A wrong parameter name or an abbreviation that matches several parameters is a typing problem, not a broken server.
* Warnings about `.local` delegation and about NT 4.0 cryptography are expected in a lab.

---

[🏠 Back to README](../../README.md) · [← Phase 02: Domain Controller VM](../phase-02-domain-controller-vm/README.md) · [Phase 04: DNS and DHCP →](../phase-04-dns-and-dhcp/README.md)