# Phase 10 - Blue Team Audit and Hardening

[🏠 Back to README](../../README.md) · [← Phase 09: Kali Linux](../phase-09-kali-verify-scan/README.md) · [Phase 11: Backup and Snapshots →](../phase-11-backup-snapshots/README.md)

---

## 10.0 Goal and Plan

In Phase 9 I looked at the lab from the outside and found two weak points: wrong passwords never locked an account, and the audit settings were only half on. In this phase I fix them, and then **prove** that the fix works. This is the blue team loop: **find the weakness, fix it, attack it again, and read the log.**

| Step | What I do | Section |
| :-: | :--- | :-: |
| 1 | Record the starting state (password policy and audit policy) | 10.1 |
| 2 | Turn on Success **and** Failure auditing | 10.2 |
| 3 | Back up the policy, then fix lockout and password length | 10.3 |
| 4 | Attack my own account from Kali and watch it lock | 10.4 |
| 5 | Read the lockout event and unlock the account | 10.5 |
| 6 | Check the audit trail for account and group changes | 10.6 |
| 7 | Check the Security log size | 10.7 |
| 8 | Quick security check of SMB and accounts | 10.8 |
| 9 | Snapshot the hardened `DC01` | 10.10 |

Only `DC01` and `KALI01` run in this phase. `CLIENT01` stays saved. All commands are typed in PowerShell on `DC01` (run as Administrator), one command at a time.

**Terms used in this phase:**

| Term | Meaning |
| :--- | :--- |
| **Account lockout threshold** | The number of wrong passwords allowed before the account is locked. `0` means it never locks |
| **Observation window** | The time in which wrong passwords are counted |
| **Lockout duration** | How long a locked account stays locked |
| **Audit policy** | Tells Windows which actions to write into the Security log |
| **`auditpol`** | The command to read and change the advanced audit policy |
| **Event 4740** | A user account was locked out |
| **Event 4720** | A user account was created |
| **Event 4728** | A member was added to a security-enabled global group |
| **Backup-GPO** | Saves a copy of a GPO so I can go back to it |

> 📘 **Theory for this phase:** read the **Account Lockout**, **Auditing** and **Windows Event IDs** sections in [THEORY.md](../../THEORY.md).

> ⚠️ A lockout policy applies to **every** account in the domain, including my admin accounts. I only test it on `ali.raza`. If an account gets locked by mistake, `Unlock-ADAccount -Identity <name>` fixes it.

---

## 10.1 Check the Starting Point

**What these screenshots show:**

* `Get-ADDefaultDomainPasswordPolicy` shows the domain policy **before** my change:

| Setting | Before |
| :--- | :--- |
| `LockoutThreshold` | **0** (accounts never lock) |
| `LockoutDuration` | 10 minutes |
| `LockoutObservationWindow` | 10 minutes |
| `MinPasswordLength` | **7** |
| `ComplexityEnabled` | True |
| `PasswordHistoryCount` | 24 |
| `MaxPasswordAge` | 42 days |

* The top of the first screenshot still shows the table of failed logons from Phase 9.
* `auditpol /get` for seven subcategories shows the audit policy **before**: only **Logon** audits Success and Failure. `Account Lockout`, `User Account Management`, `Security Group Management`, `Credential Validation`, `Kerberos Authentication Service` and `Kerberos Service Ticket Operations` audit **Success** only, so their failures would not be logged.

![Password policy before, lockout threshold 0](../../screenshots/phase-10-blue-team-audit-harden/1.png)

![Audit policy before, mostly Success only](../../screenshots/phase-10-blue-team-audit-harden/2.png)

```powershell
Get-ADDefaultDomainPasswordPolicy | Select LockoutThreshold, LockoutDuration, LockoutObservationWindow, MinPasswordLength, ComplexityEnabled, PasswordHistoryCount, MaxPasswordAge
auditpol /get /subcategory:"Logon","Account Lockout","User Account Management","Security Group Management","Kerberos Authentication Service","Kerberos Service Ticket Operations","Credential Validation"
```

---

## 10.2 Turn On Auditing (Success and Failure)

**What this screenshot shows:**

* I ran `auditpol /set` for each of the seven subcategories with `/success:enable /failure:enable`. Every command printed **The command was successfully executed.**
* I ran `auditpol /get` again. All seven subcategories now show **Success and Failure**.
* Failures matter most for a defender: a failed logon, a failed ticket request and a failed credential check are the first signs of an attack.

