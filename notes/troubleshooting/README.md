# Troubleshooting - Problems I Hit and How I Fixed Them

> This page is a real log of problems from building the lab. Each problem has: **symptom**, **cause**, **fix**, and the screenshots in the order they were taken. Details come first, the screenshot is directly under them.

| # | Problem | Phase | Status |
| :---: | :--- | :---: | :---: |
| T1 | Mouse does not work inside Windows Setup | 2 | Fixed |
| T2 | Windows Setup freezes on "Setup is starting" | 2 | Fixed |
| T3 | Stuck on the Windows logo with spinning dots, and "A hypervisor has been detected" on the laptop | 2 | Fixed |

---

## T1 - Mouse does not work inside Windows Setup

**Symptom:** The VM window opens, the keyboard works, but the mouse pointer does not move or click inside Windows Setup.

**Cause:** Windows Setup has no VirtualBox Guest Additions yet, so mouse integration has nothing to talk to. Setup also dislikes some virtual pointing devices.

**Fix (try in this order):**
1. In the VM window click **Input > Mouse Integration** and toggle it off and on.
2. Use the keyboard while the mouse is dead: `Tab` to move between fields, arrow keys to choose, `Enter` to confirm, `Alt + N` for Next.
3. With the VM powered off, open **Settings > System > Motherboard** and set **Pointing Device** to **PS/2 Mouse** (or **USB Tablet** if PS/2 fails).
4. Click inside the VM window once, and press the Host key (**Right Ctrl**) to release the mouse back to your laptop.

Screenshots (in order):

![T1 step 1](../../screenshots/troubleshooting/mouse-not-working/1.png)

![T1 step 2](../../screenshots/troubleshooting/mouse-not-working/2.png)

![T1 step 3](../../screenshots/troubleshooting/mouse-not-working/3.png)

---

## T2 - Windows Setup freezes on "Setup is starting"

**Symptom:** Setup boots, shows "Setup is starting" with an hourglass, and never moves on.

**Cause:** Too little free memory on the host plus a slow virtual CPU path (see T3). My laptop has 8 GB RAM and only about 2.75 GB was free before the VM started, so giving the VM 4 GB made Windows on the laptop swap to disk.

**Fix:**
1. Power the VM off (**Machine > Close > Power Off**).
2. **Settings > System > Motherboard:** Base Memory **2048 MB**, untick Floppy in the boot order.
3. **Settings > System > Processor:** **2** CPUs.
4. **Settings > System > Acceleration:** Paravirtualization Interface **Hyper-V**, Nested Paging ticked.
5. **Settings > Storage:** SATA controller, tick **Use Host I/O Cache**.
6. Close Chrome and other heavy apps, start the VM, and wait. Slow is normal here; do not click inside it for the first 30 to 40 minutes.

Screenshots (in order):

![T2 step 1](../../screenshots/troubleshooting/setup-is-starting-hang/1.png)

![T2 step 2](../../screenshots/troubleshooting/setup-is-starting-hang/2.png)

![T2 step 3](../../screenshots/troubleshooting/setup-is-starting-hang/3.png)

![T2 step 4](../../screenshots/troubleshooting/setup-is-starting-hang/4.png)

---

## T3 - Stuck on the Windows logo with spinning dots, and "A hypervisor has been detected"

**Symptom:** After booting the Windows Server 2019 installer, the Windows logo and the spinning dots stayed on screen for 10 minutes, then for about an hour. No error, no progress, and no other app (not even Chrome) was using the laptop. On the laptop, this command reported a hypervisor:

```powershell
systeminfo | findstr /i "hypervisor"
```

> Hyper-V Requirements: A hypervisor has been detected. Features required for Hyper-V will not be displayed.

**Cause:** Windows 11 can start its own hypervisor at boot for security features: **Virtualization-based security (VBS)**, **Memory integrity**, **System Guard**, **Credential Guard** and **Windows Hello enhanced sign-in security**. When it is running, VirtualBox has to run on top of it. That is slow, and a Windows install inside the VM looks frozen on the logo. Low free RAM on the laptop made it worse.

