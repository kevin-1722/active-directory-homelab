# Group Policy Management (GPO)

## Overview

Implemented four Group Policy Objects in a Windows Server 2022 Active Directory environment to enforce domain password requirements, improve workstation security, automate department-specific network drive mappings, and centralize user document storage.

### Group Policy Objects

1. Domain Password and Account Policies
2. Workstation Security Baseline
3. Department Drive Mapping
4. Folder Redirection

---

## 1. Domain Password and Account Policies

**GPO Name:** `GPO - Domain Password and Account Policies`  
**Linked To:** `mydomain.local`

### Objective

Establish domain-wide password requirements and account lockout settings to improve account security.

### Password Policy

| Setting | Configuration |
|---|---|
| Enforce password history | 10 passwords |
| Maximum password age | 90 days |
| Minimum password age | 1 day |
| Minimum password length | 8 characters |
| Password complexity | Enabled |
| Store passwords using reversible encryption | Disabled |

### Account Lockout Policy

| Setting | Configuration |
|---|---|
| Account lockout threshold | 5 invalid attempts |
| Account lockout duration | 20 minutes |
| Reset account lockout counter after | 20 minutes |

### Verification

- Applied the policy using `gpupdate /force`.
- Used `gpresult /r /scope computer` to verify the GPO was applied.

### Screenshots

- [Password Policy](../screenshot/14-password-policy.png)
- [Account Lockout Policy](../screenshot/15-account-lockout-policy.png)

---

## 2. Workstation Security Baseline

**GPO Name:** `GPO - Workstation Security Baseline`  
**Linked To:** `Workstations` OU

### Objective

Apply security settings to domain-joined Windows workstations to improve endpoint protection and restrict unauthorized activity.

### Configured Settings

| Setting | Configuration |
|---|---|
| Interactive logon: Machine inactivity limit | 900 seconds |
| Windows Defender Firewall – Domain Profile | Enabled |
| Windows Defender Firewall – Private Profile | Enabled |
| Windows Defender Firewall – Public Profile | Enabled |
| Turn off Microsoft Defender Antivirus | Disabled |
| Turn off real-time protection | Disabled |
| Removable Disks: Deny write access | Enabled |

### Implementation

- Linked the GPO to the Workstations OU.
- Moved the domain-joined computer account `COMPUTER1` into the Workstations OU.
- Configured workstation security settings through Computer Configuration.

### Verification

- Ran `gpupdate /force` on COMPUTER1.
- Used `gpresult /r /scope computer` to confirm the GPO was applied.
- Verified firewall profiles using PowerShell:

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
```

- Verified Microsoft Defender status:

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled
```

All three firewall profiles were enabled, and Microsoft Defender and real-time protection were enabled.

**Note:** Removable storage write restrictions and the inactivity lock setting were configured but not independently functionally tested.

### Screenshots

- [Workstation Security Baseline](../screenshot/16-workstation-security-baseline.png)
- [Workstation GPO Verification](../screenshot/17-workstation-gpresult.png)

---

## 3. Department Drive Mapping

**GPO Name:** `GPO - Department Drive Mapping`  
**Linked To:** `Departments` OU

### Objective

Automatically map department-specific network shares to users based on their Active Directory security group membership.

### Configured Drive Mappings

| Department | Drive Letter | Network Path | Security Group |
|---|---|---|---|
| IT | I: | `\\DC01\IT` | `GG_IT` |
| HR | H: | `\\DC01\HR` | `GG_HR` |
| Finance | F: | `\\DC01\Finance` | `GG_Finance` |
| Sales | S: | `\\DC01\Sales` | `GG_Sales` |

### Implementation

- Created the GPO and linked it to the Departments OU.
- Configured drive mappings under User Configuration > Preferences > Windows Settings > Drive Maps.
- Used the Update action for the mapped drives.
- Enabled Reconnect for each mapping.
- Configured Item-Level Targeting using the User in Group security group condition.
- Assigned each mapping to its corresponding department security group.
- Configured the preference to run in the logged-on user's security context.

### Troubleshooting and Resolution

**Issue:** Department network drives were not automatically appearing in File Explorer, even though the Department Drive Mapping GPO was applied successfully.

**Troubleshooting:**
- Verified the GPO was linked to the Departments OU and appeared in the user's applied Group Policy Objects.
- Confirmed users were members of their appropriate department security groups.
- Verified network shares were accessible and permissions were functioning.
- Tested manual drive mapping to confirm network connectivity and share accessibility.

**Root Cause:** The security group was not properly selected in the Item-Level Targeting configuration. The group selection needed to be resolved using the Find Name option.

