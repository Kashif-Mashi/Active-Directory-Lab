# Phase 7 - Group Policy

[🏠 Back to README](../../README.md) · [← Phase 06: File Share and Permissions](../phase-06-file-share-permissions/README.md) · [Phase 08: Join the Windows 11 Client →](../phase-08-windows-client-join/README.md)

---

## 7.0 Goal and Plan

Group Policy lets an administrator set rules **once** and have Windows apply them to every matching user and computer automatically. In this phase I build three GPOs for the company structure from Phase 5 and use the groups and shares from Phase 6.

| GPO | Linked to | What it does |
| :--- | :--- | :--- |
| `KL-Users-Restrictions` | `KashifLab > Users` | Blocks access to Control Panel and PC settings |
| `KL-Drive-Maps` | `KashifLab > Users` | Maps `P:` (Public) for everyone, and `I:` (IT), `H:` (HR), `S:` (Sales) by group |
| `KL-Workstation-Security` | `KashifLab > Computers > Workstations` | Locks the screen after 600 seconds of inactivity and denies all removable storage (USB) |

`kashif.admin` lives in the `Admins` OU, so these **user** restrictions do not apply to my admin account.

> 📘 **Theory for this phase:** read the **Group Policy** section in [THEORY.md](../../THEORY.md).

**Terms used in this phase:**

| Term | Meaning |
| :--- | :--- |
| **GPO (Group Policy Object)** | A bundle of settings that Windows applies automatically |
| **Link** | Connecting a GPO to an OU, the domain or a site. **A GPO cannot be linked to a plain container**, which is why I built OUs in Phase 5 |
| **Computer Configuration** | Settings that apply to the **computer** when it starts, for every user |
| **User Configuration** | Settings that apply to the **user** when they sign in, on any computer |
| **Policies vs Preferences** | *Policies* are enforced and the user cannot change them. *Preferences* (like drive maps) are applied, and are more flexible |
| **Inheritance** | A GPO linked to `KashifLab > Users` also applies to the OUs below it (`IT`, `HR`, `Sales`) |
| **Security filtering** | Limits a whole GPO to chosen groups. The default is `Authenticated Users` |
| **Item-level targeting** | Limits **one preference item** to a group, for example `I:` only for `GG_IT` |
| **Refresh** | Clients refresh policy about every 90 to 120 minutes. `gpupdate /force` does it at once |
| **GPC and GPT** | A GPO has two parts: a container in Active Directory and a folder of files in `SYSVOL` (from Phase 3) |

> ⚠️ I do **not** edit the `Default Domain Policy` in this phase. The account lockout fix in Phase 10 gets its own clean change.

---

## 7.1 Open Group Policy Management

**What these screenshots show:**

* In **Server Manager** I opened the **Tools** menu and chose **Group Policy Management** from the list of administrative tools.
* The console opens with **Forest: kashiflab.local > Domains > kashiflab.local**. The domain page has the tabs **Status**, **Linked Group Policy Objects**, **Group Policy Inheritance** and **Delegation**.
* The Status page first says *No Infrastructure Status information exists for this domain*. It names `Dc01.kashiflab.local` as the **baseline domain controller**.

![Server Manager, Tools, Group Policy Management](../../screenshots/phase-07-group-policy/1.png)

![Group Policy Management, domain status page](../../screenshots/phase-07-group-policy/2.png)

---

## 7.2 Create and Link the GPOs

**What these screenshots show:**

I opened a 64-bit PowerShell as Administrator, stored the base path in a variable and created the three GPOs:

```powershell
$base = "OU=KashifLab,DC=kashiflab,DC=local"
New-GPO -Name "KL-Users-Restrictions" -Comment "Restrictions for company users"
New-GPO -Name "KL-Drive-Maps" -Comment "Department drive letters"
New-GPO -Name "KL-Workstation-Security" -Comment "Security settings for workstations"
```

* Each GPO is listed with its owner `KASHIFLAB\Domain Admins`, a new **Id**, **GpoStatus = AllSettingsEnabled**, and `UserVersion` / `ComputerVersion` at **AD Version: 0, SysVol Version: 0**. Version 0 means the GPO is still **empty**.

Then I linked them to the OUs:

