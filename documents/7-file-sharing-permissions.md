# 07 - File Sharing and Permissions

## Overview

In this phase I configured departmental network file shares on DC01. The goal was for each department to reach its own shared folder and be blocked from the other departments' files. I combined Active Directory security groups, NTFS permissions, and Windows Advanced Sharing to do it.

## 1. Created Departmental Shared Folders

I created a `C:\Shares` directory on DC01 with one folder per department:

- `C:\Shares\IT`
- `C:\Shares\HR`
- `C:\Shares\Finance`
- `C:\Shares\Sales`

## 2. Configured NTFS Permissions

Configured through **Folder Properties → Security → Advanced**. For each departmental folder I:

- Disabled inheritance and converted the inherited permissions into explicit permissions.
- Added the matching department Global Security Group.
- Gave that group **Modify** permission, applied to the folder, subfolders, and files.
- Removed the general Users permissions, keeping the required system and administrative entries.

| Folder | Active Directory Security Group | Permission |
|---|---|---|
| IT | GG_IT | Modify |
| HR | GG_HR | Modify |
| Finance | GG_Finance | Modify |
| Sales | GG_Sales | Modify |

Modify lets users create, edit, and delete files in their own department's folder, but not change permissions or take ownership, which keeps access to what the job needs (least privilege). Removing the general Users entry is what stops other departments from getting in.

## 3. Configured Network Sharing

Configured through **Folder Properties → Sharing → Advanced Sharing**. For each folder I:

- Enabled **Share this folder** and named the share after the department.
- Set share permissions for Everyone to Read and Change, with Full Control left unchecked.

The shares are reachable at:

- `\\DC01\IT`
- `\\DC01\HR`
- `\\DC01\Finance`
- `\\DC01\Sales`

When share and NTFS permissions both apply, the more restrictive one wins. So I left the share permissions broad and let the NTFS permissions, which are tied to the department groups, enforce the real restrictions. That keeps all the access decisions in one place.

## 4. Tested Departmental Access

I tested the shares from the Windows 11 client (COMPUTER1) using different domain accounts:

| Test | Expected Result | Actual Result |
|---|---|---|
| IT user accessing IT share | Access allowed | Passed |
| IT user accessing HR share | Access denied | Passed |
| HR user accessing HR share | Access allowed | Passed |
| HR user accessing IT share | Access denied | Passed |

I also signed in to COMPUTER1 with an IT domain account, created a test text file in `\\DC01\IT`, and confirmed the file appeared in the matching folder on DC01. All tests produced the expected results.

## 5. Troubleshooting

When I tried to open the test file directly on DC01, I got Access Denied even though I was signed in with a domain administrator account.

`whoami /groups` showed my administrator groups marked **Group used for deny only** in the normal session. That is User Account Control (UAC) at work. After opening PowerShell with **Run as administrator**, the groups were enabled and I could open the file.

The full write-up is in [doc 08](8-troubleshooting.md).

## 6. What I Took Away

- **NTFS permissions:** Control access to files and folders by user or group.
- **Share permissions:** Control access over the network, and combine with NTFS (the stricter one wins).
- **Global Security Groups:** Manage access through groups instead of individual users.
- **Permission inheritance:** How permissions flow from parent folders, and what changes when inheritance is disabled.
- **Least privilege:** Give only the access the job requires.
- **SMB shares and UNC paths:** How clients reach a shared folder over the network.
- **UAC:** Why an admin account sometimes needs an elevated session to use its admin rights.

## Result

I implemented four departmental shares with group-based access control and confirmed that each department could reach its own share while the others were denied. This phase also gave me practical experience with Windows file sharing, security groups, NTFS permissions, and basic permission troubleshooting.

## Screenshots

- [Departmental Shared Folders on DC01](../screenshot/10-shares-folders.png) – The four department folders under `C:\Shares`.
- [IT Department NTFS Permissions](../screenshot/11-it-ntfs-permissions.png) – The IT folder's security settings with `GG_IT` set to Modify.
- [Authorized Network Share Access](../screenshot/12-access-testing-allowed.png) – A user opening their own department's share.
- [Unauthorized Network Share Access](../screenshot/13-access-testing-denied.png) – A user denied access to another department's share.
