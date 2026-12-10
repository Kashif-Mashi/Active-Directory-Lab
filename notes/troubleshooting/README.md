# Troubleshooting - Problems I Hit and How I Fixed Them

> This page is a real log of problems from building the lab. Each problem has: **symptom**, **cause**, **fix**, and the screenshots in the order they were taken. Details come first, the screenshot is directly under them.

| # | Problem | Phase | Status |
| :---: | :--- | :---: | :---: |
| T1 | Mouse does not work inside Windows Setup | 2 | Fixed |
| T2 | Windows Setup freezes on "Setup is starting" | 2 | Fixed |
| T3 | Install stuck on the Windows logo with spinning dots | 2 | Fixed |
| T4 | Host reports "A hypervisor has been detected" (VirtualBox runs slowly) | 2 | Worked around |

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

**Cause:** Too little free memory on the host plus a slow virtual CPU path (see T4). My laptop has 8 GB RAM and only about 2.75 GB was free before the VM started, so giving the VM 4 GB made Windows on the laptop swap to disk.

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

## T3 - Install stuck on the Windows logo with spinning dots

**Symptom:** After the first boot the Windows logo and dots spin for 10+ minutes with no progress. VirtualBox shows no error.

**Cause:** Same root causes as T2: a hypervisor active on the host (T4) and too little free RAM. Setup was not broken, just very slow.

**Fix:** Apply the settings from T2, then wait. If it still does not move after about 40 minutes, power the VM off and start Setup again from the ISO (the VM settings and the Phase 1 network setup stay).

Screenshots (in order):

![T3 step 1](../../screenshots/troubleshooting/stuck-at-boot-dots/1.png)

![T3 step 2](../../screenshots/troubleshooting/stuck-at-boot-dots/2.png)

![T3 step 3](../../screenshots/troubleshooting/stuck-at-boot-dots/3.png)

![T3 step 4](../../screenshots/troubleshooting/stuck-at-boot-dots/4.png)

![T3 step 5](../../screenshots/troubleshooting/stuck-at-boot-dots/5.png)

---

## T4 - "A hypervisor has been detected" on the host

**Symptom:** On the laptop, `systeminfo` shows that a hypervisor is present, and VirtualBox VMs run much slower than they should.

```powershell
systeminfo | findstr /i "hypervisor"
```

**Cause:** Windows 11 can start its own hypervisor at boot for Virtualization-based security (VBS) and Memory integrity. When it does, VirtualBox has to run on top of it.

**What I checked:**

```powershell
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard | Select VirtualizationBasedSecurityStatus
Get-WindowsOptionalFeature -Online | Where-Object {$_.State -eq "Enabled" -and $_.FeatureName -match "Hyper|VirtualMachine|Hypervisor|Sandbox|Containers|Subsystem"}
bcdedit /enum | findstr /i hypervisor
```

**What I changed:**
1. Windows Security > Device security > Core isolation details > **Memory integrity: Off**.
2. Turned off Hyper-V, Virtual Machine Platform, Windows Hypervisor Platform and Windows Sandbox in `optionalfeatures`.
3. Disabled VBS and related settings (administrator PowerShell):

```powershell
bcdedit /set hypervisorlaunchtype off
reg add "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard" /v EnableVirtualizationBasedSecurity /t REG_DWORD /d 0 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity" /v Enabled /t REG_DWORD /d 0 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\SystemGuard" /v Enabled /t REG_DWORD /d 0 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v LsaCfgFlags /t REG_DWORD /d 0 /f
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard" /v EnableVirtualizationBasedSecurity /t REG_DWORD /d 0 /f
```

4. `gpedit.msc > Computer Configuration > Administrative Templates > System > Device Guard > Turn On Virtualization Based Security` set to **Disabled**.
5. Restarted the laptop with **Restart** (not Shut down, because Fast Startup keeps the old state).

**Result:** Registry values and `hypervisorlaunchtype` showed Off and nothing was locked in UEFI. The install still finished using the Hyper-V paravirtualization setting from T2, because VirtualBox 7.x works alongside the Windows hypervisor, only slower.

**Side effects to remember:** WSL2, Docker Desktop and the Android emulator stop working while this is off. To undo: `bcdedit /set hypervisorlaunchtype auto`, tick the Windows features back on, and turn Memory integrity back on.

---

## Quick Reference

| If you see... | Try this first |
| :--- | :--- |
| Mouse dead in Setup | Input > Mouse Integration, then keyboard (`Tab`, `Enter`, `Alt+N`) |
| "Setup is starting" for 10+ min | RAM 2048 MB, Hyper-V paravirtualization, Host I/O Cache, wait |
| Logo and dots forever | Same as above, then restart Setup from the ISO if 40 min pass |
| VirtualBox turtle icon / slow VMs | Check `systeminfo`, turn off Memory integrity and VBS (T4) |

---

[Back to README](../../README.md) · [Phase 02: Domain Controller VM](../phase-02-domain-controller-vm/README.md)