```powershell
New-GPLink -Name "KL-Users-Restrictions" -Target "OU=Users,$base"
New-GPLink -Name "KL-Drive-Maps" -Target "OU=Users,$base"
New-GPLink -Name "KL-Workstation-Security" -Target "OU=Workstations,OU=Computers,$base"
```

* `KL-Users-Restrictions` (order 1) and `KL-Drive-Maps` (order 2) are linked to `OU=Users,OU=KashifLab,DC=kashiflab,DC=local`.
* `KL-Workstation-Security` (order 1) is linked to `OU=Workstations,OU=Computers,OU=KashifLab,DC=kashiflab,DC=local`.
* For all three links: **Enabled = True** and **Enforced = False**.

![Create the three GPOs](../../screenshots/phase-07-group-policy/3.png)

![Link the GPOs to the OUs](../../screenshots/phase-07-group-policy/4.png)

---

## 7.3 Check the GPOs in the Console

**What these screenshots show:**

* After clicking **Detect Now**, the domain Status page shows `Dc01.kashiflab.local` in **Default-First-Site-Name** with **GPOs: 5**. These are the 2 default GPOs plus my 3. The two replication lines show `0` because `DC01` is the baseline and the **only** domain controller, so there is no other DC to replicate with.
* The **Group Policy Objects** folder lists five GPOs, all with GPO Status **Enabled**, WMI Filter **None** and owner **Domain Admins**:

| GPO | Modified |
| :--- | :--- |
| `Default Domain Controllers Policy` | 12:35:28 PM (from the promotion) |
| `Default Domain Policy` | 1:20:00 PM (from the promotion) |
| `KL-Drive-Maps` | 5:54:04 PM |
| `KL-Users-Restrictions` | 5:54:04 PM |
| `KL-Workstation-Security` | 5:54:04 PM |


![Domain status page, 5 GPOs](../../screenshots/phase-07-group-policy/5.png)

![Group Policy Objects list](../../screenshots/phase-07-group-policy/6.png)

---

## 7.4 `KL-Users-Restrictions`: Block Control Panel

**Why:** a normal user does not need Control Panel. Blocking it stops casual changes to the network, the firewall and installed programs.

**What these screenshots show:**

* I right-clicked `KL-Users-Restrictions` and chose **Edit**. The **Group Policy Management Editor** opens with the title `KL-Users-Restrictions [DC01.KASHIFLAB.LOCAL] Policy`. It has two parts: **Computer Configuration** and **User Configuration**.
* I selected **User Configuration**. Its description says these settings apply to users **regardless of which computer they log on to**.
* I expanded **User Configuration > Policies > Administrative Templates > Control Panel**. The sub-folders are *Add or Remove Programs*, *Display*, *Personalization*, *Printers*, *Programs* and *Regional and Language Options*.
* Clicking the `Control Panel` folder shows five settings: *Hide specified Control Panel items*, *Always open All Control Panel Items when opening Control Panel*, **Prohibit access to Control Panel and PC settings**, *Show only specified Control Panel items* and *Settings Page Visibility*. All are **Not configured**.
* I opened **Prohibit access to Control Panel and PC settings**. It starts as **Not Configured**. The help text says it **prevents `Control.exe` and `SystemSettings.exe` from starting**, so users cannot open Control Panel or PC settings.
* I selected **Enabled** and clicked OK. The list now shows the **State = Enabled** for this setting.

![Editor opened for KL-Users-Restrictions](../../screenshots/phase-07-group-policy/7.png)

![User Configuration selected](../../screenshots/phase-07-group-policy/8.png)

![Path to the Control Panel folder](../../screenshots/phase-07-group-policy/9.png)

![Settings inside the Control Panel folder](../../screenshots/phase-07-group-policy/10.png)

![Prohibit access, Not Configured](../../screenshots/phase-07-group-policy/11.png)

![Prohibit access, Enabled selected](../../screenshots/phase-07-group-policy/12.png)

![State is now Enabled](../../screenshots/phase-07-group-policy/13.png)

---

## 7.5 `KL-Drive-Maps`: Department Drives

**Why:** users should not type `\\DC01\HR` by hand. The GPO gives each user the right drive letters at sign-in, and **item-level targeting** makes sure each department only gets its own drive. The permissions from Phase 6 still decide who can really open it.

**What these screenshots show:**