![auditpol set and the result, Success and Failure for all](../../screenshots/phase-10-blue-team-audit-harden/3.png)

```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Account Lockout" /success:enable /failure:enable
auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable
auditpol /set /subcategory:"Security Group Management" /success:enable /failure:enable
auditpol /set /subcategory:"Kerberos Authentication Service" /success:enable /failure:enable
auditpol /set /subcategory:"Kerberos Service Ticket Operations" /success:enable /failure:enable
auditpol /set /subcategory:"Credential Validation" /success:enable /failure:enable
```

---

## 10.3 Fix the Lockout and Password Policy

**What this screenshot shows:**

* The top of the screenshot repeats the audit check from 10.2.
* **First a backup:** `Backup-GPO -Name "Default Domain Policy" -Path C:\GPOBackup` saved the current policy to `C:\GPOBackup` at 3:00 PM. If the change causes trouble I can restore it. This follows my own rule from Phase 7: never change the `Default Domain Policy` without a backup.
* **Then the change** with `Set-ADDefaultDomainPasswordPolicy`: lockout after **5** wrong passwords, a 15 minute observation window, a 15 minute lockout, and a minimum password length of **12**.
* `Get-ADDefaultDomainPasswordPolicy` confirms the **after** values:

| Setting | Before | After |
| :--- | :-: | :-: |
| `LockoutThreshold` | 0 | **5** |
| `LockoutDuration` | 10 min | **15 min** |
| `LockoutObservationWindow` | 10 min | **15 min** |
| `MinPasswordLength` | 7 | **12** |
| `ComplexityEnabled` | True | True |
| `PasswordHistoryCount` | 24 | 24 |
| `MaxPasswordAge` | 42 days | 42 days |

* The new minimum length only applies when a password is **changed**. Existing passwords keep working.

![Backup-GPO, Set-ADDefaultDomainPasswordPolicy and the new values](../../screenshots/phase-10-blue-team-audit-harden/4.png)

```powershell
Backup-GPO -Name "Default Domain Policy" -Path C:\GPOBackup
Set-ADDefaultDomainPasswordPolicy -Identity kashiflab.local -LockoutThreshold 5 -LockoutDuration 00:15:00 -LockoutObservationWindow 00:15:00 -MinPasswordLength 12
Get-ADDefaultDomainPasswordPolicy | Select LockoutThreshold, LockoutDuration, LockoutObservationWindow, MinPasswordLength, ComplexityEnabled, PasswordHistoryCount, MaxPasswordAge
```

---

## 10.4 Test the New Policy from Kali

**What this screenshot shows:**

* On `KALI01` I sent 6 login attempts for `KASHIFLAB\ali.raza` with a **made-up wrong password**, using a small `for` loop and `smbclient`.
* Attempts 1 to 5 returned **`NT_STATUS_LOGON_FAILURE`** (wrong password).
* Attempt 6 returned **`NT_STATUS_ACCOUNT_LOCKED_OUT`**. The account was locked after 5 wrong passwords, exactly the threshold I set.
* Then I tried the **real** password (typed at the prompt). It also returned **`NT_STATUS_ACCOUNT_LOCKED_OUT`**. Even the right password is refused while the account is locked, which is what stops a password guessing attack.
* Phase 9 showed that wrong passwords were only logged. Now they are logged **and stopped**.

![Kali loop, five failures, then account locked out](../../screenshots/phase-10-blue-team-audit-harden/11.png)

```bash
for i in $(seq 1 6); do smbclient -L //192.168.10.10 -U 'KASHIFLAB\ali.raza%WrongPass123!' ; done
smbclient -L //192.168.10.10 -U 'KASHIFLAB\ali.raza'
```

> 💡 This is a test on my own lab and my own test account. `WrongPass123!` is not a real password. The real password is never typed in a command.

---

## 10.5 What `DC01` Logged, and Unlock the Account

**What these screenshots show:**

* `Get-WinEvent` for **Event ID 4740** shows *A user account was locked out* at `3:01:57 PM`.
* **Account That Was Locked Out:** `ali.raza`.
* **Caller Computer Name: `KALI`**. The log tells me which machine caused the lockout. This is the line a defender looks at first.
* The **Subject** is the domain controller's own account (`DC01$`). This is normal: the DC writes the event, so the useful field is *Caller Computer Name*, not the Subject.
* `Search-ADAccount -LockedOut` lists **Ali Raza (`ali.raza`)** with **LockedOut = True**.
* `Unlock-ADAccount -Identity ali.raza` unlocks the account. The list I ran after it printed nothing, so no account is locked any more.

