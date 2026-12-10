# Phase 5 - OUs, Users and Groups

[🏠 Back to README](../../README.md) · [← Phase 04: DNS and DHCP](../phase-04-dns-and-dhcp/README.md) · [Phase 06: File Share and Permissions →](../phase-06-file-share-permissions/README.md)

---

## 5.0 Goal and Plan

An empty domain is just a directory with nothing in it. In this phase I build the structure of a small company inside it, so that later phases have something to protect: **file shares (Phase 6)** and **Group Policy (Phase 7)** both work on these OUs and groups.

| Item | Value |
| :--- | :--- |
| Domain | `kashiflab.local` |
| Top OU | `KashifLab` |
| Department OUs | `IT`, `HR`, `Sales` (under `KashifLab > Users`) |
| Computer OUs | `Workstations`, `Servers` (under `KashifLab > Computers`) |
| Groups | `GG_IT`, `GG_HR`, `GG_Sales` (Global, Security) |
| Users | 2 per department (6 total) |
| Admin account | `kashif.admin`, member of Domain Admins |

```text
kashiflab.local
└── KashifLab                (top OU)
    ├── Users
    │   ├── IT       ali.raza, hina.ahmed
    │   ├── HR       sara.khan, bilal.shah
    │   └── Sales    ahmed.malik, zainab.ali
    ├── Computers
    │   ├── Workstations     (CLIENT01 goes here in Phase 8)
    │   └── Servers
    ├── Groups       GG_IT, GG_HR, GG_Sales
    └── Admins       kashif.admin
```

> 📘 **Theory for this phase:** read the sections on **OUs, users, groups and Group Policy** in [THEORY.md](../../THEORY.md).

**Terms used in this phase:**

| Term | Meaning |
| :--- | :--- |
| **OU (Organizational Unit)** | A folder inside the domain that holds users, groups and computers. A Group Policy can be linked to an OU, and an administrator's rights can be delegated on it |
| **Container** | A plain default folder such as `Users` or `Computers`. **A Group Policy cannot be linked to a container**, which is why I build my own OUs |
| **Security group** | A collection of accounts used to give permissions to many people at once |
| **Global group (`GG_`)** | A group that holds users from its own domain. In Phase 6 I give share permissions to these groups, not to individual users |
| **sAMAccountName** | The short logon name, for example `ali.raza` |
| **UPN (User Principal Name)** | The long logon name, for example `ali.raza@kashiflab.local` |
| **Distinguished Name (DN)** | The full path of an object, for example `OU=IT,OU=Users,OU=KashifLab,DC=kashiflab,DC=local` |

> ⚠️ All commands run **inside DC01**, signed in as `KASHIFLAB\Administrator`, in a **64-bit PowerShell as Administrator** (the title bar must not say "(x86)"). Before starting I had the snapshot `Phase4-dns-dhcp-ready` from the previous phase.

---

## 5.1 Look at the Default Active Directory Structure

**What these screenshots show:**

* In **Server Manager** I opened the **Tools** menu and clicked **Active Directory Users and Computers**. The dashboard behind the menu shows 4 roles (AD DS, DHCP, DNS, File and Storage Services) and 1 server.
* In the console I expanded `kashiflab.local`. Everything here was created automatically by the promotion in Phase 3, and I have not added anything of my own yet:

| Default item | Type |
| :--- | :--- |
| `Builtin` | builtinDomain |
| `Computers` | Container |
| `Domain Controllers` | **Organizational Unit** (the only default OU) |
| `ForeignSecurityPrincipals` | Container |
| `Managed Service Accounts` | Container |
| `Users` | Container |

* `Computers` and `Users` are **containers**, not OUs, so a Group Policy cannot be linked to them. That is why I create my own OUs for the company objects.

![Server Manager, Tools, Active Directory Users and Computers](../../screenshots/phase-05-ous-users-groups/1.png)

![Default structure of kashiflab.local](../../screenshots/phase-05-ous-users-groups/2.png)

---

## 5.2 Create the OU Structure

**What this screenshot shows:**

* I opened a **64-bit PowerShell as Administrator**, stored the top path in a variable, created the top OU `KashifLab`, then created the OUs under it with loops:

```powershell
$base = "OU=KashifLab,DC=kashiflab,DC=local"
New-ADOrganizationalUnit -Name "KashifLab" -Path "DC=kashiflab,DC=local"
foreach ($n in "Users","Computers","Groups","Admins") { New-ADOrganizationalUnit -Name $n -Path $base }
foreach ($n in "IT","HR","Sales") { New-ADOrganizationalUnit -Name $n -Path "OU=Users,$base" }
foreach ($n in "Workstations","Servers") { New-ADOrganizationalUnit -Name $n -Path "OU=Computers,$base" }
Get-ADOrganizationalUnit -Filter * | Select Name, DistinguishedName
```