* In the `KL-Drive-Maps` **Scope** tab, **Links** shows one link: location `Users`, **Enforced = No**, **Link Enabled = Yes**, path `kashiflab.local/KashifLab/Users`. **Security Filtering** shows `Authenticated Users`, and the WMI filter is `<none>`.
* In the editor I went to **User Configuration > Preferences > Windows Settings > Drive Maps**. The list is empty at the start (*There are no items to show in this view*).
* I created each drive with **New > Mapped Drive**. The **New Drive Properties** window has two tabs, **General** and **Common**, and the action is **Update**. For each drive I filled in **Location**, ticked **Reconnect** and chose the drive letter under **Use**.

**The `P:` drive and a typing mistake:**

* For `P:` the Location shows **`\\DC01\\Public`**, with **two backslashes after `DC01`**. This is a **mistake**. The correct path is `\\DC01\Public`. With the wrong path the drive cannot be mapped. **Fix:** double-click `P:` in the list and correct **Location** to `\\DC01\Public`.
* `P:` has **no targeting**, so every user in the OU gets it.

**The `I:` drive and item-level targeting:**

* `I:` points to `\\DC01\IT`. On the **Common** tab I ticked **Item-level targeting** and clicked **Targeting**. The **Targeting Editor** has a **New Item** menu with many conditions (Computer Name, Domain, IP Address Range, Operating System, Organizational Unit, **Security Group**, Time Range, and more). I chose **Security Group**.
* The item reads *the user is a member of the security group `KASHIFLAB\GG_IT`*, with **User in group** selected. The SID of `GG_IT` ends in `-1105`.

**The `H:` and `S:` drives:**

* `H:` points to `\\DC01\HR` and `S:` points to `\\DC01\Sales`.
* For `S:` the targeting item reads *the user is a member of the security group `KASHIFLAB\GG_Sales`*, with **User in group** selected. The SID ends in `-1107`.

**The final list:**

| Drive | Order | Action | Path | Targeting |
| :--- | :--- | :--- | :--- | :--- |
| `P:` | 1 | Update | `\\DC01\\Public` (typo, see above) | none |
| `I:` | 2 | Update | `\\DC01\IT` | `GG_IT` |
| `H:` | 3 | Update | `\\DC01\HR` | yes (**Filtered directly: Yes**) |
| `S:` | 4 | Update | `\\DC01\Sales` | `GG_Sales` |

![KL-Drive-Maps, Scope tab](../../screenshots/phase-07-group-policy/14.png)

![Drive Maps, empty list](../../screenshots/phase-07-group-policy/15.png)

![New Drive Properties, empty form](../../screenshots/phase-07-group-policy/16.png)

![P: drive with the typo](../../screenshots/phase-07-group-policy/17.png)

![I: drive to the IT share](../../screenshots/phase-07-group-policy/18.png)

![Targeting Editor, New Item menu](../../screenshots/phase-07-group-policy/19.png)

![Targeting I: to the group GG_IT](../../screenshots/phase-07-group-policy/20.png)

![H: drive to the HR share](../../screenshots/phase-07-group-policy/21.png)

![S: drive to the Sales share](../../screenshots/phase-07-group-policy/22.png)

![Targeting S: to the group GG_Sales](../../screenshots/phase-07-group-policy/23.png)

![Drive Maps list with all four drives](../../screenshots/phase-07-group-policy/24.png)

---

## 7.6 `KL-Workstation-Security`: Lock Screen and USB

**Why:** an unlocked screen and a free USB port are two of the easiest ways to steal data from an office computer. Both are **Computer Configuration** settings, so they apply to every user of a workstation.

**Setting 1: Machine inactivity limit**

* I edited `KL-Workstation-Security` and opened **Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies**. It contains **Audit Policy**, **User Rights Assignment** and **Security Options**.
* In **Security Options** the setting **Interactive logon: Machine inactivity limit** is **Not Defined**.
* I opened it, ticked **Define this policy setting** and entered **600** seconds. The window reads *Machine will be locked after 600 seconds*. So the screen locks after 10 minutes without keyboard or mouse use.

**Setting 2: Deny all removable storage**