![Event 4740, ali.raza locked out, caller KALI](../../screenshots/phase-10-blue-team-audit-harden/5.png)

![Locked account list and Unlock-ADAccount](../../screenshots/phase-10-blue-team-audit-harden/6.png)

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4740} -MaxEvents 3 | Format-List TimeCreated, Message
Search-ADAccount -LockedOut | Select Name, SamAccountName, LockedOut
Unlock-ADAccount -Identity ali.raza
Search-ADAccount -LockedOut | Select Name, SamAccountName, LockedOut
```

> 💡 Kali and `DC01` show different time zones. The attack at about 5:02 PM on Kali is the `3:01 PM` event on `DC01`. Match events by the minute and the source name, not by the hour.

---

## 10.6 The Audit Trail for Account Changes

**What this screenshot shows:**

* I created a test user `audit.test` in the `IT` OU and added it to `GG_IT`. The password was typed in a hidden prompt (`Read-Host -AsSecureString`) and is not stored anywhere.
* A short script reads Event IDs **4720** (user created) and **4728** (member added to a group) and prints a table:

| Time | Id | Target | Member | By |
| :--- | :-: | :--- | :--- | :--- |
| 12/12 3:04:27 PM | 4728 | `GG_IT` | `CN=Audit Test,OU=IT,OU=Users,...` | Administrator |
| 12/12 3:04:27 PM | 4720 | `audit.test` | | Administrator |
| 12/10 5:08:32 PM | 4728 | `Domain Admins` | `CN=Kashif Admin,OU=Admins,...` | Administrator |
| 12/10 5:08:32 PM | 4720 | `kashif.admin` | | Administrator |
| 12/10 5:07:55 PM | 4728 | `GG_Sales` | `CN=Zainab Ali,OU=Sales,OU=Users,...` | Administrator |

* The log answers *who* did *what* and *when*. It also shows my own work from Phase 5: the creation of `kashif.admin` and adding it to `Domain Admins` on December 10.
* A new account that suddenly joins `Domain Admins` is one of the most important things a blue team watches for.

![Create test user, add to GG_IT, events 4720 and 4728](../../screenshots/phase-10-blue-team-audit-harden/8.png)

```powershell
$pw = Read-Host -AsSecureString "Test user password (12+ chars)"
New-ADUser -Name "Audit Test" -SamAccountName audit.test -AccountPassword $pw -Enabled $true -Path "OU=IT,OU=Users,OU=KashifLab,DC=kashiflab,DC=local"
Add-ADGroupMember -Identity GG_IT -Members audit.test