**Resolution:**
- Corrected the Item-Level Targeting security group selection for the IT mapping.
- Applied the corrected configuration and verified the drive appeared automatically.
- Configured and tested the remaining HR, Finance, and Sales mappings.

### Verification

- Confirmed all four department mappings appeared for their intended users.
- Tested creating and editing a text file through a mapped department drive.
- Signed in as another user in the same department and confirmed the file and its changes were accessible.

**Result:** Successfully implemented and verified automated department-specific network drive mapping using Group Policy Preferences and Active Directory security group targeting.

### Screenshots

- [Department Drive Mapping Overview](../screenshot/18-department-drive-mapping.png)
- [Drive Mapping Settings](../screenshot/19-drive-mapping-settings.png)
- [Drive Mapping Item-Level Targeting](../screenshot/20-drive-mapping-targeting.png)
- [Finance Drive Mapping](../screenshot/21-drive-mapping-finance.png)
- [IT Drive Mapping](../screenshot/22-drive-mapping-IT.png)
- [HR Drive Mapping](../screenshot/23-drive-mapping-HR.png)
- [Sales Drive Mapping](../screenshot/24-drive-mapping-sales.png)

---

## 4. Folder Redirection

**GPO Name:** `GPO - Folder Redirection`  
**Linked To:** `Departments` OU

### Objective

Centralize user Documents folders on the domain controller using Group Policy Folder Redirection, allowing users to access their documents through a network location instead of relying exclusively on local workstation storage.

### Centralized Storage Configuration

**Server:** DC01  
**Physical Folder:** `C:\Shares\UserFolders`  
**Network Share:** `\\DC01\UserFolders$`

The `$` suffix makes the network share hidden from casual network browsing.

### Folder Permissions

Configured NTFS permissions on the `UserFolders` root directory:

| Account | Permission | Applies To |
|---|---|---|
| SYSTEM | Full Control | Root folder and contents |
| Administrators | Full Control | Root folder and contents |
| CREATOR OWNER | Full Control | Subfolders and files only |
| Authenticated Users | Special permissions | This folder only |

Authenticated Users were granted permissions to traverse the folder, list/read the root directory, and create folders without receiving general access to other users' folder contents.

The share permissions were configured with Everyone granted Full Control, while NTFS permissions provide the more restrictive access controls.

### Folder Redirection Settings

| Setting | Configuration |
|---|---|
| Redirected Folder | Documents |
| Target | Basic – Redirect everyone's folder to the same location |
| Target Folder Location | Create a folder for each user under the root path |
| Root Path | `\\DC01\UserFolders$` |
| Grant user exclusive rights | Disabled |
| Move contents of Documents | Enabled |
| Policy Removal | Leave the folder in the new location |

### Implementation

- Created the `C:\Shares\UserFolders` directory on DC01.
- Shared the directory as `UserFolders$`.
- Configured NTFS permissions to support individual user folders.
- Created and linked the Folder Redirection GPO to the Departments OU.
- Configured Documents Folder Redirection under User Configuration > Policies > Windows Settings > Folder Redirection.
- Set the network root path to `\\DC01\UserFolders$`.
- Enabled moving existing Documents contents to the redirected location.

### Verification

**IT User:**
- Signed in as the IT user `clevett` on COMPUTER1.
- Applied Group Policy using `gpupdate /force`.
- Verified the Documents Location tab pointed to the redirected network path.
- Created a test file in Documents.
- Confirmed the test file appeared in the corresponding folder on DC01.

**HR User:**
- Signed in using an HR department account.
- Verified the Documents folder redirected to a separate user-specific network folder.
- Confirmed the redirected folder was created on DC01.

**Additional Department Testing:** Finance and Sales were configured under the same GPO but were not independently tested.

### Result

Successfully configured centralized Documents Folder Redirection using Group Policy, with separate user-specific folders stored on the domain controller.

### Screenshots

- [Folder Redirection Settings](../screenshot/25-folder-redirection-settings.png)
- [Folder Redirection Share](../screenshot/26-folder-redirection-shares.png)
- [Client-Side Folder Redirection Test](../screenshot/27-folder-redirection-test.png)
- [Redirected Files on DC01](../screenshot/28-folder-redirection-files.png)

---

## Project Summary

Implemented four Group Policy Objects in a Windows Server 2022 Active Directory domain.

The project demonstrates:

- Domain password and account lockout policy management.
- Workstation security configuration through Computer Configuration.
- Department-specific network drive mapping through Group Policy Preferences and security group targeting.
- Centralized user Documents storage through Folder Redirection.
- Policy application and verification using `gpupdate`, `gpresult`, PowerShell, and functional file access testing.
- Troubleshooting Group Policy configuration issues.
