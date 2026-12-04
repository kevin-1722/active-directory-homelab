# 7. File Sharing & Permissions

## Overview

In this phase of my Active Directory homelab, I configured departmental network file shares on my Windows Server 2022 domain controller (DC01). The goal was to provide employees with access to their department's shared folders while preventing unauthorized access to other departments' files.

I used Active Directory security groups, NTFS permissions, and Windows Advanced Sharing to implement centralized access control.

## 1. Created Departmental Shared Folders

Created a `C:\Shares` directory on DC01 containing four departmental folders:

- `C:\Shares\IT`
- `C:\Shares\HR`
- `C:\Shares\Finance`
- `C:\Shares\Sales`

Each folder represents a department within the domain.

## 2. Configured NTFS Permissions

Configured folder permissions through:

**Folder Properties → Security → Advanced**

For each departmental folder, I:

- Disabled permission inheritance and converted inherited permissions into explicit permissions.
- Added the corresponding departmental Global Security Group.
- Assigned the group **Modify** permissions.
- Applied permissions to the folder, subfolders, and files.
- Removed unnecessary general Users permissions while preserving required system and administrative permissions.

The following security groups were used:

| Folder | Active Directory Security Group | Permission |
|---|---|---|
| IT | GG_IT | Modify |
| HR | GG_HR | Modify |
| Finance | GG_Finance | Modify |
| Sales | GG_Sales | Modify |

This allowed users to access and modify files within their own department's folder without automatically receiving access to other departmental folders.

## 3. Configured Network Sharing

Configured each departmental folder using:

**Folder Properties → Sharing → Advanced Sharing**

For each folder:

- Enabled Share this folder.
- Set the share name to match the department.
- Configured share permissions for Everyone.
- Allowed Read and Change permissions.
- Left Full Control unchecked.

The network shares were made accessible through paths such as:

- `\\DC01\IT`
- `\\DC01\HR`
- `\\DC01\Finance`
- `\\DC01\Sales`

Share permissions provided network-level access, while NTFS permissions enforced the department-specific restrictions.

## 4. Tested Departmental Access

Tested the network shares from the Windows 11 domain-joined client using different Active Directory user accounts.

| Test | Expected Result | Actual Result |
|---|---|---|
| IT user accessing IT share | Access allowed | Passed |
| IT user accessing HR share | Access denied | Passed |
| HR user accessing HR share | Access allowed | Passed |
| HR user accessing IT share | Access denied | Passed |

Also tested file creation by logging into Windows 11 with an IT domain account and creating a test text file inside `\\DC01\IT`.

Verified that the file appeared in the corresponding folder on DC01.

All access tests produced the expected results.

## 5. Troubleshooting

When attempting to open the test text file directly on DC01, I initially received an access denied message despite being logged in with a domain administrator account.

I investigated the account's security group membership using:

```powershell
whoami /groups
```

I discovered that the administrator groups were marked as **Group used for deny only** in the normal session because of User Account Control (UAC).

After opening PowerShell using **Run as administrator**, I confirmed that the administrator groups were enabled and successfully opened the test file.

This demonstrated the difference between a standard user session and an elevated administrator session.

## 6. Concepts & Skills Learned

Through this phase, I gained practical experience with:

- **NTFS Permissions:** Controlling access to files and folders based on users and security groups.
- **Share Permissions:** Configuring permissions for folders accessed over the network.
- **Global Security Groups:** Using Active Directory groups to manage access instead of assigning permissions to individual users.
- **Permission Inheritance:** Understanding how permissions are inherited from parent folders and how inheritance can be disabled.
- **Principle of Least Privilege:** Giving users only the access necessary to perform their job responsibilities.
- **SMB Network Shares:** Accessing shared folders across a network using UNC paths.
- **User Account Control (UAC):** Understanding why administrative accounts sometimes require elevation to perform administrative tasks.

## Result

Successfully implemented four departmental network shares with group-based access control. Verified that authorized department users could access their own shares while users from other departments were denied access.

This phase demonstrated practical experience with Windows Server file sharing, Active Directory security groups, NTFS permissions, network access control, and basic Windows security troubleshooting.

## Screenshots

- [Departmental Shared Folders on DC01](../screenshot/10-shares-folders.png)
- [IT Department NTFS Permissions](../screenshot/11-it-ntfs-permissions.png)
- [Authorized Network Share Access](../screenshot/12-access-testing-allowed.png)
- [Unauthorized Network Share Access](../screenshot/13-access-testing-denied.png)
