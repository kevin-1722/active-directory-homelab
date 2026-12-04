# 06 - Group Policy Management

## Overview

I implemented four Group Policy Objects (GPOs) in the Windows Server 2022 domain to enforce password requirements, harden workstations, automate department drive mappings, and centralize user document storage.

1. Domain Password and Account Policies
2. Workstation Security Baseline
3. Department Drive Mapping
4. Folder Redirection

Each GPO is linked to the OU where it should apply, which is why the OU structure in [doc 05](5-organizational-units-and-groups.md) matters.

---

## 1. Domain Password and Account Policies

**GPO Name:** `GPO - Domain Password and Account Policies`  
**Linked To:** `mydomain.local`

### Objective

Set domain-wide password requirements and account lockout rules to improve account security.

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

**Note:** These values are a lab baseline. Current guidance (for example NIST SP 800-63B) favors longer minimum lengths and less forced rotation than the 8-character minimum and 90-day maximum age used here. In a production environment I would review these values against current guidance and the organization's requirements.

### Verification

- Applied the policy with `gpupdate /force`.
- Confirmed the GPO was applied with `gpresult /r /scope computer`.

### Screenshots

- [Password Policy](../screenshot/14-password-policy.png) – The configured password settings.
- [Account Lockout Policy](../screenshot/15-account-lockout-policy.png) – The configured lockout settings.

---

## 2. Workstation Security Baseline

**GPO Name:** `GPO - Workstation Security Baseline`  
**Linked To:** `Workstations` OU

### Objective

Apply security settings to domain-joined workstations to improve endpoint protection and limit unauthorized activity.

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
- Moved the domain-joined computer account `COMPUTER1` into the Workstations OU, since the policy only applies to computers in that OU.
- Configured the settings under Computer Configuration.

### Verification

- Ran `gpupdate /force` on COMPUTER1.
- Used `gpresult /r /scope computer` to confirm the GPO applied.
- Checked the firewall profiles:

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
```

- Checked Microsoft Defender status:

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled
```

All three firewall profiles were enabled, and Microsoft Defender and real-time protection were running.

**Not tested:** The removable storage write restriction and the inactivity lock were configured but not independently tested.

### Screenshots

- [Workstation Security Baseline](../screenshot/16-workstation-security-baseline.png) – The configured baseline settings.
- [Workstation GPO Verification](../screenshot/17-workstation-gpresult.png) – `gpresult` output confirming the policy applied to the workstation.

---

## 3. Department Drive Mapping

**GPO Name:** `GPO - Department Drive Mapping`  
**Linked To:** `Departments` OU

### Objective

Automatically map each department's network share to its users based on Active Directory security group membership.

### Configured Drive Mappings

| Department | Drive Letter | Network Path | Security Group |
|---|---|---|---|
| IT | I: | `\\DC01\IT` | `GG_IT` |
| HR | H: | `\\DC01\HR` | `GG_HR` |
| Finance | F: | `\\DC01\Finance` | `GG_Finance` |
| Sales | S: | `\\DC01\Sales` | `GG_Sales` |

### Implementation

- Created the GPO and linked it to the Departments OU.
- Configured the mappings under User Configuration > Preferences > Windows Settings > Drive Maps.
- Used the Update action and enabled Reconnect for each mapping.
- Used Item-Level Targeting with the User in Group condition so each mapping only applies to the matching department group.
- Ran the preference in the logged-on user's security context.

### Troubleshooting and Resolution

**Issue:** The department drives were not appearing in File Explorer even though the GPO showed as applied.

**What I checked:**
- The GPO was linked to the Departments OU and listed in the user's applied GPOs.
- The users were members of the correct department groups.
- The shares were accessible and their permissions worked.
- A manual drive mapping worked, which ruled out connectivity and share problems.

**Root cause:** The security group in the Item-Level Targeting condition had not been properly selected. It needed to be resolved with **Find Names**.

**Resolution:**
- Corrected the group selection for the IT mapping, applied the change, and confirmed the drive appeared automatically.
- Configured and tested the HR, Finance, and Sales mappings.

