# Group Policy Management (GPO)

## Overview

Implemented Group Policy Objects in a Windows Server 2022 Active Directory environment to enforce domain password requirements, improve workstation security, and automate department-specific network drive mappings.

### Group Policy Objects

1. Domain Password and Account Policies
2. Workstation Security Baseline
3. Department Drive Mapping
4. Folder Redirection *(planned)*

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
| Password must meet complexity requirements | Enabled |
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

- `screenshots/gpo-password-policy.png`
- `screenshots/gpo-account-lockout.png`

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

- `screenshots/gpo-workstation-security-baseline.png`
- `screenshots/gpo-workstation-verification.png`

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
- Applied the corrected configuration and verified the drive appeared automatically at user sign-in.
- Configured and tested the remaining HR, Finance, and Sales mappings.

**Final Verification:**
- Confirmed all four department mappings appeared for their intended users.
- Tested creating and editing a text file through a mapped department drive.
- Signed in as another user in the same department and confirmed the file and its changes were accessible.

**Result:** Successfully implemented and verified automated department-specific network drive mapping using Group Policy Preferences and Active Directory security group targeting.

### Verification

- Confirmed the GPO appeared in the IT user's applied Group Policy Objects.
- Confirmed the IT user was a member of `GG_IT`.
- Verified that the IT network share was accessible at `\\DC01\IT`.
- Confirmed that the I: drive appeared automatically after correcting the Item-Level Targeting configuration.
- Additional department testing: HR, Finance, and Sales.

**Department testing results:** To be completed after verifying each department account receives its intended drive mapping.

### Screenshots

- `screenshots/gpo-drive-mapping-settings.png`
- `screenshots/gpo-drive-mapping-targeting.png`
- `screenshots/gpo-drive-mapping-IT.png`
- `screenshots/gpo-drive-mapping-HR.png`
- `screenshots/gpo-drive-mapping-Finance.png`
- `screenshots/gpo-drive-mapping-Sales.png`

---

## 4. Folder Redirection

**Status:** Planned

### Objective

Configure Folder Redirection through Group Policy to store users' designated folders on a centralized network location.

Implementation and verification details will be added after configuration.
