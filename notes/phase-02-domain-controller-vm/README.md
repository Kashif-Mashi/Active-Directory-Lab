# Phase 2 - Domain Controller VM

[🏠 Back to README](../../README.md) · [← Phase 01: VirtualBox Network Setup](../phase-01-virtualbox-network/README.md) · [Phase 03: Install AD DS and Create the Domain →](../phase-03-install-ad-ds/README.md)

---

## 2.0 Goal of This Phase

Create the virtual machine that will become the **Domain Controller**, install Windows Server 2019 on it, and give it a proper name and a fixed IP address.

| Item | Planned value | Value used at creation |
| :--- | :--- | :--- |
| VM name | `DC01` | `Dc01` |
| Operating system | Windows Server 2019, 64-bit | Windows Server 2019 Standard Evaluation |
| RAM | 2 GB | 2048 MB |
| CPUs | 2 | 2 |
| Disk | 40 GB, dynamic | 40 GB VDI, dynamically allocated |
| Firmware | BIOS (EFI off) | EFI unticked |
| Network | Internal Network `adlab` | Set up in [Phase 1](../phase-01-virtualbox-network/README.md) |
| IP address | `192.168.10.10` (static) | Set in section 2.7 |

> 📘 **Why a server needs a fixed IP and a good name:** read [THEORY.md, Part A7: Our Lab Network Design](../../THEORY.md#a7-our-lab-network-design).

---

## 2.1 Starting Point: VirtualBox Manager

**What this screenshot shows:**

* The VirtualBox Manager before I created anything for this lab.
* The only VM in the list is an older, unrelated one named `centos os` (Red Hat 64-bit, Powered Off).
* Its details give a useful comparison for later: 4096 MB RAM, 2 processors, 10 GB disk, and Adapter 1 on NAT.
* This lab's server will be added next to it.

![VirtualBox Manager before creating DC01](../../screenshots/phase-02-domain-controller-vm/1.png)

---

## 2.2 Create the VM: Name and Operating System

**What this screenshot shows:**

* I clicked **New**, which opened the **New Virtual Machine** wizard.
* **VM Name:** `Dc01` (a green tick shows the name is valid).
* **VM Folder:** `C:\Users\...\VirtualBox VMs`.
* **ISO Image:** the Windows Server 2019 evaluation ISO (`17763.3650.221105-1748.rs5_release_svc_refresh_SERVER_EVAL_x64FRE_en-us.iso`).
* **OS Edition:** VirtualBox read the ISO and detected **Windows Server 2019 Standard Evaluation (10.0.17763.3650 / x64 / en-US)**. This field is greyed out because it is detected, not chosen.
* **OS:** Microsoft Windows. **OS Version:** Windows Server 2019 (64-bit).
* **Proceed with Unattended Installation:** **unticked**. I wanted to go through the Windows setup myself, so every step can be documented.

> ℹ️ A Windows Server **Evaluation** edition runs as a trial for 180 days, which is more than enough for this lab.

![New Virtual Machine wizard, name and ISO](../../screenshots/phase-02-domain-controller-vm/2.png)

---

## 2.3 Virtual Hardware: Memory and CPUs

**What this screenshot shows:**

* The **Specify virtual hardware** section of the wizard.
* **Base Memory:** **2048 MB** (the slider runs from 4 MB to 8192 MB, matching my 8 GB laptop).
* **Number of CPUs:** **2** (the slider runs from 1 to 8).
* **Use EFI:** **unticked**, so the VM uses classic BIOS boot, which is simpler and works well for Server 2019.

**Why these values:** my laptop has only 8 GB of RAM, so the lab budget is tight. The Domain Controller gets 2 GB, which is the practical minimum for Windows Server with a desktop.


![Virtual hardware (RAM and CPUs)](../../screenshots/phase-02-domain-controller-vm/3.png)

> ⚠️ **Later change:** while troubleshooting a Windows Setup freeze, I raised the VM to **4 GB RAM** and 2 CPUs. After the install is finished I plan to lower it again (2 to 3 GB) so that DC01, CLIENT01 and Kali can run together on 8 GB.

---

## 2.4 Virtual Hard Disk

**What this screenshot shows:**

* The **Specify virtual hard disk** section.
* **Create a New Virtual Hard Disk** is selected.
* **File location:** `...\VirtualBox VMs\Dc01\Dc01.vdi`.
* **Disk Size:** **40 GB.**
* **Format:** **VDI (VirtualBox Disk Image).**
* **Pre-allocate Full Size:** **unticked.** The disk is **dynamically allocated**, so the file on my laptop starts small and only grows as Windows uses space (up to 40 GB). This matters because my laptop has only 75 GB free.
* **Split Disk Into 2 GB Parts:** unticked.

![Virtual hard disk (40 GB, dynamic)](../../screenshots/phase-02-domain-controller-vm/4.png)

---

## 2.5 Result: DC01 Created

**What this screenshot shows:**

After clicking **Finish**, the VirtualBox Manager lists **Dc01** (Powered Off). The details panel confirms the configuration:

| Section | Value |
| :--- | :--- |
| **General** | Name `Dc01`, Operating System **Windows Server 2019 (64-bit)** |
| **System** | Base Memory 2048 MB, Processors 2, Boot Order: Floppy, Optical, Hard Disk |
| **Acceleration** | Nested Paging, Hyper-V Paravirtualization |
| **Display** | Video Memory 128 MB, Graphics Controller VBoxSVGA |
| **Storage** | SATA Port 0: `Dc01.vdi` (Normal, 40.00 GB). SATA Port 1: Optical Drive with the Server 2019 ISO (5.26 GB) |
| **Audio** | Intel HD Audio |
| **Network** | Adapter 1: Intel PRO/1000 MT Desktop (NAT). **Changed to Internal Network `adlab` in Phase 1** |
| **USB** | xHCI controller |

![DC01 created and configured](../../screenshots/phase-02-domain-controller-vm/5.png)


---

[🏠 Back to README](../../README.md) · [← Phase 01: VirtualBox Network Setup](../phase-01-virtualbox-network/README.md) · [Phase 03: Install AD DS and Create the Domain →](../phase-03-install-ad-ds/README.md)