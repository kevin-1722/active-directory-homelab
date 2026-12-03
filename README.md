# Active Directory Homelab

## Overview

A hands-on Windows Server and Active Directory homelab built using Oracle VirtualBox. This project simulates a small business IT environment and demonstrates practical experience with Windows Server administration, identity management, networking, DNS, PowerShell, file sharing, and Windows client management.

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
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- DNS and DHCP
- Global Security Groups
- Organizational Units (OUs)
- Group Policy
- PowerShell
- Oracle VirtualBox
- Windows 11 Enterprise
- SMB Network Shares
- NTFS Permissions
- User Account Control (UAC)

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
- Created a departmental Organizational Unit structure for IT, HR, Finance, and Sales.
- Created a dedicated Workstations OU and Security Groups OU.
- Created four Global Security Groups: `GG_IT`, `GG_HR`, `GG_Finance`, and `GG_Sales`.
- Organized selected domain users into their respective departmental OUs.
- Assigned departmental users to their corresponding security groups.
- Created four departmental shared folders on DC01: IT, HR, Finance, and Sales.
- Configured NTFS permissions using department-specific security groups.
- Configured network shares using Advanced Sharing and SMB.
- Tested departmental access from the Windows 11 domain-joined client.
- Verified that authorized users could access their department's share while unauthorized users were denied access.
- Troubleshot administrative file access using PowerShell and UAC elevation.

### In Progress

- Implementing and testing Group Policy Objects (GPOs).
- Moving the Windows client computer account into the Workstations OU.
- Configuring centralized workstation policies.
- Developing additional administrative PowerShell scripts.
- Expanding user and computer administration scenarios.
- Continuing to test and troubleshoot the environment.

## Repository Structure

```text
active-directory-homelab/
│
├── docs/
│   ├── 1-lab-overview.md
│   ├── 2-network-setup.md
│   ├── 3-active-directory-setup.md
│   ├── 4-user-creation-domain-join.md
│   ├── 5-organizational-units-and-groups.md
│   ├── 6-group-policy.md
│   ├── 7-file-sharing-permissions.md
│   └── 8-troubleshooting.md
│
├── powershell/
│
├── screenshots/
│
└── README.md
```

## Learning Outcomes

Through this project, I have gained hands-on experience with:

- Deploying and configuring Windows Server 2022 in a virtualized environment.
- Installing and managing Active Directory Domain Services.
- Creating and managing domain users and administrative accounts.
- Organizing users and computers using Organizational Units.
- Creating Global Security Groups and managing group membership.
- Configuring DNS and domain-joined Windows clients.
- Managing NTFS and network share permissions.
- Implementing group-based access control using the principle of least privilege.
- Testing authorized and unauthorized access to departmental network shares.
- Using PowerShell to automate user creation and verify group membership.
- Troubleshooting Windows permissions and User Account Control.

Detailed configuration steps, testing results, PowerShell scripts, and screenshots are maintained throughout the repository.

## Future Improvements

- Implement Group Policy Objects for centralized user and workstation management.
- Configure password and account lockout policies.
- Deploy workstation restrictions through Group Policy.
- Explore additional PowerShell automation.
- Expand the lab with additional users, computers, and administrative scenarios.