See [doc 08](8-troubleshooting.md) for the full write-up.

### Verification

- Confirmed all four mappings appeared for their intended users.
- Created and edited a text file through a mapped department drive.
- Signed in as another user in the same department and confirmed the file and its changes were visible.

**Result:** Department drives now map automatically based on security group membership.

### Screenshots

- [Department Drive Mapping Overview](../screenshot/18-department-drive-mapping.png) – The four mappings in the GPO.
- [Drive Mapping Settings](../screenshot/19-drive-mapping-settings.png) – The settings for a drive mapping.
- [Drive Mapping Item-Level Targeting](../screenshot/20-drive-mapping-targeting.png) – The security group targeting condition.
- [Finance Drive Mapping](../screenshot/21-drive-mapping-finance.png) – Finance mapping.
- [IT Drive Mapping](../screenshot/22-drive-mapping-IT.png) – IT mapping.
- [HR Drive Mapping](../screenshot/23-drive-mapping-HR.png) – HR mapping.
- [Sales Drive Mapping](../screenshot/24-drive-mapping-sales.png) – Sales mapping.

---

## 4. Folder Redirection

**GPO Name:** `GPO - Folder Redirection`  
**Linked To:** `Departments` OU

### Objective

Redirect users' Documents folders to a network location on the domain controller, so their files are stored centrally instead of only on the workstation.

### Centralized Storage Configuration

**Server:** DC01  
**Physical Folder:** `C:\Shares\UserFolders`  
**Network Share:** `\\DC01\UserFolders$`

The `$` suffix hides the share from casual network browsing.

### Folder Permissions

NTFS permissions on the `UserFolders` root directory:

| Account | Permission | Applies To |
|---|---|---|
| SYSTEM | Full Control | Root folder and contents |
| Administrators | Full Control | Root folder and contents |
| CREATOR OWNER | Full Control | Subfolders and files only |
| Authenticated Users | Special permissions | This folder only |

Authenticated Users can traverse the folder, list the root directory, and create folders, but cannot see inside other users' folders. CREATOR OWNER gives each user control of the folder they create. Share permissions are Everyone with Full Control, and the NTFS permissions provide the restriction.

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

- Created `C:\Shares\UserFolders` on DC01 and shared it as `UserFolders$`.
- Set NTFS permissions so each user can get a personal folder.
- Created the Folder Redirection GPO and linked it to the Departments OU.
- Configured Documents redirection under User Configuration > Policies > Windows Settings > Folder Redirection, with the root path `\\DC01\UserFolders$`.
- Enabled moving existing Documents contents to the new location.

### Verification

**IT user:**
- Signed in as the IT user `clevett` on COMPUTER1 and ran `gpupdate /force`.
- Confirmed the Documents Location tab pointed to the network path.
- Created a test file in Documents and confirmed it appeared in the user's folder on DC01.

**HR user:**
- Signed in with an HR account and confirmed Documents redirected to a separate, user-specific network folder.
- Confirmed that folder was created on DC01.

**Not tested:** Finance and Sales use the same GPO but were not independently tested.

### Result

Documents are redirected to per-user folders on DC01.

### Screenshots

- [Folder Redirection Settings](../screenshot/25-folder-redirection-settings.png) – The GPO's redirection settings.
- [Folder Redirection Share](../screenshot/26-folder-redirection-shares.png) – The `UserFolders$` share configuration.
- [Client-Side Folder Redirection Test](../screenshot/27-folder-redirection-test.png) – Documents pointing to the network path on the client.
- [Redirected Files on DC01](../screenshot/28-folder-redirection-files.png) – The user's files stored on DC01.

---

## GPO Summary

Together these four GPOs cover password and lockout policy, workstation hardening, group-based drive mapping, and centralized document storage. I verified them with `gpupdate`, `gpresult`, PowerShell checks, and hands-on file access tests, and I fixed one real configuration problem along the way (the drive mappings).
