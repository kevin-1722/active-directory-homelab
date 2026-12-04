# Active Directory & Windows Server Homelab

A virtualized Windows Server 2022 Active Directory environment built with Oracle VirtualBox to practice enterprise IT administration, centralized user management, Group Policy, network security, and file-sharing permissions.

## Project Overview

This project simulates a small business IT environment with a Windows Server domain controller and a domain-joined Windows 11 client. It demonstrates how IT administrators can centrally manage users, computers, security policies, and shared network resources through Active Directory.

The lab includes approximately 1,000 automatically provisioned domain user accounts and four department-based environments: IT, HR, Finance, and Sales.

## Technologies Used

- **Virtualization:** Oracle VirtualBox
- **Server OS:** Windows Server 2022
- **Client OS:** Windows 11
- **Directory Services:** Active Directory Domain Services (AD DS)
- **Networking:** TCP/IP, DNS, NAT, Internal Networking
- **Administration:** PowerShell, Active Directory Users and Computers
- **Management:** Group Policy Management, SMB File Sharing, NTFS Permissions

## Lab Architecture

| Component | Configuration |
|---|---|
| Domain Controller | DC01 – Windows Server 2022 |
| Client | Windows 11 domain-joined workstation |
| Domain | `mydomain.local` |
| NetBIOS Name | `MYDOMAIN` |
| Domain Controller IP | `192.168.10.10` |
| DNS Server | `192.168.10.10` |
| Virtual Network | NAT + Internal Network |
| Domain Users | Approximately 1,000 |

## Key Implementations

**Active Directory & User Administration**
- Installed and configured Active Directory Domain Services and DNS.
- Created the `mydomain.local` domain and promoted DC01 to a domain controller.
- Used PowerShell to automate the creation of approximately 1,000 domain user accounts.
- Organized users into departmental Organizational Units (OUs).
- Created four Global Security Groups: `GG_IT`, `GG_HR`, `GG_Finance`, and `GG_Sales`.

**Group Policy Management**

Implemented four Group Policy Objects:

1. **Domain Password and Account Policies** – Configured password requirements and account lockout settings.
2. **Workstation Security Baseline** – Configured Windows Firewall, Microsoft Defender, inactivity locking, and removable storage restrictions.
3. **Department Drive Mapping** – Automatically mapped department network drives using security group-based Item-Level Targeting.
4. **Folder Redirection** – Centralized user Documents folders on the domain controller.

**File Sharing & Access Control**
- Created department-specific SMB network shares.
- Configured share and NTFS permissions using Active Directory security groups.
- Tested authorized and unauthorized access between departments.
- Verified centralized document storage through Folder Redirection.

**Troubleshooting**
- Resolved department drive mapping issues by correcting security group selection in Group Policy Item-Level Targeting.
- Investigated an administrator Access Denied issue using `whoami /groups` and identified UAC-related deny-only group memberships.

## Screenshots

Selected screenshots from the completed lab:

### Active Directory Environment

![VirtualBox Lab Environment](screenshot/01-virtualbox-lab.png)

### Organizational Units and Security Groups

![Active Directory OU Structure](screenshot/07-ou-structure.png)

### Group Policy Configuration

![Workstation Security Baseline](screenshot/16-workstation-security-baseline.png)

### Folder Redirection

![Folder Redirection Verification](screenshot/27-folder-redirection-test.png)

## Documentation

Detailed implementation steps, configurations, verification commands, and screenshots are available in the following guides:

| Document | Description |
|---|---|
| [01 - Lab Overview](documents/1-lab-overview.md) | Project purpose, architecture, and domain information |
| [02 - Virtual Machine and Network Setup](documents/2-network-setup.md) | VirtualBox configuration and network setup |
| [03 - Active Directory and DNS Setup](documents/3-active-directory-setup.md) | Domain controller deployment and DNS |
| [04 - User Creation and Domain Join](documents/4-user-creation-domain-join.md) | PowerShell user provisioning and domain joining |
| [05 - Organizational Units and Security Groups](documents/5-organizational-units-and-groups.md) | OU structure and department security groups |
| [06 - Group Policy Management](documents/6-group-policy.md) | Four GPO implementations and verification |
| [07 - File Sharing and Permissions](documents/7-file-sharing-permissions.md) | SMB shares, NTFS permissions, and access testing |
| [08 - Troubleshooting](documents/8-troubleshooting.md) | Troubleshooting scenarios and resolutions |

## Skills Demonstrated

- Windows Server 2022 administration
- Active Directory user and computer management
- PowerShell scripting and automation
- DNS and TCP/IP fundamentals
- Organizational Units and security group management
- Group Policy configuration and troubleshooting
- SMB file sharing and NTFS permissions
- Windows client domain joining and administration
- Technical troubleshooting and documentation

---

*The initial lab setup was based on a Josh Madakor Active Directory homelab tutorial. Additional configurations, testing, troubleshooting, and documentation were completed as part of this project.*
