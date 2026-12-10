# Phase 6 - File Share and Permissions

[🏠 Back to README](../../README.md) · [← Phase 05: OUs, Users and Groups](../phase-05-ous-users-groups/README.md) · [Phase 07: Group Policy →](../phase-07-group-policy/README.md)

---

## 6.0 Goal and Plan

A file server is where most company data lives, so it is also where most data leaks happen. In this phase I create one shared folder per department and give access **only to the matching security group** from Phase 5. Nobody gets access as a single user.

| Folder | Share name | Who gets access |
| :--- | :--- | :--- |
| `C:\Shares\Public` | `\\DC01\Public` | `Domain Users` can read, `GG_IT` can modify |
| `C:\Shares\IT` | `\\DC01\IT` | `GG_IT` can modify |
| `C:\Shares\HR` | `\\DC01\HR` | `GG_HR` can modify |
| `C:\Shares\Sales` | `\\DC01\Sales` | `GG_Sales` can modify |

`SYSTEM`, `Administrators` and `Domain Admins` get **Full Control** on every folder, so the administrators can always manage and back up the data.

> 📘 **Theory for this phase:** read the sections on **file sharing, NTFS permissions and groups** in [THEORY.md](../../THEORY.md).

**Terms used in this phase:**

| Term | Meaning |
| :--- | :--- |
| **Share permission** | Controls who can reach a folder **over the network**. It has three levels: Read, Change, Full Control |
| **NTFS permission** | Controls what a user can do **inside** the folder (read, write, delete). It also applies to someone sitting at the server |
| **Most restrictive wins** | When share and NTFS permissions both apply, the user gets the **stricter** of the two |
| **Inheritance** | A subfolder copies the permissions of its parent. For a private folder I **turn it off** and set the permissions by hand |
| **Access-Based Enumeration (ABE)** | Users do not even **see** the folders they cannot open |
| **AGDLP** | The classic rule: **A**ccounts go into **G**lobal groups, global groups go into **D**omain **L**ocal groups, domain local groups get the **P**ermissions. In this small single-domain lab I skip the domain local step and give the permissions straight to the `GG_` groups |
| **`icacls`** | The command-line tool that shows and changes NTFS permissions |

**`icacls` letters used in this phase:**

| Letter | Meaning |
| :--- | :--- |
| `F` | Full control |
| `M` | Modify (read, write, delete) |
| `RX` | Read and execute |
| `(OI)` | Object inherit: the permission applies to **files** inside the folder |
| `(CI)` | Container inherit: the permission applies to **subfolders** |

> 💡 **Design choice:** I make the **share permission wide open** (`Authenticated Users` = Full) and do the real restricting with **NTFS**. This keeps all rules in one place, so there is one list to read and one list to audit.

> ⚠️ In a real company the file server is a **separate machine**. Here `DC01` plays both roles only because the laptop has 8 GB of RAM. All commands run in a **64-bit PowerShell as Administrator**.

---

## 6.1 Create the Folders

**What this screenshot shows:**

```powershell
New-Item -ItemType Directory -Path C:\Shares\Public,C:\Shares\IT,C:\Shares\HR,C:\Shares\Sales -Force
```

* One command created the four folders `Public`, `IT`, `HR` and `Sales` inside `C:\Shares`. `-Force` also creates the parent folder `C:\Shares` if it does not exist.
* PowerShell lists them as `d-----` (directories) with the time `5:29 PM`.

![Create the share folders](../../screenshots/phase-06-file-share-permissions/1.png)

---

**What this screenshot shows:**

```powershell
foreach ($d in "IT","HR","Sales") {
  $p = "C:\Shares\$d"
  icacls $p /inheritance:r | Out-Null
  icacls $p /grant "SYSTEM:(OI)(CI)F" "BUILTIN\Administrators:(OI)(CI)F" "KASHIFLAB\Domain Admins:(OI)(CI)F" "KASHIFLAB\GG_${d}:(OI)(CI)M" | Out-Null
}
```

