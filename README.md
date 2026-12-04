# Active Directory & Windows Server Homelab

A virtualized Windows Server 2022 Active Directory environment I built in Oracle VirtualBox to practice the day-to-day work of a small-business IT environment: managing users and computers centrally, enforcing security with Group Policy, and controlling who can reach which files.

## Why I Built This

I wanted hands-on experience with the tools IT teams actually use, not just a description of them. Building the environment myself meant I had to make configuration decisions, test whether they worked, and fix what broke. Two of those problems (department drives that wouldn't map, and an administrator getting "Access Denied") are written up in [Troubleshooting](documents/8-troubleshooting.md) with the steps I used to diagnose them.

## Project Overview

The lab simulates a small business with a Windows Server domain controller and a domain-joined Windows 11 client. It includes approximately 1,000 automatically provisioned domain user accounts and four department-based environments: IT, HR, Finance, and Sales.

## What I Built on Top of the Tutorial

The base lab (VirtualBox setup, domain controller, DNS, bulk user creation, and domain join) follows Josh Madakor's Active Directory homelab tutorial. Everything below was configured, tested, and documented by me beyond that starting point:

- A departmental OU structure and four Global Security Groups
- Four Group Policy Objects (password and lockout policy, workstation security baseline, department drive mapping, folder redirection)
- Department file shares with share and NTFS permissions, tested for both allowed and denied access
- Troubleshooting of real issues, with root cause and verification
- All of the documentation and screenshots in this repository

## Technologies Used

- **Virtualization:** Oracle VirtualBox
- **Server OS:** Windows Server 2022
- **Client OS:** Windows 11
- **Directory Services:** Active Directory Domain Services (AD DS)
- **Networking:** TCP/IP, DNS, DHCP, RRAS/NAT, Internal Networking
- **Administration:** PowerShell, Active Directory Users and Computers
- **Management:** Group Policy Management, SMB File Sharing, NTFS Permissions

## Lab Architecture

| Component | Configuration |
|---|---|
| Domain Controller | DC01 – Windows Server 2022 |
| Client | COMPUTER1 – Windows 11 domain-joined workstation |
| Domain | `mydomain.local` |
| NetBIOS Name | `MYDOMAIN` |
| Domain Controller IP | `192.168.10.10` |
| DNS Server | `192.168.10.10` |
| DHCP | Scope on DC01 for `192.168.10.0`, address pool `192.168.10.100` to `192.168.10.200` |
| Routing | RRAS with NAT on DC01 (public interface: NAT-Internet); COMPUTER1 gateway: `192.168.10.10` |
| Virtual Network | NAT + Internal Network (`LabNet-Internal`) |
| Domain Users | Approximately 1,000 |

```text
Host PC (Oracle VirtualBox)
│
├── DC01  (Windows Server 2022, domain controller + DNS + DHCP + RRAS/NAT)
│     ├── LabNet-Internal adapter  192.168.10.10 (static)
│     └── NAT-Internet adapter     internet access
│
└── COMPUTER1  (Windows 11, domain-joined)
      └── LabNet-Internal adapter  talks to DC01
```

## Key Implementations

**Active Directory & User Administration**
- Installed Active Directory Domain Services and DNS, created the `mydomain.local` domain, and promoted DC01 to a domain controller.
- Configured DHCP and Routing and Remote Access (NAT) on DC01 so COMPUTER1 receives its IP address and default gateway automatically.
- Used PowerShell to automate the creation of approximately 1,000 domain user accounts.
- Organized users into departmental Organizational Units (OUs).
- Created four Global Security Groups: `GG_IT`, `GG_HR`, `GG_Finance`, and `GG_Sales`.

**Group Policy Management**

I implemented four Group Policy Objects:

1. **Domain Password and Account Policies** – Password requirements and account lockout settings.
2. **Workstation Security Baseline** – Windows Firewall, Microsoft Defender, inactivity locking, and removable storage restrictions.
3. **Department Drive Mapping** – Department network drives mapped automatically using security group-based Item-Level Targeting.
4. **Folder Redirection** – User Documents folders centralized on the domain controller.

**File Sharing & Access Control**
- Created department-specific SMB network shares.
- Configured share and NTFS permissions using Active Directory security groups.
- Tested authorized and unauthorized access between departments.
- Verified centralized document storage through Folder Redirection.

**Troubleshooting**
- Fixed department drive mappings that weren't appearing by correcting how the security groups were selected in Group Policy Item-Level Targeting.
- Diagnosed an administrator "Access Denied" error with `whoami /groups` and traced it to UAC deny-only group memberships in a non-elevated session.

## Screenshots

Selected screenshots from the completed lab (all 29 are in the [`screenshot`](screenshot/) folder and referenced in the guides):

### Active Directory Environment

![VirtualBox Lab Environment](screenshot/01-virtualbox-lab.png)

*The lab's virtual machines running in VirtualBox.*

### Organizational Units and Security Groups

![Active Directory OU Structure](screenshot/07-ou-structure.png)

*The departmental OU structure in Active Directory Users and Computers.*

### Group Policy Configuration

![Workstation Security Baseline](screenshot/16-workstation-security-baseline.png)

*The Workstation Security Baseline GPO settings.*

### Folder Redirection

![Folder Redirection Verification](screenshot/27-folder-redirection-test.png)

*The client-side test confirming Documents is redirected to the network share.*

## Documentation

Each guide covers what I configured, why, how I verified it, and what I learned, with screenshots.

| Document | Description |
|---|---|
| [01 - Lab Overview](documents/1-lab-overview.md) | Project purpose, architecture, and domain information |
| [02 - Virtual Machine and Network Setup](documents/2-network-setup.md) | VirtualBox configuration, network setup, DHCP, and NAT routing |
| [03 - Active Directory and DNS Setup](documents/3-active-directory-setup.md) | Domain controller deployment and DNS |
| [04 - User Creation and Domain Join](documents/4-user-creation-domain-join.md) | PowerShell user provisioning and domain joining |
| [05 - Organizational Units and Security Groups](documents/5-organizational-units-and-groups.md) | OU structure and department security groups |
| [06 - Group Policy Management](documents/6-group-policy.md) | Four GPO implementations and verification |
| [07 - File Sharing and Permissions](documents/7-file-sharing-permissions.md) | SMB shares, NTFS permissions, and access testing |
| [08 - Troubleshooting](documents/8-troubleshooting.md) | Troubleshooting scenarios and resolutions |

## Skills Demonstrated

Each skill links to the guide where the work is documented.

- Windows Server 2022 administration → [03](documents/3-active-directory-setup.md), [07](documents/7-file-sharing-permissions.md)
- Active Directory user and computer management → [04](documents/4-user-creation-domain-join.md), [05](documents/5-organizational-units-and-groups.md)
- PowerShell scripting and automation → [04](documents/4-user-creation-domain-join.md)
- DNS, DHCP, and TCP/IP fundamentals → [02](documents/2-network-setup.md), [03](documents/3-active-directory-setup.md)
- Organizational Units and security group management → [05](documents/5-organizational-units-and-groups.md)
- Group Policy configuration and troubleshooting → [06](documents/6-group-policy.md), [08](documents/8-troubleshooting.md)
- SMB file sharing and NTFS permissions → [07](documents/7-file-sharing-permissions.md)
- Windows client domain joining → [04](documents/4-user-creation-domain-join.md)
- Technical troubleshooting and documentation → [08](documents/8-troubleshooting.md)

---

*The initial lab setup was based on Josh Madakor's Active Directory homelab tutorial. Additional configurations, testing, troubleshooting, and documentation were completed by me as part of this project.*
