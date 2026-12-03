# active-directory-homelab
# Active Directory Homelab

## Overview

This project is a hands-on IT infrastructure homelab built using virtual machines and Windows Server. The goal is to simulate a small business IT environment and gain practical experience with Windows Server administration, Active Directory, DNS, DHCP, Group Policy, networking, and PowerShell automation.

The environment is designed to include a Windows Server domain controller and Windows client machines connected through an isolated virtual network.

## Project Objectives

- Deploy and configure a Windows Server domain controller.
- Install and configure Active Directory Domain Services (AD DS).
- Create and manage an Active Directory domain.
- Configure DNS and DHCP services.
- Join Windows client machines to the domain.
- Create and manage domain users, groups, and organizational units.
- Implement Group Policy Objects (GPOs).
- Configure network shares and access permissions.
- Develop PowerShell scripts for administrative tasks.
- Troubleshoot common Windows Server and Active Directory issues.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Active Directory Domain | mydomain.local |
| NetBIOS Name | MYDOMAIN |
| Domain Controller IP | 192.168.10.10 |
| DNS Server | 192.168.10.10 |
| Internal Virtual Network | LabNet-Internal |
| Internet Network | NAT-Internet |
| Planned Client Machine | CLIENT01 |
| Planned Client IP | 192.168.10.20 |

## Technologies

- Windows Server
- Active Directory Domain Services (AD DS)
- DNS
- DHCP
- Group Policy
- PowerShell
- Windows Client Administration
- Virtual Machine Networking

## Project Progress

### Completed
- Established the virtual machine lab environment.
- Configured the domain controller's internal network.
- Installed Active Directory Domain Services.
- Created the `mydomain.local` Active Directory domain.
- Configured DNS and verified the presence of the domain DNS zones.

### In Progress
- DNS record verification.
- Completing and testing network services.
- Building out the Windows client environment.

### Planned
- Configure DHCP.
- Join a Windows client to the domain.
- Create organizational units, users, and security groups.
- Implement Group Policy.
- Configure shared folders and permissions.
- Develop PowerShell automation scripts.
- Test domain authentication and troubleshoot common issues.

## Documentation

Detailed setup procedures, configurations, testing results, and troubleshooting notes are maintained in the `docs/` directory.

PowerShell scripts are maintained in the `powershell/` directory, with supporting screenshots in the `screenshots/` directory.

## Purpose

This project demonstrates practical experience with Windows Server infrastructure, enterprise identity management, network services, system administration, and IT troubleshooting.