* I went to **Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access**. The folder holds **19 settings**: per-class deny settings for CD and DVD, floppy drives, removable disks, tape drives and WPD devices, plus *All Removable Storage classes: Deny all access*.
* I opened **All Removable Storage classes: Deny all access**. It was **Not Configured**. The help text says that this setting **takes precedence over the individual class settings**, and that if it is enabled, **no access is allowed to any removable storage class**.
* I selected **Enabled**.

![Security Settings, Local Policies](../../screenshots/phase-07-group-policy/25.png)

![Security Options, Machine inactivity limit](../../screenshots/phase-07-group-policy/26.png)

![Machine inactivity limit set to 600 seconds](../../screenshots/phase-07-group-policy/27.png)

![Administrative Templates, System](../../screenshots/phase-07-group-policy/28.png)

![Removable Storage Access settings](../../screenshots/phase-07-group-policy/29.png)

![Deny all access, Not Configured](../../screenshots/phase-07-group-policy/30.png)

**📸 Screenshot 31: Deny all access, Enabled**

![Deny all access, Enabled](../../screenshots/phase-07-group-policy/31.png)

---

## 7.7 Verify the GPOs

**What this screenshot shows:**

```powershell
Get-GPO -All | Select DisplayName, GpoStatus
Get-GPInheritance -Target "OU=IT,OU=Users,$base" | Select -ExpandProperty InheritedGpoLinks | Select DisplayName, Enabled, Order
```

* `Get-GPO -All` lists **five GPOs**, all with **GpoStatus = AllSettingsEnabled**: `KL-Drive-Maps`, `Default Domain Policy`, `KL-Workstation-Security`, `Default Domain Controllers Policy` and `KL-Users-Restrictions`.
* `Get-GPInheritance` on the `IT` OU shows which GPOs **reach** it, even though none is linked directly to `IT`:

| GPO | Enabled | Order | Where it comes from |
| :--- | :--- | :--- | :--- |
| `KL-Users-Restrictions` | True | 1 | Linked to `KashifLab > Users` |
| `KL-Drive-Maps` | True | 2 | Linked to `KashifLab > Users` |
| `Default Domain Policy` | True | 1 | Linked to the domain (inherited) |

* So **inheritance works**: both of my user GPOs and the domain policy apply to users in the `IT` OU. `KL-Workstation-Security` is not in the list because it is linked to a computer OU, not to a user OU.

![Verify the GPOs and the inheritance](../../screenshots/phase-07-group-policy/32.png)

---

## 7.8 Back Up the GPOs

**Why:** a wrong edit to a GPO can lock users out or open a security hole. A backup lets me restore the old version with `Restore-GPO`.

**What this screenshot shows:**

```powershell
New-Item -ItemType Directory -Path C:\GPOBackup -Force | Out-Null
Backup-GPO -All -Path C:\GPOBackup
```

* The command creates `C:\GPOBackup` and backs up **all five GPOs** into it. For each GPO it prints the **DisplayName**, the **GpoId**, a new backup **Id**, the **BackupDirectory** `C:\GPOBackup` and the **CreationTime** (10:15 PM).
* The backed-up GPOs are `KL-Drive-Maps`, `Default Domain Policy`, `KL-Workstation-Security`, `Default Domain Controllers Policy` and `KL-Users-Restrictions`.

![Backup of all GPOs](../../screenshots/phase-07-group-policy/33.png)

---

## 7.9 What I Expect in Phase 8

These GPOs have no effect on `DC01` itself. In Phase 8, after `CLIENT01` joins the domain, I will prove each one:

| GPO | Expected result on `CLIENT01` | How I will check |
| :--- | :--- | :--- |
| `KL-Users-Restrictions` | A normal user (for example `ali.raza`) cannot open Control Panel or PC settings | Try to open it, and run `gpresult /r` |
| `KL-Drive-Maps` | `ali.raza` sees `P:` and `I:`. `sara.khan` sees `P:` and `H:`. Nobody sees another department's drive | File Explorer, This PC |
| `KL-Workstation-Security` | The screen locks after 10 minutes and USB storage is blocked | `gpresult /r` and a USB test (if possible) |

> ⚠️ **Important for Phase 8:** a computer that joins the domain lands in the default `Computers` **container**, and **a GPO cannot apply there**. I must **move `CLIENT01` into `KashifLab > Computers > Workstations`**, otherwise `KL-Workstation-Security` will not reach it.

