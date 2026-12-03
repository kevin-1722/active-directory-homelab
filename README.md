# Active Directory Homelab

## Overview

A hands-on Windows Server and Active Directory homelab built using Oracle VirtualBox. This project simulates a small business IT environment and demonstrates practical experience with Windows Server administration, identity management, networking, DNS, PowerShell, Group Policy, and Windows client management.

The environment consists of a Windows Server domain controller and a separate Windows client connected through a virtual network.

## Objectives

- Deploy and administer a Windows Server domain controller.
- Configure Active Directory Domain Services (AD DS).
- Create and manage domain users, organizational units, and security groups.
- Configure DNS and DHCP services.
- Join Windows client machines to an Active Directory domain.
- Implement Group Policy Objects (GPOs).
- Configure shared folders and access permissions.
- Use PowerShell to automate administrative tasks.
- Test configurations and troubleshoot common IT infrastructure issues.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Domain Controller | DC01 |
| Client Machine | CLIENT1 |
| Server Operating System | Windows Server 2022 |
| Domain | mydomain.local |
| NetBIOS Name | MYDOMAIN |
| Domain Controller IP | 192.168.10.10 |
| DNS Server | 192.168.10.10 |
| Internal Network | LabNet-Internal |
| Internet Adapter | NAT-Internet |
| Domain Users | 1,000 |

## Technologies

- Windows Server 2022
- Active Directory Domain Services
- DNS
- DHCP
- Group Policy
- PowerShell
- Oracle VirtualBox
- Windows Client Administration
- NTFS and Shared Folder Permissions

## Project Progress

### Completed
- Configured virtual machines and virtual networking.
- Configured the domain controller's network settings.
- Installed Active Directory Domain Services.
- Promoted the server to a domain controller.
- Created the `mydomain.local` domain.
- Configured DNS.
- Created a separate administrative account.
- Created 1,000 domain user accounts using PowerShell.
- Joined a Windows client to the domain.

### In Progress
- Organizing users and computers with Organizational Units.
- Creating and managing security groups.
- Implementing and testing Group Policy.
- Configuring shared folders and permissions.
- Developing administrative PowerShell scripts.
- Testing and troubleshooting the environment.

## Repository Structure

- `docs/` - Infrastructure setup, configuration, and troubleshooting documentation.
- `powershell/` - PowerShell scripts used for administration and automation.
- `screenshots/` - Screenshots documenting configurations and successful tests.

## Learning Outcomes

This project provides hands-on experience with Windows Server administration, Active Directory, centralized identity management, network services, user administration, access control, PowerShell automation, and IT troubleshooting.

Detailed documentation and testing evidence are maintained throughout the repository.