* At the top of the window there is a red **`ArgumentOutOfRangeException`** from `PSConsoleReadLine`. It appeared when I pasted several lines at once. It is only a **screen-drawing error** of the console, and the commands after it ran normally (see section 5.9).
* The last command lists **11 OUs**: the 10 I created plus the built-in `Domain Controllers`:

| Name | Distinguished name |
| :--- | :--- |
| `Domain Controllers` | `OU=Domain Controllers,DC=kashiflab,DC=local` (built-in) |
| `KashifLab` | `OU=KashifLab,DC=kashiflab,DC=local` |
| `Users` | `OU=Users,OU=KashifLab,DC=kashiflab,DC=local` |
| `Computers` | `OU=Computers,OU=KashifLab,DC=kashiflab,DC=local` |
| `Groups` | `OU=Groups,OU=KashifLab,DC=kashiflab,DC=local` |
| `Admins` | `OU=Admins,OU=KashifLab,DC=kashiflab,DC=local` |
| `IT` | `OU=IT,OU=Users,OU=KashifLab,DC=kashiflab,DC=local` |
| `HR` | `OU=HR,OU=Users,OU=KashifLab,DC=kashiflab,DC=local` |
| `Sales` | `OU=Sales,OU=Users,OU=KashifLab,DC=kashiflab,DC=local` |
| `Workstations` | `OU=Workstations,OU=Computers,OU=KashifLab,DC=kashiflab,DC=local` |
| `Servers` | `OU=Servers,OU=Computers,OU=KashifLab,DC=kashiflab,DC=local` |

> 💡 **Good to know:** OUs created this way are **protected from accidental deletion** by default. To delete one later, I would first untick that protection in the OU's *Object* tab.

![OU creation commands and the list of OUs](../../screenshots/phase-05-ous-users-groups/3.png)

---

## 5.3 Create the Security Groups

**Why groups:** permissions are easier to manage for a **group** than for each person. When someone joins the HR department, I add them to `GG_HR`, and every permission given to the group applies to them at once. The naming rule `GG_<Department>` means *Global Group*.

**What this screenshot shows:**

```powershell
foreach ($g in "GG_IT","GG_HR","GG_Sales") {
  New-ADGroup -Name $g -GroupScope Global -GroupCategory Security -Path "OU=Groups,$base" -Description "$g department group"
}
Get-ADGroup -Filter 'Name -like "GG_*"' | Select Name, GroupScope
```

* The command created three groups in `KashifLab > Groups`.
* The list at the bottom shows `GG_HR`, `GG_IT` and `GG_Sales`, each with **GroupScope = Global**. The category was set to **Security** in the command.
* The OU list from the previous step is still visible at the top of the window.

![Create the groups and list them](../../screenshots/phase-05-ous-users-groups/4.png)

---

## 5.4 Create the Users

**What this screenshot shows:**

* I stored one lab password with a **secure prompt**, so the password never appears in a command or in a screenshot. The characters stay hidden while typing:

```powershell
$pw = Read-Host -AsSecureString "Lab user password"
```

> 🔒 Use a lab-only password that you do not use anywhere else. It must meet the domain's complexity rule (see section 5.6).

* I created six users, two per department, and added each one to the matching `GG_` group in the same loop:

```powershell
$users = @(
 @("Ali","Raza","ali.raza","IT"), @("Hina","Ahmed","hina.ahmed","IT"),
 @("Sara","Khan","sara.khan","HR"), @("Bilal","Shah","bilal.shah","HR"),
 @("Ahmed","Malik","ahmed.malik","Sales"), @("Zainab","Ali","zainab.ali","Sales")
)
foreach ($u in $users) {
  New-ADUser -Name "$($u[0]) $($u[1])" -GivenName $u[0] -Surname $u[1] -SamAccountName $u[2] -UserPrincipalName "$($u[2])@kashiflab.local" -Department $u[3] -Path "OU=$($u[3]),OU=Users,$base" -AccountPassword $pw -Enabled $true
  Add-ADGroupMember -Identity "GG_$($u[3])" -Members $u[2]
}
```

* Each user is placed in the OU of its department (`-Path`), gets a short logon name and a UPN, and is **enabled** straight away.
* The window looks **mixed up** (for example `)T Global` and a cut-off prompt). That happened because I pasted many lines at once and the console redrew the text in the wrong place. The real result is proven in section 5.7, where all six users exist.