> ⚠️ **Warning, read before you change anything**
>
> * These steps **turn off security features of your laptop**: Memory integrity, VBS, and Windows Hello enhanced sign-in security. Do this only on your **own laptop** and turn them back on after the project (undo steps are at the end of this section).
> * **WSL2, Docker Desktop, Windows Sandbox and the Android emulator stop working** while the hypervisor is off.
> * Changing the Windows Hello setting makes Windows **ask you to set a new sign-in PIN** after the restart. Make sure you can sign in with your **account password** first (see step 11).
> * You must **Restart** the laptop (not Shut down) after the changes.

> ✅ **What this fixes:** after these steps the hypervisor is gone, VirtualBox uses the CPU's own virtualization (VT-x or AMD-V) directly, **the VM no longer gets stuck on the dots**, and Windows Server installs in about 15 minutes. If the hypervisor is **still detected** after steps 1 to 10, go on to step 11: the **Windows Hello** setting is the last thing that keeps it alive.

### Step 1 - The symptom: logo and dots that never move

**What these screenshots show:** the Windows logo with spinning dots in the VM window. It never reaches the installer or the desktop. I waited more than an hour before treating it as a real hang, not just slowness.

![Stuck on the Windows logo and dots](../../screenshots/troubleshooting/stuck-at-boot-dots/1.png)

![Stuck on the Windows logo and dots, later](../../screenshots/troubleshooting/stuck-at-boot-dots/2.png)

### Step 2 - Check the laptop for a hypervisor

**What this screenshot shows:** PowerShell on the **laptop** (not the VM), run as Administrator. The output also lists *Hypervisor enforced Code Integrity*, which is Memory integrity.

```powershell
systeminfo | findstr /i "hyper-v hypervisor"
```

![Hypervisor detected](../../screenshots/troubleshooting/stuck-at-boot-dots/3.png)

### Step 3 - Turn off Memory integrity

**What these screenshots show:** Windows Security, then **Device security**, then **Core isolation details**. I switched **Memory integrity** to **Off**. I did not restart yet.


![Core isolation, Memory integrity](../../screenshots/troubleshooting/stuck-at-boot-dots/4.png)

![Memory integrity switched off](../../screenshots/troubleshooting/stuck-at-boot-dots/5.png)

### Step 4 - Turn off the Windows hypervisor features

**What these screenshots show:** `Win + R`, `optionalfeatures`, then **unticking** these when they appear: Hyper-V, Virtual Machine Platform, Windows Hypervisor Platform, Windows Sandbox. I then confirmed none were enabled:

```powershell
Get-WindowsOptionalFeature -Online | Where-Object {$_.State -eq "Enabled" -and $_.FeatureName -match "Hyper|VirtualMachine|Hypervisor|Sandbox|Containers|Subsystem"} | Select FeatureName
```

The command printed nothing, so no such feature was enabled.

![Windows Features](../../screenshots/troubleshooting/stuck-at-boot-dots/6.png)

![Feature check, nothing enabled](../../screenshots/troubleshooting/stuck-at-boot-dots/7.png)

### Step 5 - Stop Windows from starting its hypervisor at boot

**What this screenshot shows:** the boot setting changed in Administrator PowerShell, and then checked:

```powershell
bcdedit /set hypervisorlaunchtype off
bcdedit /enum | findstr /i hypervisorlaunchtype
```

The second command printed `hypervisorlaunchtype Off`.

![hypervisorlaunchtype Off](../../screenshots/troubleshooting/stuck-at-boot-dots/8.png)

### Step 6 - Disable Virtualization-based security in Group Policy

**What these screenshots show:** `gpedit.msc`, then **Computer Configuration > Administrative Templates > System > Device Guard**. The policy **Turn On Virtualization Based Security** was *Not configured*. I right-clicked it, chose **Edit**, set it to **Disabled**, and clicked Apply and OK.

![Device Guard policy list](../../screenshots/troubleshooting/stuck-at-boot-dots/9.png)

