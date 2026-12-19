# SonicWall NSv — Installation & Setup Guide

> *Note: IP addresses in this guide use lab addressing for transparency. The topology and configurations shown are real.*

## The VM layer

I chose **Windows 11 + Hyper-V** as my host because it's what I already had — no extra software, no Proxmox, no ESXi license needed. The NSv runs as a VM with three virtual network adapters, and Windows Server 2022 (AD) and AlmaLinux sit on separate internal segments behind it.

![Lab topology](../docs/images/topology.svg)

| NSv interface | Zone | Hyper-V switch | Addressing | Connected to |
| :--- | :--- | :--- | :--- | :--- |
| **X0** | LAN | `Internal - LAN X0` | `172.16.100.1/24` | Windows Server 2022 (AD) |
| **X1** | WAN | `External - WAN X1` | DHCP from my home router (private IP) | Home network, through the host's physical NIC |
| **X2** | Custom LAN | `Internal_Server` | `172.16.200.1/24` | AlmaLinux |

The WAN switch is an **external** virtual switch bridged to the host's physical adapter. X1 therefore gets a private address from my home router, exactly like my physical PC does, and the lab sits behind my router's NAT. The AD and Alma servers have no direct path out: they reach the internet through the NSv.

NSv VM sizing in my lab: **2 vCPU, 4 GB RAM**, one SCSI virtual disk.

## The struggle to deploy NSv

I'll be honest: getting NSv running was harder than the actual configuration. Here's the journey:

### Attempt 1 — VMware Workstation Pro

First I tried the obvious path: download the latest NSv OVA, import into Workstation Pro. **Failed immediately** with:

> `Couldn't load the image`

Turns out the latest NSv images ship with certificates that Workstation Pro rejects during OVA import. I searched multiple forums and repos — several people had the same issue. The consensus: the OVA *format* is broken on older VMware versions, not the VM itself.

### Attempt 2 — Hyper-V (raw)

Switched to Hyper-V. There is no direct import for NSv there: I had to create the virtual machine myself and then attach the NSv disk to it. **Failed again.** This time, the issue wasn't the image or certificates — I just hadn't configured the Hyper-V environment correctly. The VM would fail to boot.

### Attempt 3 — Hyper-V (VM built by hand + Hyper-V image)

After more digging, I found the real fix. I downloaded the **Hyper-V image that SonicWall provides for NSv** (not the OVA) and prepared the VM correctly:

1. **Create the VM manually** with the settings below first, then attach the NSv disk image to it as the boot disk. There is no import wizard for this.
2. **Generation 2 VM (UEFI).** The firmware boots `\EFI\BOOT\bootx64.efi` from the NSv disk.

   ![Hyper-V firmware settings of the NSv VM](../docs/images/nsv-hyperv-firmware.png)

3. **Secure Boot disabled** — the NSv bootloader is not signed for Hyper-V's Secure Boot chain.

   ![Hyper-V security settings of the NSv VM](../docs/images/nsv-hyperv-security.png)

4. **Three network adapters** in this order: `Internal - LAN X0`, `External - WAN X1`, `Internal_Server`.

MAC address spoofing is **Off** on all three adapters in my lab and the NSv works fine, so it is not needed in this setup:

```powershell
Get-VMNetworkAdapter -VMName "NSv XS - Gen 8" | Select Name, MacAddressSpoofing
```

Once I had these steps right, the latest NSv version booted cleanly and I could access the SonicOS web interface.

## What I learned

- **NSv is finicky about its deployment path**, more than about configuration. Use the image built for your hypervisor (the Hyper-V package for Hyper-V) and build the VM with the right settings before attaching it.
- The OVA isn't "broken": on some versions its certificate doesn't match what VMware Workstation Pro expects during import.
- Hyper-V works, but it's **not plug-and-play** like VMware usually is.
- The actual firewall setup (interfaces, zones, policies) was straightforward once I had the VM running.

---

*Next: [Synchronize SonicWall Licenses](../02_Synchronize_Licenses/README.md)*