---

## 7.10 Things to Watch in This Phase

| Problem | What happens | Fix |
| :--- | :--- | :--- |
| `P:` location typed as `\\DC01\\Public` (two backslashes) | The drive cannot be mapped | Edit the item and use `\\DC01\Public` |
| Setting looked for under the wrong node | *Prohibit access to Control Panel* is not found under Computer Configuration | It is a **User Configuration** setting. Check the node first |
| No targeting on a department drive | Every user gets the drive, even those who cannot open it | Tick **Item-level targeting** and add the **Security Group** |
| GPO linked to a container | GPO does nothing | Link only to OUs, the domain or a site |
| Computer left in the default `Computers` container | Computer GPOs never apply | Move the computer to `KashifLab > Computers > Workstations` |
| `$base` is not defined in a new PowerShell window | `New-GPLink` fails with a bad target | Run `$base = "OU=KashifLab,DC=kashiflab,DC=local"` again |
| GPO not visible on a client yet | Old settings remain for up to ~2 hours | Run `gpupdate /force` on the client, then sign out and in |
| Editing the `Default Domain Policy` for small changes | Hard to see what changed and why | Create a separate GPO, or back up before the change |

---

## 7.11 All Commands Used in This Phase

```powershell
# Create the GPOs
$base = "OU=KashifLab,DC=kashiflab,DC=local"
New-GPO -Name "KL-Users-Restrictions" -Comment "Restrictions for company users"
New-GPO -Name "KL-Drive-Maps" -Comment "Department drive letters"
New-GPO -Name "KL-Workstation-Security" -Comment "Security settings for workstations"

# Link them to the OUs
New-GPLink -Name "KL-Users-Restrictions" -Target "OU=Users,$base"
New-GPLink -Name "KL-Drive-Maps" -Target "OU=Users,$base"
New-GPLink -Name "KL-Workstation-Security" -Target "OU=Workstations,OU=Computers,$base"

# Verify
Get-GPO -All | Select DisplayName, GpoStatus
Get-GPInheritance -Target "OU=IT,OU=Users,$base" | Select -ExpandProperty InheritedGpoLinks | Select DisplayName, Enabled, Order

# Back up
New-Item -ItemType Directory -Path C:\GPOBackup -Force | Out-Null
Backup-GPO -All -Path C:\GPOBackup
```

**Settings configured in the Group Policy Management Editor (GUI):**

| GPO | Path | Setting |
| :--- | :--- | :--- |
| `KL-Users-Restrictions` | User Configuration > Policies > Administrative Templates > Control Panel | **Prohibit access to Control Panel and PC settings** = Enabled |
| `KL-Drive-Maps` | User Configuration > Preferences > Windows Settings > Drive Maps | `P:` `\\DC01\Public`, `I:` `\\DC01\IT` (`GG_IT`), `H:` `\\DC01\HR` (`GG_HR`), `S:` `\\DC01\Sales` (`GG_Sales`), action Update, Reconnect on |
| `KL-Workstation-Security` | Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options | **Interactive logon: Machine inactivity limit** = 600 seconds |
| `KL-Workstation-Security` | Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access | **All Removable Storage classes: Deny all access** = Enabled |

---

## 7.12 What I Learned

* **Group Policy sets a rule once and applies it to many.** A GPO has no effect until it is **linked** to an OU, and it can only be linked to OUs, the domain or a site.
* **User settings follow the user, computer settings follow the computer.** Knowing which node a setting lives in saves a lot of searching.
* **Inheritance** passes a GPO from a parent OU down to its child OUs. `Get-GPInheritance` shows exactly what reaches an OU.
* **Item-level targeting** lets one GPO give different drives to different departments, based on the `GG_` groups from Phase 5.
* A **small typing mistake** in a path (`\\DC01\\Public`) breaks a drive map without any warning in the editor.
* **Back up GPOs** before changing them. `Backup-GPO -All` takes one command.
* A GPO can be perfect and still do nothing if the **computer is in the wrong OU**. I will check this in Phase 8.

---

[🏠 Back to README](../../README.md) · [← Phase 06: File Share and Permissions](../phase-06-file-share-permissions/README.md) · [Phase 08: Join the Windows 11 Client →](../phase-08-windows-client-join/README.md)