![Edit the policy](../../screenshots/troubleshooting/stuck-at-boot-dots/10.png)

![Policy set to Disabled](../../screenshots/troubleshooting/stuck-at-boot-dots/11.png)

### Step 7 - Restart the laptop and check again

**What this screenshot shows:** after a **Restart**, the same command still said **"A hypervisor has been detected"**. So something else was still turning it on.

```powershell
systeminfo | findstr /i "hypervisor"
```

![Still detected after the first restart](../../screenshots/troubleshooting/stuck-at-boot-dots/12.png)

### Step 8 - Check Virtualization-based security in System Information

**What this screenshot shows:** `msinfo32`, bottom of **System Summary**: **Virtualization-based security: Running**, with *Base Virtualization Support, Secure Boot, DMA Protection, UEFI Code Readonly* available, and the line *A hypervisor has been detected*. So VBS was still running.

![msinfo32, VBS Running](../../screenshots/troubleshooting/stuck-at-boot-dots/13.png)

### Step 9 - Check and set the registry values

**What these screenshots show:** the Device Guard registry keys. `EnableVirtualizationBasedSecurity` and `HypervisorEnforcedCodeIntegrity` were `0x0`, and both `Locked` values were `0x0`, so nothing was locked in the UEFI. There was no `Mandatory` value. I also set the related values to 0:

```powershell
reg query "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard" /s
reg add "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard" /v EnableVirtualizationBasedSecurity /t REG_DWORD /d 0 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity" /v Enabled /t REG_DWORD /d 0 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\SystemGuard" /v Enabled /t REG_DWORD /d 0 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v LsaCfgFlags /t REG_DWORD /d 0 /f
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard" /v EnableVirtualizationBasedSecurity /t REG_DWORD /d 0 /f
reg query "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard" /v Mandatory
```

![Registry query, Device Guard](../../screenshots/troubleshooting/stuck-at-boot-dots/14.png)

![Registry values set to 0](../../screenshots/troubleshooting/stuck-at-boot-dots/15.png)

![Registry values after the change](../../screenshots/troubleshooting/stuck-at-boot-dots/16.png)

### Step 10 - Read the real VBS status

**What these screenshots show:** the Windows Management view of Device Guard. `HypervisorPresent` was `True`, and `VirtualizationBasedSecurityStatus` was **2** (Running), with `SecurityServicesRunning {0}` (no Credential Guard). The registry said off, but VBS was still running, so another **scenario** was keeping it alive.

```powershell
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard | Select VirtualizationBasedSecurityStatus, SecurityServicesConfigured, SecurityServicesRunning
```
![HypervisorPresent True](../../screenshots/troubleshooting/stuck-at-boot-dots/17.png)

![VBS status 2](../../screenshots/troubleshooting/stuck-at-boot-dots/18.png)

### Step 11 - The last cause: the Windows Hello scenario

**What these screenshots show:** I listed every Device Guard **scenario** and set to 0 any that was on. The one that was on was **`WindowsHello = 1`**. This is Windows Hello **enhanced sign-in security**, and it keeps the secure kernel and the hypervisor running even when VBS and Memory integrity are off.

```powershell
$base = "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios"
Get-ChildItem $base | ForEach-Object {
  $v = (Get-ItemProperty $_.PSPath).Enabled
  "$($_.PSChildName) = $v"
  if ($v -eq 1) { Set-ItemProperty $_.PSPath -Name Enabled -Value 0; "   -> set to 0" }
}
```

Output:

```text
HypervisorEnforcedCodeIntegrity = 0
KernelShadowStacks = 0
KeyGuard =
SystemGuard = 0
WindowsHello = 1
   -> set to 0
```

> ⚠️ **Windows Hello and your PIN, use this wisely.** After this change and the restart, Windows asks you to **enter a new sign-in PIN**, because the old one was protected by the setting I turned off.
>
> * If a **Microsoft account is linked** to your Windows sign-in, Windows lets you create a **new PIN** after confirming your account, so you do not lose access.
> * If you only have a local account, or you do not remember the account password, you could be **locked out**. Before you do this step, make sure you can sign in with your **account password**, and know your Microsoft account email and password.
> * Do this step only if the hypervisor is still detected after steps 1 to 10.