* The loop runs once for each department folder.
* `icacls $p /inheritance:r` **removes the inherited permissions**. Without this step the `Users` group from the `C:\` drive could still read the folder.
* `icacls $p /grant ...` then adds only four entries: `SYSTEM`, `Administrators` and `Domain Admins` with **Full Control**, and the matching group (`GG_IT`, `GG_HR` or `GG_Sales`) with **Modify**.
* `${d}` (with curly braces) is needed so PowerShell does not read `$d:` as a drive-style variable.
* `| Out-Null` hides the `icacls` messages, so the window shows no output. The result is checked in section 6.4.

![NTFS permissions for IT, HR and Sales](../../screenshots/phase-06-file-share-permissions/2.png)

---

## 6.3 Permissions for Public and Creating the Shares

**What this screenshot shows:**

```powershell
icacls C:\Shares\Public /inheritance:r | Out-Null
icacls C:\Shares\Public /grant "SYSTEM:(OI)(CI)F" "BUILTIN\Administrators:(OI)(CI)F" "KASHIFLAB\Domain Admins:(OI)(CI)F" "KASHIFLAB\GG_IT:(OI)(CI)M" "KASHIFLAB\Domain Users:(OI)(CI)RX"
```

* `Public` is for everybody, so **`Domain Users`** gets only **read and execute (`RX`)**. `GG_IT` gets **Modify**, so the IT team can publish and update files there.
* This time `icacls` prints its message: *Successfully processed 1 files; Failed processing 0 files*.

Then I created the four shares:

```powershell
foreach ($s in "Public","IT","HR","Sales") {
  New-SmbShare -Name $s -Path "C:\Shares\$s" -FullAccess "Authenticated Users" -FolderEnumerationMode AccessBased
}
```

* `-FullAccess "Authenticated Users"` is the wide-open **share** permission. The NTFS permissions from 6.2 and 6.3 do the real restricting.
* `-FolderEnumerationMode AccessBased` turns on **Access-Based Enumeration**.
* PowerShell lists the new shares `Public`, `IT`, `HR` and `Sales` with their paths, and the scope `*` (all names of this server).

![Public permissions and the four shares](../../screenshots/phase-06-file-share-permissions/3.png)

---

## 6.4 Test Files and Verification with Commands

**What this screenshot shows:**

```powershell
foreach ($s in "Public","IT","HR","Sales") { "Test file for $s" | Out-File "C:\Shares\$s\readme.txt" }
Get-SmbShare | Where Name -in "Public","IT","HR","Sales" | Select Name, Path
Get-SmbShareAccess -Name HR
icacls C:\Shares\HR
icacls C:\Shares\Public
```

* The first command puts a small `readme.txt` in every folder. I will open these files from `CLIENT01` in Phase 8.
* `Get-SmbShare` lists the four shares and their folders.
* `icacls C:\Shares\HR` shows exactly **four** entries:

| Entry | Permission |
| :--- | :--- |
| `KASHIFLAB\GG_HR` | `(OI)(CI)(M)` Modify |
| `KASHIFLAB\Domain Admins` | `(OI)(CI)(F)` Full control |
| `BUILTIN\Administrators` | `(OI)(CI)(F)` Full control |
| `NT AUTHORITY\SYSTEM` | `(OI)(CI)(F)` Full control |

* There is **no `Users` or `Everyone` line**, so nobody outside HR and the administrators can open the folder. This is the result I wanted.
* `icacls C:\Shares\Public` shows `Domain Users` with `(RX)`, `GG_IT` with `(M)`, and the three administrator entries with `(F)`.
* `Get-SmbShareAccess -Name HR` printed only the word `HR` at the bottom. Its columns were squeezed into the table of the command before it, so the share permission line is **not readable in this screenshot**. Run it **alone** to see it (see section 6.7).

![Share list and the icacls result for HR and Public](../../screenshots/phase-06-file-share-permissions/4.png)

---

## 6.5 Check the Permissions in File Explorer

**What this screenshot shows:**

* In **File Explorer** I opened `C:\Shares`, which shows the four folders `HR`, `IT`, `Public` and `Sales`.
* I right-clicked `HR`, chose **Properties** and opened the **Security** tab.
* The list of groups shows only **`SYSTEM`**, **`GG_HR (KASHIFLAB\GG_HR)`**, **`Domain Admins (KASHIFLAB\Domain Admins)`** and **`Administrators (KASHIFLAB\Administrators)`**. This is the same result as the `icacls` output, now in the graphical view.
* The permission box below shows `SYSTEM` with Full control, Modify, Read & execute, List folder contents, Read and Write all ticked.
* I clicked **Advanced** to open the next test.

![HR folder, Security tab](../../screenshots/phase-06-file-share-permissions/5.png)

---

## 6.6 Effective Access Test

**Why this test:** I cannot log on to the Domain Controller as `hina.ahmed` (normal users are not allowed to sign in to a DC). The **Effective Access** tab solves this. It calculates what a chosen user can do in this folder, taking the user's group memberships into account.

**What these screenshots show:**

* In the **Advanced Security Settings for HR** window the owner is `Administrators (KASHIFLAB\Administrators)`. The tabs are **Permissions**, **Share**, **Auditing** and **Effective Access**. I opened **Effective Access**.
* The tab has **Select a user**, **Include group membership**, and the button **View effective access**, which stays grayed out until a user is chosen.
* When I clicked **Select a user** and typed the name, Windows showed this error:

> *An object (User, Group, or Built-in security principal) with the following name cannot be found: "hina.ahmad".*

* **The cause is a typing mistake.** I typed `hina.ahm`**`a`**`d`, but the account is `hina.ahm`**`e`**`d`. The user exists (it was created in Phase 5), so the error is only about the wrong spelling.

**Fix:** click **Close**, then type `hina.ahmed` again and click **Check Names**. If Windows still cannot find it, click **Advanced... > Find Now** and choose the user from the list, and check that **Locations** says `kashiflab.local`.

**What to expect with the correct name:**

| User | Group | Expected result on `HR` |
| :--- | :--- | :--- |
| `hina.ahmed` | `GG_IT` | **Nothing ticked**: no access |
| `sara.khan` | `GG_HR` | **Modify** and related items ticked |

I will repeat this check with real logons from `CLIENT01` in Phase 8.

![Effective Access tab](../../screenshots/phase-06-file-share-permissions/6.png)

![Error when the user name is misspelled](../../screenshots/phase-06-file-share-permissions/7.png)

---

## 6.7 Things to Watch in This Phase

| Problem | What happens | Fix |
| :--- | :--- | :--- |
| User name misspelled in the *Select a user* box (`hina.ahmad`) | *The following name cannot be found* | Type the exact `sAMAccountName` (`hina.ahmed`), click **Check Names**, or use **Advanced > Find Now** |
| `$d:` used inside a string (`"GG_$d:(OI)(CI)M"`) | PowerShell reads `$d:` as a drive-style variable and the permission fails | Write `${d}` with curly braces |
| `/inheritance:r` forgotten | The `Users` group from `C:\` can still read the private folder | Run `icacls <folder> /inheritance:r` first, then grant the groups |
| `Get-SmbShareAccess` shows only `HR` when run together with other commands | The columns of the first command cut the output | Run it **alone**: `Get-SmbShareAccess -Name HR \| Format-Table -AutoSize` |
| Share permission and NTFS permission differ | The **stricter** one wins | Keep the share open (`Authenticated Users`) and control access only with NTFS |
| A group has `Modify` but cannot change permissions | `Modify` does not include *Change permissions* | Only `Full control` (administrators) can change the permission list |
| Testing as a normal user on the DC | The logon is refused: *The sign-in method you're trying to use isn't allowed* | Normal users cannot log on to a DC. Test from `CLIENT01` in Phase 8 |

---

## 6.8 All Commands Used in This Phase

```powershell
# 1. Folders
New-Item -ItemType Directory -Path C:\Shares\Public,C:\Shares\IT,C:\Shares\HR,C:\Shares\Sales -Force

