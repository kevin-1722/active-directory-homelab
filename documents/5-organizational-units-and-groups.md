# 5. Organizational Units & Security Groups

## Overview

In this phase of my Active Directory homelab, I organized domain users and computers using Organizational Units (OUs) and created department-specific security groups to simplify account management and access control.

The goal was to build a structured Active Directory environment that separates employees by department and allows permissions to be managed through security group membership rather than assigning access to individual users.

All configuration was performed using the Active Directory Users and Computers (ADUC) management console on DC01.

## 1. Created Organizational Units

Created the following Organizational Units within the `mydomain.local` domain:

```text
mydomain.local
│
├── Departments
│   ├── IT
│   ├── HR
│   ├── Finance
│   └── Sales
│
├── Workstations
│
└── Security Groups
```

### OU Purpose

| Organizational Unit | Purpose |
|---|---|
| Departments | Parent OU used to organize departmental user accounts |
| IT | Stores IT department user accounts |
| HR | Stores Human Resources user accounts |
| Finance | Stores Finance department user accounts |
| Sales | Stores Sales department user accounts |
| Workstations | Intended location for domain-joined computer accounts |
| Security Groups | Stores department-specific security groups |

The departmental OUs provide a structured way to organize user accounts and make it easier to manage users by department.

The Workstations OU provides a dedicated location for computer accounts, while the Security Groups OU keeps group objects organized separately from user accounts.

## 2. Organized Domain User Accounts

Used Active Directory Users and Computers to move existing domain user accounts into their corresponding departmental OUs.

Moved selected users into the IT, HR, Finance, and Sales OUs.

This allowed me to organize employees according to their department instead of keeping all user accounts in the default Users container.

## 3. Created Global Security Groups

Created four Global Security Groups inside the Security Groups OU:

| Security Group | Department |
|---|---|
| GG_IT | IT |
| GG_HR | Human Resources |
| GG_Finance | Finance |
| GG_Sales | Sales |

These groups were created with the following settings:

- Group type: Security
- Group scope: Global

Global Security Groups allow users from the domain to be organized into groups that can receive permissions to resources.

## 4. Assigned Users to Security Groups

Added three departmental users to each corresponding Global Security Group.

For example:

- IT employees were added to `GG_IT`.
- HR employees were added to `GG_HR`.
- Finance employees were added to `GG_Finance`.
- Sales employees were added to `GG_Sales`.

Verified group membership using the Members tab in each group's Properties window.

Also used PowerShell to verify membership:

```powershell
Get-ADGroupMember -Identity "GG_IT"
Get-ADGroupMember -Identity "GG_HR"
Get-ADGroupMember -Identity "GG_Finance"
Get-ADGroupMember -Identity "GG_Sales"
```

This confirmed that the correct users were assigned to their respective departmental groups.

## 5. Concepts & Skills Learned

Through this phase, I gained practical experience with:

- **Organizational Units (OUs):** Creating a logical structure for organizing domain users, groups, and computers.
- **Active Directory Users and Computers (ADUC):** Managing domain objects through Microsoft's graphical management console.
- **Global Security Groups:** Grouping users together to simplify permission management.
- **Group Membership:** Adding and removing users from security groups to control resource access.
- **Group Scope:** Understanding how Global groups can organize users from the same domain for assigning permissions.
- **Centralized Administration:** Managing users and groups from the domain controller rather than configuring permissions individually on each workstation.
- **Active Directory Structure:** Understanding how OUs can help organize objects and provide a structure for applying Group Policy.

## Result

Successfully created a departmental OU structure and four Global Security Groups for IT, HR, Finance, and Sales.

Organized selected domain user accounts into their respective departmental OUs and assigned users to the matching security groups.

This structure provided the foundation for the next phase of the project, where these security groups were used to configure departmental file-sharing permissions and restrict access to shared resources.

## Screenshots

- [Active Directory Organizational Unit Structure](../screenshot/07-ou-structure.png)
- [Departmental Security Groups](../screenshot/08-security-groups.png)
- [IT Security Group Membership](../screenshot/09-gg-it-membership.png)