![Create the users and add them to the groups](../../screenshots/phase-05-ous-users-groups/5.png)

---

## 5.5 Create a Separate Admin Account

**Why a separate account:** an administrator should not browse the web or read email with an account that has full control. Daily work is done with a normal account, and a **dedicated admin account** is used only when needed. This limits the damage if the daily account is compromised.

**What this screenshot shows:**

```powershell
New-ADUser -Name "Kashif Admin" -SamAccountName kashif.admin -UserPrincipalName "kashif.admin@kashiflab.local" -Path "OU=Admins,$base" -AccountPassword $pw -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members kashif.admin
```

* The account `kashif.admin` is created in the `Admins` OU with the same secure `$pw`, and then added to the **Domain Admins** group.
* The text on the screen is mixed with the previous command again (for example `-IdeNew-ADUser`) because of the multi-line paste. No error message is shown, and section 5.7 confirms that `Kashif Admin` is a member of Domain Admins.

![Create the admin account and add it to Domain Admins](../../screenshots/phase-05-ous-users-groups/6.png)

---

## 5.6 Check the Password Policy

**What this screenshot shows:**

```powershell
Get-ADDefaultDomainPasswordPolicy
```

The default domain password policy of a new Windows Server 2019 domain:

| Setting | Value | Meaning |
| :--- | :--- | :--- |
| `ComplexityEnabled` | True | Needs 3 of 4: upper case, lower case, digit, symbol |
| `MinPasswordLength` | 7 | Passwords shorter than 7 characters are refused |
| `MaxPasswordAge` | 42 days | Users must change the password every 42 days |
| `MinPasswordAge` | 1 day | A password cannot be changed again straight away |
| `PasswordHistoryCount` | 24 | The last 24 passwords cannot be reused |
| `ReversibleEncryptionEnabled` | False | Passwords are not stored in a reversible form (good) |
| `LockoutDuration` | 10 minutes | How long an account stays locked (only matters when a threshold is set) |
| `LockoutObservationWindow` | 10 minutes | The time window in which wrong attempts are counted |
| `LockoutThreshold` | **0** | **Accounts are never locked, no matter how many wrong guesses** |

> 🛡️ **Security finding:** with `LockoutThreshold = 0`, an attacker can try unlimited passwords against any account (a brute-force or password-spray attack). I will fix this in [Phase 10 (hardening)](../phase-10-blue-team-audit-harden/README.md) and then watch the resulting **Event ID 4740** (account locked out) in the audit.

![Default domain password policy](../../screenshots/phase-05-ous-users-groups/7.png)

---

## 5.7 Verify the Users and Groups

**What this screenshot shows:**

```powershell
Get-ADUser -Filter * -SearchBase "OU=Users,$base" | Select Name, SamAccountName, Enabled
Get-ADGroupMember GG_IT | Select Name
Get-ADGroupMember "Domain Admins" | Select Name
```

* **Users:** the list shows all six lab users, each with **Enabled = True**: `Ali Raza` (`ali.raza`), `Hina Ahmed` (`hina.ahmed`), `Sara Khan` (`sara.khan`), `Bilal Shah` (`bilal.shah`), `Ahmed Malik` (`ahmed.malik`) and `Zainab Ali` (`zainab.ali`). `kashif.admin` is not in this list because it lives in the `Admins` OU, outside the search base.
* **`GG_IT`** contains `Ali Raza` and `Hina Ahmed`.
* **`Domain Admins`** shows two members: `Administ...` (the built-in Administrator) and `Kashif A...` (`Kashif Admin`).
* The names ending in `...` are cut off because all three commands were sent together, and PowerShell printed them in **one table** with the width of the first one. Running each command on its own shows the full names (see section 5.9).

![Verification of users, GG_IT and Domain Admins](../../screenshots/phase-05-ous-users-groups/8.png)

---

## 5.8 Snapshot

I took a VirtualBox snapshot named **`Phase5-ous-users-groups`** (**Machine > Take Snapshot**). If a later phase goes wrong, I can return to a working directory with all users and groups in seconds.

* The dialog is open in front of the PowerShell window with the verification output.
* The VM was running, so this is a **live snapshot** that includes the memory state.

![Take Snapshot Phase5-ous-users-groups](../../screenshots/phase-05-ous-users-groups/9.png)

---

## 5.9 Things to Watch in This Phase

