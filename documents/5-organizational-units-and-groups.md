# 05 - Organizational Units and Security Groups

## Overview

In this phase I organized domain users and computers into Organizational Units (OUs) and created department-specific security groups. The goal was a structured environment where employees are separated by department and permissions are managed through group membership instead of being assigned to individual users.

All of this was done in Active Directory Users and Computers (ADUC) on DC01.

## 1. Created Organizational Units

I created the following OUs in the `mydomain.local` domain:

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
| Workstations | Location for domain-joined computer accounts |
| Security Groups | Stores department-specific security groups |

Keeping users, computers, and groups in separate OUs makes each easy to find and, importantly, lets me link Group Policy to exactly the objects I want. Later phases rely on this: the Workstations OU receives the workstation security GPO, and the Departments OU receives the drive mapping and folder redirection GPOs.

## 2. Organized Domain User Accounts

The provisioning script from [doc 04](4-user-creation-domain-join.md) placed every account in the `_USERS` OU. I used ADUC to move selected users from there into the IT, HR, Finance, and Sales OUs, so employees are grouped by department.

## 3. Created Global Security Groups

I created four Global Security Groups in the Security Groups OU:

| Security Group | Department |
|---|---|
| GG_IT | IT |
| GG_HR | Human Resources |
| GG_Finance | Finance |
| GG_Sales | Sales |

Settings used:

- Group type: Security
- Group scope: Global

Global Security Groups collect users from the domain so the group can be given permissions to resources. Granting access to `GG_HR` once is simpler and less error-prone than granting it to every HR user separately, and when someone changes departments I only change their group membership.

## 4. Assigned Users to Security Groups

I added three users from each department to the matching group: IT users to `GG_IT`, HR users to `GG_HR`, Finance users to `GG_Finance`, and Sales users to `GG_Sales`.

I verified membership in the Members tab of each group's Properties window and with PowerShell:

```powershell
Get-ADGroupMember -Identity "GG_IT"
Get-ADGroupMember -Identity "GG_HR"
Get-ADGroupMember -Identity "GG_Finance"
Get-ADGroupMember -Identity "GG_Sales"
```

## 5. What I Took Away

- **OUs:** A logical structure for users, groups, and computers, and the targets that Group Policy links to.
- **ADUC:** Microsoft's graphical console for managing domain objects.
- **Global Security Groups:** Group users once, then assign permissions to the group.
- **Group membership:** Adding and removing users from groups is how access is granted and revoked.
- **Centralized administration:** Permissions are managed on the domain controller, not workstation by workstation.

## Result

I built a departmental OU structure and four Global Security Groups, moved selected users into their OUs, and assigned them to the matching groups. This became the foundation for the next phases, where the groups control file share access and Group Policy targeting.

## Screenshots

- [Active Directory Organizational Unit Structure](../screenshot/07-ou-structure.png) – The OU tree in ADUC.
- [Departmental Security Groups](../screenshot/08-security-groups.png) – The four GG_ groups in the Security Groups OU.
- [IT Security Group Membership](../screenshot/09-gg-it-membership.png) – Members of `GG_IT`.
