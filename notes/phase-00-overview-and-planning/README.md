# Phase 1 - VirtualBox Network Setup

[🏠 Back to README](../../README.md) · [← Phase 00: Overview and Planning](../phase-00-overview-and-planning/README.md) · [Phase 02: Domain Controller VM →](../phase-02-domain-controller-vm/README.md)

---

## 1.0 Goal of This Phase

Before installing anything inside the virtual machines, I set up **how they will be connected**. All lab VMs must live on one private virtual network so they can talk to each other, but not to my real home network.

| Item | Value |
| :--- | :--- |
| **VM configured** | `Dc01` (Windows Server 2019, 64-bit) |
| **Adapter 1** | **Internal Network**, name `adlab` (the lab network) |
| **Adapter 2** | **NAT** (temporary internet access) |
| **Lab network plan** | `192.168.10.0/24` (set later inside Windows) |

> 📘 **New to these terms?** Read [THEORY.md, Part A6: VirtualBox Network Modes](../../THEORY.md#a6-virtualbox-network-modes) first.

### Why an Internal Network?

| Reason | Explanation |
| :--- | :--- |
| **Safety** | The Domain Controller must not hand out DHCP or DNS to my home network by accident |
| **Isolation** | Anything I test in the lab can never reach real devices |
| **Realism** | The VMs talk to each other just like a small company LAN |
| **No setup needed** | VirtualBox creates an Internal Network automatically the first time a name is typed in |

---

## 1.1 Check the Virtual Machine Settings

**What this screenshot shows:**

* I opened **Dc01, Settings** in VirtualBox using **Expert** mode.
* **General tab, Identity:**
  * VM Name: `Dc01`
  * OS: **Microsoft Windows**
  * OS Version: **Windows Server 2019 (64-bit)**
* **System tab, Motherboard:**
  * Base Memory: **2048 MB** (the slider range is 4 MB to 8192 MB, which matches my 8 GB host)
  * Boot Device Order: Floppy, **Optical**, Hard Disk. Optical is selected so the VM boots from the Windows Server ISO first.
* In the background, the details panel shows the attached ISO (`..._SERVER_EVAL_x64FRE_en-us.iso`, 5.26 GB) and the **USB controller: xHCI**.
* The VM list on the left also shows another VM (`centos os`, Powered Off) that is not part of this lab.

**📸 Screenshot 1: DC01 general and system settings**

![DC01 general and system settings](../../screenshots/phase-01-virtualbox-network/1.png)

---

## 1.2 The Default Network Setting (NAT)

**What this screenshot shows:**

* **Settings, Network, Adapter 1** before I changed anything.
* **Enable Network Adapter:** ticked.
* **Attached to: NAT.** This is the VirtualBox default.
* The **Name** and **Promiscuous Mode** fields are greyed out, because NAT does not use them.
* **Adapter Type:** Intel PRO/1000 MT Desktop (82540EM).
* **MAC address:** `08:00:27:12:5D:A3`.
* **Virtual Cable Connected:** ticked.
* A **Port Forwarding** button is visible. It only appears in NAT mode.

**Why this is not enough for a domain lab:** in NAT mode the VM can reach the internet, but it **cannot see other VMs**. Servers and clients must see each other, so I changed Adapter 1.

**📸 Screenshot 2: Adapter 1 before the change (NAT)**

![Adapter 1 before the change (NAT)](../../screenshots/phase-01-virtualbox-network/2.png)

> ⚠️ **Mistake I made first:** I also tried **NAT Network**. That mode needs a network to be created beforehand under *Tools, Network*. The **Name** field said *Not selected*, VirtualBox showed **"Invalid settings detected"**, and the **OK** button was greyed out. Choosing **Internal Network** avoids this, because it needs no pre-creation.

---

## 1.3 Choose Internal Network

**What this screenshot shows:**

* The **Attached to** dropdown on the Adapter 1 tab, opened.
* The available modes are: NAT, Bridged Adapter, **Internal Network** (highlighted), Host-only Adapter, Generic Driver, NAT Network, Cloud Network [EXPERIMENTAL], and Not attached.
* The box at the top already shows **Internal Network** as the selected mode.
* At the bottom of the window, **"Invalid settings detected"** is shown and **OK** is greyed out. This is normal at this moment, because the network **Name** is still empty. It disappears in the next step.

**What I did:** opened the dropdown and selected **Internal Network**.

**📸 Screenshot 3: Choosing Internal Network from the dropdown**

![Choosing Internal Network from the dropdown](../../screenshots/phase-01-virtualbox-network/3.png)

---

## 1.4 Name the Network `adlab`

**What this screenshot shows:**

* **Attached to:** Internal Network.
* **Name:** `adlab`, typed into the editable Name box (the text cursor is still in the box).
* **Adapter Type:** Intel PRO/1000 MT Desktop (82540EM).
* **Promiscuous Mode:** Deny.
* **MAC address:** `08:00:27:12:5D:A3` (the same Adapter 1 card as before).
* **Virtual Cable Connected:** ticked.
* The **"Invalid settings detected"** warning is gone, and **OK** is clickable again.

**What I did:**
1. Clicked the **Name** box.
2. Cleared the default `intnet`.
3. Typed **`adlab`**.

**📸 Screenshot 4: Typing the network name `adlab`**

![Typing the network name adlab](../../screenshots/phase-01-virtualbox-network/4.png)

> 🔑 **Important rule:** every lab VM (DC01, CLIENT01, KALI01) must use the **exact same name**, `adlab`, with the same spelling and capitalization. A different spelling creates a *different* network and the VMs will not see each other.

---

## 1.5 Confirm Adapter 1 Before Clicking OK

**What this screenshot shows:**

* The same Adapter 1 tab after pressing **Tab**, so the typed name is accepted.
* **Attached to:** Internal Network. **Name:** `adlab`.
* The settings are exactly as planned, so I could safely click **OK**.

| Adapter 1 setting | Final value |
| :--- | :--- |
| Enable Network Adapter | Ticked |
| Attached to | **Internal Network** |
| Name | **`adlab`** |
| Adapter Type | Intel PRO/1000 MT Desktop (82540EM) |
| Promiscuous Mode | Deny |
| Virtual Cable Connected | Ticked |

**📸 Screenshot 5: Final Adapter 1 configuration**

![Final Adapter 1 configuration](../../screenshots/phase-01-virtualbox-network/5.png)

---

## 1.6 Adapter 2: NAT for Temporary Internet

**What this screenshot shows:**

* The **Adapter 2** tab.
* **Enable Network Adapter:** ticked.
* **Attached to: NAT.**
* **MAC address:** `08:00:27:43:D9:E4` (different from Adapter 1, so Windows will see two separate cards).
* The **Port Forwarding** button appears again, because the mode is NAT.

**Purpose:** Adapter 2 gives the server internet access for things like Windows Update. All lab traffic stays on Adapter 1.

**📸 Screenshot 6: Adapter 2 set to NAT**

![Adapter 2 set to NAT](../../screenshots/phase-01-virtualbox-network/6.png)

> ⚠️ **Two things to remember about Adapter 2**
> 1. **Windows will show two network cards** (usually *Ethernet* and *Ethernet 2*). In Phase 2 the static IP `192.168.10.10` must go on the card that matches **Adapter 1's MAC address** (`...5D:A3`), not the NAT one.
> 2. **Turn Adapter 2 off before Phase 3.** A Domain Controller with an extra NAT card (`10.0.2.x`) registers a second, wrong address in DNS, which causes confusing logon and DNS problems. Untick **Enable Network Adapter** on the Adapter 2 tab when the updates are finished.

---

## 1.7 Verify

After clicking **OK**, the **Network** section in the VM's details panel should list:

* Adapter 1: **Internal Network, 'adlab'**
* Adapter 2: **NAT**

Real connectivity is tested later, once Windows is installed and the IP is set (Phase 2).

### Final Configuration Summary

| Adapter | Mode | Name | MAC address | Used for |
| :--- | :--- | :--- | :--- | :--- |
| Adapter 1 | Internal Network | `adlab` | `08:00:27:12:5D:A3` | Lab network (DC, clients, Kali) |
| Adapter 2 | NAT | none | `08:00:27:43:D9:E4` | Temporary internet access, switched off before Phase 3 |

---

## 1.8 What I Learned

* An **Internal Network** is created simply by typing a name. No separate creation step.
* **NAT** gives a VM internet but isolates it from other VMs. **Internal Network** connects VMs to each other but gives no internet. A **NAT Network** is shared but has to be created first.
* The same network **name** on every VM is what puts them in the same lab network.
* A VM with two network cards needs care: always check which card is which, using the MAC address.

---

[🏠 Back to README](../../README.md) · [← Phase 00: Overview and Planning](../phase-00-overview-and-planning/README.md) · [Phase 02: Domain Controller VM →](../phase-02-domain-controller-vm/README.md)