Get-WinEvent -FilterHashtable @{LogName='Security';Id=4720,4728} -MaxEvents 5 | ForEach-Object {
  $d=@{}; ([xml]$_.ToXml()).Event.EventData.Data | ForEach-Object { $d[$_.Name]=$_.'#text' }
  [pscustomobject]@{Time=$_.TimeCreated; Id=$_.Id; Target=$d.TargetUserName; Member=$d.MemberName; By=$d.SubjectUserName}
} | Format-Table -AutoSize
```

---

## 10.7 Check the Security Log Size

**What this screenshot shows:**

* I removed the test user with `Remove-ADUser -Identity audit.test -Confirm:$false`, so no test account stays in the domain.
* `wevtutil gl Security` shows **`maxSize: 134217728`** (128 MB). I then set the size to the same value with `wevtutil sl Security /ms:134217728` and checked again: still `134217728`.
* So Windows Server 2019 already uses a 128 MB Security log by default. The command changed nothing, but now the size is **set on purpose** and I know the log will not overwrite old events quickly.

![Remove the test user and check the Security log size](../../screenshots/phase-10-blue-team-audit-harden/9.png)

```powershell
Remove-ADUser -Identity audit.test -Confirm:$false
wevtutil gl Security | Select-String "maxSize"
wevtutil sl Security /ms:134217728
wevtutil gl Security | Select-String "maxSize"
```

---

## 10.8 Quick Security Check

**What this screenshot shows:**

* `Get-SmbServerConfiguration`: **`EnableSMB1Protocol` = False** (the old unsafe protocol is off) and **`RequireSecuritySignature` = True** (SMB messages must be signed). `RestrictNullSessAccess` shows no value in this output, so I could not confirm it here.
* `Get-ADUser -Filter *` lists every account with `Enabled`, `PasswordNeverExpires` and `LastLogonDate`:

| Account | Enabled | PasswordNeverExpires | Note |
| :--- | :-: | :-: | :--- |
| `Administrator` | True | **True** | Built-in admin. A password that never expires should be long and well protected |
| `Guest` | **False** | True | Disabled, as it should be |
| `krbtgt` | False | False | Disabled by design |
| `Ali Raza`, `Sara Khan`, `Kashif Admin` | True | False | Signed in during Phase 8 |
| `Hina Ahmed`, `Bilal Shah`, `Ahmed Malik`, `Zainab Ali` | True | False | Never signed in |

* The `Get-ADGroupMember "Domain Admins"` result is **not visible** in this screenshot, because the output of several commands in one block was merged. I did not repeat it in this phase.

![SMB settings and the account list](../../screenshots/phase-10-blue-team-audit-harden/10.png)

```powershell
Get-SmbServerConfiguration | Select EnableSMB1Protocol, RequireSecuritySignature, RestrictNullSessAccess
Get-ADGroupMember "Domain Admins" | Select Name, SamAccountName
Get-ADUser -Filter * -Properties PasswordNeverExpires,LastLogonDate | Select Name, Enabled, PasswordNeverExpires, LastLogonDate | Format-Table -AutoSize
```

---

## 10.9 Results and Open Points

| Finding from Phase 9 | What I did | Result |
| :--- | :--- | :-: |
| Wrong passwords never lock an account | Lockout threshold `0` to `5`, 15 min window and duration | ✅ Locked after 5 wrong passwords (10.4) |
| Lockout cannot be traced | Auditing on, Event 4740 read | ✅ `ali.raza` locked, caller `KALI` (10.5) |
| Failures were not audited | Success **and** Failure for 7 subcategories | ✅ (10.2) |
| Short passwords allowed | `MinPasswordLength` `7` to `12` | ✅ Applies at the next password change |
| Account and group changes | Events 4720 and 4728 read | ✅ (10.6) |
| Security log size | Checked and set to 128 MB | ✅ Was already 128 MB |
| SMB1 and SMB signing | Checked | ✅ SMB1 off, signing required |
| Guest account | Checked | ✅ Disabled |

**Still open (not done in this phase):**

| Open point | Why it is open |
| :--- | :--- |
| `Domain Admins` membership review | The output is not visible in screenshot 10. I should run it on its own |
| `RestrictNullSessAccess` value | It showed no value. Phase 9 showed an anonymous SMB login with an empty share list |
| Built-in `Administrator` has `PasswordNeverExpires = True` | Noted, not changed. In a real network it needs a very long password and monitoring |
| LDAP over SSL (ports 636 and 3269) | Probably no certificate. Optional for this lab |
| Event 1102 (audit log cleared) | Explained in theory only. I did not clear the log, because it would delete my Phase 9 evidence |

---

## 10.10 Snapshot of the Hardened DC01

**What this screenshot shows:**

I took a snapshot of `Dc-01` named **`Phase10-hardened`**. The name has no dot at the end, and the VM window title shows the previous snapshot `Phase9-kali-ready`. This snapshot is the base for the backups in Phase 11.

![Take Snapshot dialog, Phase10-hardened](../../screenshots/phase-10-blue-team-audit-harden/12.png)

---

## 10.11 Things to Watch in This Phase

| Problem | What happens | Fix |
| :--- | :--- | :--- |
| Lockout policy is domain wide | It also applies to `kashif.admin` and `Administrator` | Test only on `ali.raza`. Unlock with `Unlock-ADAccount` |
| Account stays locked | Even the right password is refused | Wait 15 minutes, or run `Unlock-ADAccount` |
| Lockout can be abused | An attacker can lock real users on purpose | Use a sensible threshold and watch Event 4740 |
| New password length applies later | Old short passwords still work | Reset or change passwords to apply the 12 character rule |
| `auditpol /set` is local to `DC01` | It is not centrally managed | For many servers use a GPO linked to the `Domain Controllers` OU |
| Several commands in one block | Tables merge and some output is hidden (like the `Domain Admins` list) | Run each command alone before a screenshot |
| Policy change without a backup | Hard to undo | Run `Backup-GPO` first |
| Clearing the Security log | Evidence is lost | Do not clear it. Event 1102 records a clear |
| Kali and `DC01` use different time zones | Times look different | Match by minute and source name |

---

## 10.12 All Commands Used in This Phase

**On `DC01` (PowerShell as Administrator):**

```powershell
# Starting point
Get-ADDefaultDomainPasswordPolicy | Select LockoutThreshold, LockoutDuration, LockoutObservationWindow, MinPasswordLength, ComplexityEnabled, PasswordHistoryCount, MaxPasswordAge
auditpol /get /subcategory:"Logon","Account Lockout","User Account Management","Security Group Management","Kerberos Authentication Service","Kerberos Service Ticket Operations","Credential Validation"