| Problem | What happens | Fix |
| :--- | :--- | :--- |
| Red `ArgumentOutOfRangeException` after a paste (`PSConsoleReadLine`) | The console cannot redraw a long pasted block. Only the display is affected | Maximize the window, or paste fewer lines at a time. If it keeps happening, `Remove-Module PSReadLine` in that window turns the fancy redraw off |
| Screen looks mixed up after a multi-line paste | Typed text and output overlap, so the screenshot is hard to read | Paste one block at a time and press **Enter** on a blank line before the next block. Then check the result with a `Get-` command |
| Names end with `...` in verification output | Several commands share one table, so long values are cut | Run each `Get-` command separately, or add `Select Name, SamAccountName` |
| `$base` is not defined (new PowerShell window) | `-Path` errors such as *Cannot validate argument* | Run `$base = "OU=KashifLab,DC=kashiflab,DC=local"` again in the same window |
| Wrong path or OU name | *The specified directory object cannot be found* | Check with `Get-ADOrganizationalUnit -Filter * \| Select DistinguishedName` |
| Password does not meet complexity | *The password does not meet the length, complexity, or history requirement* | Use 7 or more characters with 3 of: upper, lower, digit, symbol |
| `$pw` empty after a restart or new window | New users are created without a usable password | Run the `Read-Host -AsSecureString` line again |
| 32-bit PowerShell window | Some server cmdlets are missing | Open the 64-bit **Windows PowerShell** as Administrator |

---

## 5.10 All Commands Used in This Phase

```powershell
# OUs
$base = "OU=KashifLab,DC=kashiflab,DC=local"
New-ADOrganizationalUnit -Name "KashifLab" -Path "DC=kashiflab,DC=local"
foreach ($n in "Users","Computers","Groups","Admins") { New-ADOrganizationalUnit -Name $n -Path $base }
foreach ($n in "IT","HR","Sales") { New-ADOrganizationalUnit -Name $n -Path "OU=Users,$base" }
foreach ($n in "Workstations","Servers") { New-ADOrganizationalUnit -Name $n -Path "OU=Computers,$base" }
Get-ADOrganizationalUnit -Filter * | Select Name, DistinguishedName

# Groups
foreach ($g in "GG_IT","GG_HR","GG_Sales") {
  New-ADGroup -Name $g -GroupScope Global -GroupCategory Security -Path "OU=Groups,$base" -Description "$g department group"
}
Get-ADGroup -Filter 'Name -like "GG_*"' | Select Name, GroupScope

# Users
$pw = Read-Host -AsSecureString "Lab user password"
$users = @(
 @("Ali","Raza","ali.raza","IT"), @("Hina","Ahmed","hina.ahmed","IT"),
 @("Sara","Khan","sara.khan","HR"), @("Bilal","Shah","bilal.shah","HR"),
 @("Ahmed","Malik","ahmed.malik","Sales"), @("Zainab","Ali","zainab.ali","Sales")
)
foreach ($u in $users) {
  New-ADUser -Name "$($u[0]) $($u[1])" -GivenName $u[0] -Surname $u[1] -SamAccountName $u[2] -UserPrincipalName "$($u[2])@kashiflab.local" -Department $u[3] -Path "OU=$($u[3]),OU=Users,$base" -AccountPassword $pw -Enabled $true
  Add-ADGroupMember -Identity "GG_$($u[3])" -Members $u[2]
}

# Admin account
New-ADUser -Name "Kashif Admin" -SamAccountName kashif.admin -UserPrincipalName "kashif.admin@kashiflab.local" -Path "OU=Admins,$base" -AccountPassword $pw -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members kashif.admin

# Password policy and verification
Get-ADDefaultDomainPasswordPolicy
Get-ADUser -Filter * -SearchBase "OU=Users,$base" | Select Name, SamAccountName, Enabled
Get-ADGroupMember GG_IT | Select Name
Get-ADGroupMember "Domain Admins" | Select Name
```

---

## 5.11 What I Learned

* An **OU** is a folder that can hold a Group Policy and delegated rights. The default `Users` and `Computers` containers cannot. `Domain Controllers` is the only default OU.
* **Users go into groups, and permissions go to groups.** This is the base of every permission system in Phase 6.
* A **separate admin account** limits the damage if a daily account is compromised.
* The default domain password policy has **no account lockout** (`LockoutThreshold = 0`), which is a finding I fix in the hardening phase.
* A **secure password prompt** keeps passwords out of command history and screenshots.
* Pasting many lines into the console can make the screen look broken. Always confirm the result with a `Get-` command instead of trusting how the screen looks.

---

[🏠 Back to README](../../README.md) · [← Phase 04: DNS and DHCP](../phase-04-dns-and-dhcp/README.md) · [Phase 06: File Share and Permissions →](../phase-06-file-share-permissions/README.md)