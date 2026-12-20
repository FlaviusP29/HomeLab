# HomeLab

My home lab: a **SonicWall NSv** firewall protecting a **Windows Server 2022** domain controller and an **AlmaLinux** server, all running on Hyper-V on a Windows 11 host. This repo documents how I built it, what broke along the way, and how I fixed it.

![Lab topology](docs/images/topology.svg)

The NSv WAN interface (X1) is bridged to my home network and gets a private IP from my router, like my physical PC. AD and Alma sit behind the NSv on separate segments and reach the internet through it.

## Lab at a glance

| Component | Role | Details |
| :--- | :--- | :--- |
| Windows 11 host | Hypervisor | Hyper-V |
| SonicWall NSv | Firewall | 2 vCPU, 4 GB RAM, Hyper-V Generation 2 |
| Windows Server 2022 | Active Directory | 6 vCPU, 8 GB RAM, LAN X0 (`172.16.100.0/24`) |
| AlmaLinux | Linux server | Custom LAN X2 (`172.16.200.0/24`) |

## Documentation

| # | Topic | Status |
| :-- | :--- | :--- |
| 01 | [NSv deployment on Hyper-V](01_NSv_Deployment/README.md) | ✅ Documented |
| 02 | [Synchronize SonicWall licenses](02_Synchronize_Licenses/README.md) | ✅ Documented |
| 03 | [Hardening the firewall](03_Hardening_Firewall/README.md) | ✅ Documented · 🚧 test evidence to add |
| 04 | [Windows Server 2022 / Active Directory](04_Windows_Server_2022/README.md) | 🚧 Configured, documentation in progress (DC promotion, OUs/users, GPOs) |
| 05 | [DPI-SSL and certificates](05_DPI_SSL_and_Certificates/README.md) | ✅ Documented · 🚧 certificate steps to detail |
| 06 | NAT and access rules on the NSv | 🚧 Configured, documentation in progress |
| 07 | AlmaLinux server | 🚧 Configured, documentation in progress |
| 08 | LDAP integration with Active Directory | 🚧 In progress (AD test account created) |

> *Note: IP addresses in this repo use lab addressing for transparency. The topology and configurations shown are real.*