# Turn on auditing
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Account Lockout" /success:enable /failure:enable
auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable
auditpol /set /subcategory:"Security Group Management" /success:enable /failure:enable
auditpol /set /subcategory:"Kerberos Authentication Service" /success:enable /failure:enable
auditpol /set /subcategory:"Kerberos Service Ticket Operations" /success:enable /failure:enable
auditpol /set /subcategory:"Credential Validation" /success:enable /failure:enable

# Back up, then fix the policy
Backup-GPO -Name "Default Domain Policy" -Path C:\GPOBackup
Set-ADDefaultDomainPasswordPolicy -Identity kashiflab.local -LockoutThreshold 5 -LockoutDuration 00:15:00 -LockoutObservationWindow 00:15:00 -MinPasswordLength 12

# Read the lockout and unlock
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4740} -MaxEvents 3 | Format-List TimeCreated, Message
Search-ADAccount -LockedOut | Select Name, SamAccountName, LockedOut
Unlock-ADAccount -Identity ali.raza

# Audit trail test
$pw = Read-Host -AsSecureString "Test user password (12+ chars)"
New-ADUser -Name "Audit Test" -SamAccountName audit.test -AccountPassword $pw -Enabled $true -Path "OU=IT,OU=Users,OU=KashifLab,DC=kashiflab,DC=local"
Add-ADGroupMember -Identity GG_IT -Members audit.test
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4720,4728} -MaxEvents 5 | ForEach-Object {
  $d=@{}; ([xml]$_.ToXml()).Event.EventData.Data | ForEach-Object { $d[$_.Name]=$_.'#text' }
  [pscustomobject]@{Time=$_.TimeCreated; Id=$_.Id; Target=$d.TargetUserName; Member=$d.MemberName; By=$d.SubjectUserName}
} | Format-Table -AutoSize
Remove-ADUser -Identity audit.test -Confirm:$false

# Log size and quick checks
wevtutil gl Security | Select-String "maxSize"
wevtutil sl Security /ms:134217728
Get-SmbServerConfiguration | Select EnableSMB1Protocol, RequireSecuritySignature, RestrictNullSessAccess
Get-ADGroupMember "Domain Admins" | Select Name, SamAccountName
Get-ADUser -Filter * -Properties PasswordNeverExpires,LastLogonDate | Select Name, Enabled, PasswordNeverExpires, LastLogonDate | Format-Table -AutoSize
```

**On `KALI01` (terminal):**

```bash
for i in $(seq 1 6); do smbclient -L //192.168.10.10 -U 'KASHIFLAB\ali.raza%WrongPass123!' ; done
smbclient -L //192.168.10.10 -U 'KASHIFLAB\ali.raza'
```

---

## 10.13 What I Learned

* **Logging alone is not protection.** In Phase 9 the wrong passwords were recorded but nothing stopped them. A lockout threshold turns the log into a defence.
* **Failures are the useful part of auditing.** With only Success audited, a failed attack would leave no trace.
* **The log tells the story.** Event 4740 gave me the account (`ali.raza`) and the source machine (`KALI`). Events 4720 and 4728 show who created an account or changed a group, and when.
* **Prove every fix.** I did not just set the policy. I attacked my own account and saw `NT_STATUS_ACCOUNT_LOCKED_OUT` on the sixth try.
* **Hardening has a cost.** A lockout policy can be used by an attacker to lock real users. The threshold must be a balance.
* **Back up before you change.** `Backup-GPO` takes one command and makes the change reversible.
* **Do not assume, check.** I expected a small Security log, but it was already 128 MB. Reading the value first avoided a false claim.

---

[🏠 Back to README](../../README.md) · [← Phase 09: Kali Linux](../phase-09-kali-verify-scan/README.md) · [Phase 11: Backup and Snapshots →](../phase-11-backup-snapshots/README.md)