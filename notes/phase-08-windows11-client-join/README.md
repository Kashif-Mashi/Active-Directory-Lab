# Phase 8 - Join the Windows 11 Client and Test the Policies

[🏠 Back to README](../../README.md) · [← Phase 07: Group Policy](../phase-07-group-policy/README.md) · [Phase 09: Kali Linux →](../phase-09-kali-verify-scan/README.md)

> 💿 **Windows 11 Pro installation is not shown in this phase.** I skipped it to keep this phase short. If you want the complete, step-by-step installation, follow my guide here:
> [Windows 11 Installation & Configuration Guide](https://github.com/Kashif-Mashi/Blue-Team-Handbook/tree/main/Security-Operations/Windows%2011%20Installation%20%26%20Configuration%20Guide)
> This phase starts **after** Windows 11 Pro is installed and the first local account (`localadmin`) exists.

---

## 8.0 Goal and Plan

Until now every setting lived on the server. In this phase a real workstation joins the domain, and I prove that Active Directory, DHCP, DNS, file shares and Group Policy work **together** from the user's side.

| Item | Value |
| :--- | :--- |
| VM | `CLIENT01` (Windows 11 Pro), VirtualBox VM named `Window client` |
| Network | Internal Network `adlab`, address from DHCP (range `192.168.10.100` to `.200`) |
| DNS server | `192.168.10.10` (`DC01`) |
| Join target OU | `KashifLab > Computers > Workstations` |
| Test users | `ali.raza` (IT), `sara.khan` (HR), `kashif.admin` (Admins OU, Domain Admins) |

**Terms used in this phase:**

| Term | Meaning |
| :--- | :--- |
| **Domain join** | Making a computer a member of the domain. It gets a **computer account** in AD and trusts the domain controller |
| **Computer account** | The object in AD that represents the computer, for example `CLIENT01` |
| **`-OUPath`** | Tells `Add-Computer` which OU to place the computer account in. Without it the computer lands in the default `Computers` **container**, where GPOs cannot apply |
| **DHCP lease** | The address a client borrows from the DHCP server for a set time |
| **DNS suffix** | The domain name added to short names, here `kashiflab.local` |
| **`gpupdate /force`** | Refreshes Group Policy right now instead of waiting about 90 to 120 minutes |
| **`gpresult /r`** | Shows which GPOs really applied to the current user or computer |
| **Snapshot** | A saved state of the VM that I can return to |

> 📘 **Theory for this phase:** read the **Domain Join** and **Group Policy** sections in [THEORY.md](../../THEORY.md).

---

## 8.1 Start the Lab in the Right Order

There is no screenshot for this step. My laptop has 8 GB of RAM, so I start the machines one at a time:

1. Start `DC01` first and wait until it is fully up. The domain controller must be running before any client can join or sign in.
2. Start `CLIENT01` after that.
3. During the Windows 11 installation the client used a NAT adapter (it needs internet for setup). **After the install I switched its adapter to the Internal Network `adlab`**, so it can only talk to `DC01` and the other lab machines.

---

## 8.2 Get an Address from DHCP

**What these screenshots show:**

* On `CLIENT01` I opened PowerShell as Administrator and ran `ipconfig /release`, then `ipconfig /renew`, then `ipconfig /all`.
* After the **release** the adapter has no IPv4 address. After the **renew** it has **`192.168.10.100`**, mask `255.255.255.0`, and the DNS suffix **`kashiflab.local`**.
* The full output shows **DHCP Enabled: Yes**, **DHCP Server: `192.168.10.10`** and **DNS Servers: `192.168.10.10`**. So the client learned its address and its DNS server from my DC (Phase 4).
* The lease was obtained on *December 11, 2026* and expires *December 19, 2026*, which is 8 days, the default DHCP lease time.
* **Default Gateway** is empty. This is expected: the lab network has no router, so the client has no internet. It only needs to reach `DC01`.

![ipconfig release, renew and all](../../screenshots/phase-08-windows11-client-join/2.png)

![ipconfig all, DHCP and DNS server](../../screenshots/phase-08-windows11-client-join/3.png)

---

## 8.3 Test DNS and the Connection to the DC

**What these screenshots show:**

* `nslookup kashiflab.local` answered from **`Dc01.kashiflab.local` (`192.168.10.10`)** and returned `192.168.10.10` for the domain name. Domain DNS works.
* `ping 192.168.10.10` got 4 replies out of 4, 0% loss, `TTL=128` (a Windows machine).
* Then I ran `Enable-NetFirewallRule` for **File and Printer Sharing (Echo Request - ICMPv4-In)** on the client. Windows 11 blocks incoming ping by default, and this rule lets other lab machines (like `DC01`) ping the client too.

```powershell
nslookup kashiflab.local
ping 192.168.10.10
Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
```

![nslookup and ping to the DC](../../screenshots/phase-08-windows11-client-join/4.png)

![Enable the ICMP echo firewall rule](../../screenshots/phase-08-windows11-client-join/5.png)

> 💡 A domain join only works when the client can find the domain through **DNS**. If `nslookup kashiflab.local` fails, fix DNS first. Do not try to join.

---

## 8.4 Join the Domain

**What these screenshots show:**

* I confirmed the computer name with `hostname`. It prints **`CLIENT01`**, the name I chose during Windows setup.
* I ran `Add-Computer` with `-OUPath` so the computer account is created **directly** in `KashifLab > Computers > Workstations` and does not land in the default `Computers` container.
* Windows asked for credentials. I entered a domain account that is allowed to join computers (`KASHIFLAB\Administrator`). The password is hidden in the screenshot.
* `-Restart` reboots the client right after the join. Screenshot 7 shows the **Restarting** screen.

```powershell
hostname
Add-Computer -DomainName kashiflab.local -OUPath "OU=Workstations,OU=Computers,OU=KashifLab,DC=kashiflab,DC=local" -Credential KASHIFLAB\Administrator -Restart
```
![hostname, Add-Computer and credential prompt](../../screenshots/phase-08-windows11-client-join/6.png)

![Client restarting after the join](../../screenshots/phase-08-windows11-client-join/7.png)

---

## 8.5 Check the Computer Account on DC01

**What this screenshot shows:**

I went back to `DC01` and ran a small health check in PowerShell:

* `Get-Service NTDS,DNS,DHCPServer,Netlogon,KDC`: all five services are **Running**.
* `Get-ADDomain` and `Get-DhcpServerv4Scope` ran in the same pasted block. Their output is cut (`KashifL...`) because several commands in one block share one table. I did not repeat them.
* `Get-ADComputer CLIENT01 | Select Name, DistinguishedName` returns:
  **`CN=CLIENT01,OU=Workstations,OU=Computers,OU=KashifLab,DC=kashiflab,DC=local`**

This is the proof I wanted: the computer account is inside the `Workstations` OU, so the computer GPO `KL-Workstation-Security` can reach it.

```powershell
Get-Service NTDS,DNS,DHCPServer,Netlogon,KDC | Select Name, Status
Get-ADDomain | Select DNSRoot, PDCEmulator
Get-DhcpServerv4Scope
Get-ADComputer CLIENT01 | Select Name, DistinguishedName
Get-DhcpServerv4Lease -ScopeId 192.168.10.0
```

**📸 Screenshot 1: DC01 health check and `CLIENT01` in the Workstations OU**

![DC01 health check and CLIENT01 in the Workstations OU](../../screenshots/phase-08-windows11-client-join/1.png)

> 💡 Run each command **on its own** when you want a clean screenshot. Pasting many commands at once merges the tables and cuts names with `...`.

---

## 8.6 First Sign-In

**What these screenshots show:**

* After the restart the sign-in screen lists the local account **`localadmin`** and **Other user**. I first signed in with `localadmin` (screenshot 8) and then signed out (screenshot 9) to switch to a domain user.
* On the sign-in screen I chose **Other user** and typed **`KASHIFLAB\ali.raza`**. The line *Sign in to: KASHIFLAB* confirms that the client now knows the domain (screenshot 10).
* The first domain sign-in worked and the Start menu shows **`ali.raza`** (screenshot 11). Windows builds a new profile folder for the user at the first logon, so it takes a little longer.

![Sign-in screen with localadmin](../../screenshots/phase-08-windows11-client-join/8.png)

![Signing out](../../screenshots/phase-08-windows11-client-join/9.png)

![Sign in as KASHIFLAB ali.raza](../../screenshots/phase-08-windows11-client-join/10.png)

![Start menu of ali.raza](../../screenshots/phase-08-windows11-client-join/11.png)

---

## 8.7 Test as `ali.raza` (IT)

`ali.raza` is a member of `GG_IT`. I expect: Control Panel blocked, drives `P:` and `I:`, and no access to the HR share.

### Control Panel is blocked

**What these screenshots show:**

* I pressed **Win + R** and typed `control` (screenshot 12).
* Windows answered with a **Restrictions** window: *This operation has been cancelled due to restrictions in effect on this computer. Please contact your system administrator.* (screenshot 13). This is the effect of `KL-Users-Restrictions`.

![Run box with control](../../screenshots/phase-08-windows11-client-join/12.png)

![Restrictions message](../../screenshots/phase-08-windows11-client-join/13.png)

### Drive maps and file access

**What these screenshots show:**

* **This PC** shows two network drives: **`IT (\\DC01) (I:)`** and **`Public (\\DC01) (P:)`** (screenshot 14). These come from `KL-Drive-Maps`. There is no `H:` or `S:`, because `ali.raza` is not in `GG_HR` or `GG_Sales`.
* The `P:` drive opens and shows the Public files, so the path typo from Phase 7 (`\\DC01\\Public`) is fixed.
* On `I:` I created a text file `test` (screenshot 15). On `P:` I created `new file` (screenshot 16). Both were created without an error, because `GG_IT` has **Modify** on these folders (Phase 6).
* I then typed `\\DC01\HR` in the address bar. Windows says **You do not have permission to access `\\DC01\hr`** (screenshot 17). This is the NTFS permission from Phase 6 doing its job.

![This PC with I and P drives](../../screenshots/phase-08-windows11-client-join/14.png)

![I drive with a new test file](../../screenshots/phase-08-windows11-client-join/15.png)

![P drive with a new file](../../screenshots/phase-08-windows11-client-join/16.png)

![Access to DC01 HR is denied](../../screenshots/phase-08-windows11-client-join/17.png)

### Refresh policy and read the result

**What these screenshots show:**

* `gpupdate /force` refreshes policy at once (screenshot 18).
* `gpresult /r /scope user` shows the **Resultant Set of Policy** for `KASHIFLAB\ali.raza` on `CLIENT01` (screenshots 19 and 20):
  * The user object is `CN=Ali Raza,OU=IT,OU=Users,OU=KashifLab,DC=kashiflab,DC=local`, so the GPOs linked to `KashifLab > Users` reach the `IT` OU by inheritance.
  * Policy was applied from **`Dc01.kashiflab.local`**.
  * **Applied Group Policy Objects:** `KL-Users-Restrictions` and `KL-Drive-Maps`.
  * `Local Group Policy` is listed as filtered out (empty), which is normal.
  * The user is a member of **`GG_IT`**, the group that targets the `I:` drive.
* `Default Domain Policy` is not in this list. It only has **computer** settings (password and lockout), so it appears in the computer scope.

```cmd
gpupdate /force
gpresult /r /scope user
```

![gpupdate force](../../screenshots/phase-08-windows11-client-join/18.png)

![gpresult user settings](../../screenshots/phase-08-windows11-client-join/19.png)

![gpresult applied GPOs and groups](../../screenshots/phase-08-windows11-client-join/20.png)

---

## 8.8 Test as `sara.khan` (HR)

`sara.khan` is in `GG_HR`. I expect: drives `P:` and `H:`, no `I:`, no access to the IT share, and Control Panel blocked.

**What these screenshots show:**

* On the sign-in screen `KASHIFLAB\ali.raza` is listed as the previous user. I chose **Other user** and typed **`KASHIFLAB\sara.khan`** (screenshot 21). Her desktop has a different wallpaper because every user has a separate profile (screenshot 22).
* **This PC** shows **`HR (\\DC01) (H:)`** and **`Public (\\DC01) (P:)`**. No `I:` drive. This is item-level targeting working per group (screenshot 23).
* Opening `\\DC01\it` gives **You do not have permission to access `\\DC01\it`** (screenshot 24).
* I searched for **Control Panel** in the Start search (screenshot 25). It shows as a match, but opening it ends with the same **Restrictions** message (screenshot 26).

![Sign in as sara.khan](../../screenshots/phase-08-windows11-client-join/21.png)

![Start menu of sara.khan](../../screenshots/phase-08-windows11-client-join/22.png)

![This PC with H and P drives](../../screenshots/phase-08-windows11-client-join/23.png)

![Access to DC01 IT is denied](../../screenshots/phase-08-windows11-client-join/24.png)

![Search for Control Panel](../../screenshots/phase-08-windows11-client-join/25.png)

![Restrictions message for sara.khan](../../screenshots/phase-08-windows11-client-join/26.png)

---

## 8.9 Test as `kashif.admin`

`kashif.admin` is in the `Admins` OU and in `Domain Admins`. The user GPOs are linked to `KashifLab > Users`, so they should **not** touch this account.

**What these screenshots show:**

* I signed in as **`KASHIFLAB\kashif.admin`** (screenshots 27 and 28).
* **Control Panel opens normally** with all its categories (screenshot 29). The restriction does not apply, as planned in Phase 7.

![Sign in as kashif.admin](../../screenshots/phase-08-windows11-client-join/27.png)

![Start menu of kashif.admin](../../screenshots/phase-08-windows11-client-join/28.png)

![Control Panel opens for the admin](../../screenshots/phase-08-windows11-client-join/29.png)

---

## 8.10 Results

| Test | User | Expected | Result | Screenshots |
| :--- | :--- | :--- | :-: | :-: |
| Client gets IP, DNS and DHCP from `DC01` | `CLIENT01` | `192.168.10.x`, DNS `192.168.10.10` | ✅ | 2, 3 |
| `nslookup` and `ping` to the DC | `CLIENT01` | Name resolves, 0% loss | ✅ | 4 |
| Computer account is in `Workstations` OU | `CLIENT01` | `OU=Workstations,...` | ✅ | 1 |
| Control Panel blocked | `ali.raza` | Restrictions message | ✅ | 12, 13 |
| Drives `P:` and `I:` only | `ali.raza` | No `H:`, no `S:` | ✅ | 14 |
| Create files in `I:` and `P:` | `ali.raza` | Allowed (Modify) | ✅ | 15, 16 |
| Open `\\DC01\HR` | `ali.raza` | Access denied | ✅ | 17 |
| `gpresult /r /scope user` | `ali.raza` | `KL-Users-Restrictions` and `KL-Drive-Maps` | ✅ | 19, 20 |
| Drives `H:` and `P:` only | `sara.khan` | No `I:` | ✅ | 23 |
| Open `\\DC01\it` | `sara.khan` | Access denied | ✅ | 24 |
| Control Panel blocked | `sara.khan` | Restrictions message | ✅ | 25, 26 |
| Control Panel opens | `kashif.admin` | Not restricted | ✅ | 29 |
| `S:` drive for a Sales user | `ahmed.malik` or `zainab.ali` | `S:` and `P:` | ⏳ Not tested yet | none |
| `KL-Workstation-Security` on the computer | `CLIENT01` | Listed in `gpresult /r /scope computer` | ⏳ Not captured yet | none |

---

## 8.11 Take a Snapshot of CLIENT01

**What this screenshot shows:**

In VirtualBox I took a snapshot of the **`Window client`** VM and named it **`Phase8-client-joined`**. The name has no dot at the end.

![Take Snapshot dialog](../../screenshots/phase-08-windows11-client-join/30.png)

> 💡 The best way is to shut the VM down first, because the snapshot of a powered-off VM is smaller and has no memory state. In this phase I took it while the VM was running, which also works but uses more disk space.
> It is also a good idea to snapshot `DC01` with the **same name** at the same time. The client's computer account lives on `DC01`, so the two machines should be restored together.

---

## 8.12 Things to Watch in This Phase

| Problem | What happens | Fix |
| :--- | :--- | :--- |
| Client DNS does not point to `DC01` | `Add-Computer` says the domain cannot be found | Check `ipconfig /all`: DNS Servers must be `192.168.10.10` |
| Join without `-OUPath` | The computer lands in the default `Computers` container and computer GPOs do not apply | Join with `-OUPath`, or move it with `Move-ADObject` |
| Windows 11 blocks ping by default | `DC01` cannot ping the client | Enable `File and Printer Sharing (Echo Request - ICMPv4-In)` on the client |
| Client still on the NAT adapter | The client cannot see `DC01` | Set the adapter to Internal Network `adlab` |
| Test user does not know the password | Sign-in fails | Reset it on `DC01` with `Set-ADAccountPassword`. Never write the real lab password in notes or screenshots |
| Drive maps missing right after sign-in | `I:`, `H:` or `P:` not shown | Run `gpupdate /force`, then sign out and in. Drive maps apply at logon |
| Control Panel opens for a test user | The user GPO does not reach the user | Check the user is in `KashifLab > Users` and run `gpresult /r /scope user` |
| Client disk is almost full | `C:` shows a red bar (about 1.6 GB free of 19 GB in screenshot 23). Every new domain user creates a profile | Do not log in with extra users. Clean up with Disk Cleanup, or extend the virtual disk in VirtualBox |
| Not enough RAM to start both VMs | VirtualBox shows `VERR_NO_PAGE_MEMORY` | Close heavy apps, shut down VMs from inside, start `DC01` first, then the client |

---

## 8.13 All Commands Used in This Phase

**On `CLIENT01` (PowerShell as Administrator):**

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
nslookup kashiflab.local
ping 192.168.10.10
Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
hostname
Add-Computer -DomainName kashiflab.local -OUPath "OU=Workstations,OU=Computers,OU=KashifLab,DC=kashiflab,DC=local" -Credential KASHIFLAB\Administrator -Restart
```

**On `CLIENT01` (as a domain user, Command Prompt):**

```cmd
gpupdate /force
gpresult /r /scope user
```

**On `DC01` (PowerShell as Administrator):**

```powershell
Get-Service NTDS,DNS,DHCPServer,Netlogon,KDC | Select Name, Status
Get-ADDomain | Select DNSRoot, PDCEmulator
Get-DhcpServerv4Scope
Get-ADComputer CLIENT01 | Select Name, DistinguishedName
Get-DhcpServerv4Lease -ScopeId 192.168.10.0
```

---

## 8.14 What I Learned

* **A domain join needs working DNS first.** The client found the domain only because DHCP gave it `192.168.10.10` as its DNS server.
* **`-OUPath` saves a manual step.** The computer account was created in the right OU at once, so the computer GPO can reach it.
* **The same policy gives different results per user.** `ali.raza` got `I:`, `sara.khan` got `H:`, and `kashif.admin` got neither restriction, only because of OU position and group membership.
* **NTFS permissions protect the data even when a drive is visible.** Access to `\\DC01\HR` and `\\DC01\it` is denied by the folder permissions, not just hidden.
* **`gpresult /r` is the proof.** It shows which GPOs applied, from which DC, and which groups the user is in.
* **Every domain user creates a profile** on the client, which uses disk space on a small lab VM.

---

[🏠 Back to README](../../README.md) · [← Phase 07: Group Policy](../phase-07-group-policy/README.md) · [Phase 09: Kali Linux →](../phase-09-kali-verify-scan/README.md)