# 2. NTFS permissions on IT, HR and Sales
foreach ($d in "IT","HR","Sales") {
  $p = "C:\Shares\$d"
  icacls $p /inheritance:r | Out-Null
  icacls $p /grant "SYSTEM:(OI)(CI)F" "BUILTIN\Administrators:(OI)(CI)F" "KASHIFLAB\Domain Admins:(OI)(CI)F" "KASHIFLAB\GG_${d}:(OI)(CI)M" | Out-Null
}

# 3. NTFS permissions on Public
icacls C:\Shares\Public /inheritance:r | Out-Null
icacls C:\Shares\Public /grant "SYSTEM:(OI)(CI)F" "BUILTIN\Administrators:(OI)(CI)F" "KASHIFLAB\Domain Admins:(OI)(CI)F" "KASHIFLAB\GG_IT:(OI)(CI)M" "KASHIFLAB\Domain Users:(OI)(CI)RX"

# 4. Create the shares (open share permission, access-based enumeration)
foreach ($s in "Public","IT","HR","Sales") {
  New-SmbShare -Name $s -Path "C:\Shares\$s" -FullAccess "Authenticated Users" -FolderEnumerationMode AccessBased
}

# 5. Test files
foreach ($s in "Public","IT","HR","Sales") { "Test file for $s" | Out-File "C:\Shares\$s\readme.txt" }

# 6. Verify (run Get-SmbShareAccess on its own)
Get-SmbShare | Where Name -in "Public","IT","HR","Sales" | Select Name, Path
Get-SmbShareAccess -Name HR
icacls C:\Shares\HR
icacls C:\Shares\Public
```

---

## 6.9 What I Learned

* **Two layers of permissions:** the share decides who can reach the folder, NTFS decides what they can do. The **stricter** layer wins.
* **Give permissions to groups, never to single users.** When someone changes department, I only change the group membership.
* **Turn inheritance off** on private folders, then check the result with `icacls`, because a forgotten inherited `Users` entry would defeat the whole design.
* **Access-Based Enumeration** hides the folders a user cannot open, so people do not even see that `HR` exists.
* **Effective Access** is a safe way to test permissions for a user without logging in as that user. A small spelling mistake in the user name gives a confusing error.
* Always verify with a `Get-` command or `icacls`, not only with the command that made the change.

---

[🏠 Back to README](../../README.md) · [← Phase 05: OUs, Users and Groups](../phase-05-ous-users-groups/README.md) · [Phase 07: Group Policy →](../phase-07-group-policy/README.md)