![Scenarios script output](../../screenshots/troubleshooting/stuck-at-boot-dots/19.png)

![WindowsHello set to 0](../../screenshots/troubleshooting/stuck-at-boot-dots/20.png)

### Step 12 - Restart and set the new PIN

**What these screenshots show:** after the **Restart** (not Shut down), Windows asked me to **set up a new PIN**. I confirmed with my account and created the PIN, and then signed in normally.

![New PIN prompt](../../screenshots/troubleshooting/stuck-at-boot-dots/21.png)

![New PIN created](../../screenshots/troubleshooting/stuck-at-boot-dots/22.png)

### Step 13 - Verify the hypervisor is gone

**What this screenshot shows:** after the restart, the same two commands returned `False` and status `0`. The hypervisor is no longer running.

```powershell
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard | Select VirtualizationBasedSecurityStatus
```

Result: `False` and `0`.

![HypervisorPresent False](../../screenshots/troubleshooting/stuck-at-boot-dots/23.png)

### Step 14 - Set the VM settings for the install

**What these screenshots show:** with the VM powered off, **Settings** in VirtualBox:

* **System > Motherboard:** Base Memory **2048 MB**, Floppy unticked, Pointing Device **PS/2 Mouse** (or USB Tablet).
* **System > Acceleration:** Paravirtualization Interface **Hyper-V** (or Default), **Enable Nested Paging ticked**.
* **System > Processor:** **2** CPUs.
* **Storage:** SATA controller with **Use Host I/O Cache** ticked and the Windows Server ISO still in the optical drive.

![VM settings, Motherboard](../../screenshots/troubleshooting/stuck-at-boot-dots/24.png)

![VM settings, Acceleration](../../screenshots/troubleshooting/stuck-at-boot-dots/25.png)

![VM settings, Storage](../../screenshots/troubleshooting/stuck-at-boot-dots/26.png)

### Step 15 - Result: the VM no longer gets stuck

**What this screenshot shows:** the VM started and went past the Windows logo and dots in seconds, then Windows Setup ran at normal speed and the install finished in about 15 minutes. The full install is documented in [Phase 3](../phase-03-install-ad-ds/README.md).

![The VM boots past the dots](../../screenshots/troubleshooting/stuck-at-boot-dots/27.png)

### How to undo these changes after the project

Do this when the lab is finished and you want the laptop's security features back:

```powershell
bcdedit /set hypervisorlaunchtype auto
reg add "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard" /v EnableVirtualizationBasedSecurity /t REG_DWORD /d 1 /f
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\WindowsHello" -Name Enabled -Value 1
```

Then:
1. In `gpedit.msc`, set **Turn On Virtualization Based Security** back to **Not configured**.
2. Turn **Memory integrity** back **On** in Windows Security.
3. Tick the Windows features (Virtual Machine Platform, and so on) again in `optionalfeatures` if you use WSL2, Docker or the Android emulator.
4. **Restart.**

---

## Quick Reference

| If you see... | Try this first |
| :--- | :--- |
| Mouse dead in Setup | Input > Mouse Integration, then keyboard (`Tab`, `Enter`, `Alt+N`) |
| "Setup is starting" for 10+ min | RAM 2048 MB, Hyper-V paravirtualization, Host I/O Cache, wait |
| Logo and dots for 10+ min, or `systeminfo` says "A hypervisor has been detected" | Turn off Memory integrity, VBS and the Windows Hello scenario (T3), then restart |
| VirtualBox turtle icon / slow VMs | Same as above: check `HypervisorPresent` |
| `Rename-Computer : A parameter cannot be found` | The parameter is `-NewName`, not `-NetName` |

---

[Back to README](../../README.md) · [Phase 02: Domain Controller VM](../phase-02-domain-controller-vm/README.md)