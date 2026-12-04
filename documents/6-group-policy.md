# Group Policy Management (GPO)

## Overview

This section documents the implementation of Group Policy Objects (GPOs) within the Active Directory domain environment.

Group Policy is used to centrally manage domain security settings, workstation configurations, user environments, and network resources. These policies help enforce consistent configurations across domain-joined computers and users.

**Environment:** Windows Server 2022 | Windows 11 | Active Directory Domain Services

## Implemented Group Policy Objects

1. Domain Password and Account Policies
2. Workstation Security Baseline
3. Department Drive Mapping
4. Folder Redirection

---

## GPO 1 – Domain Password and Account Policies

### Objective

Created and linked a domain-level Group Policy Object to centrally enforce password requirements and account lockout settings for domain accounts.

### Configuration

**Password Policy**

| Setting | Configured Value |
|---|---|
| Enforce password history | 10 passwords |
| Maximum password age | 90 days |
| Minimum password age | 1 day |
| Minimum password length | 8 characters |
| Password complexity | Enabled |
| Store passwords using reversible encryption | Disabled |

**Account Lockout Policy**

| Setting | Configured Value |
|---|---|
| Account lockout duration | 20 minutes |
| Account lockout threshold | 5 invalid attempts |
| Reset account lockout counter after | 20 minutes |

### Implementation

- Created a new GPO named `GPO - Domain Password and Account Policies`.
- Linked the GPO to the `mydomain.local` domain.
- Configured password requirements through Group Policy Management Editor.
- Configured account lockout settings to protect against repeated unsuccessful login attempts.

### Verification

- Executed `gpupdate /force` on the domain controller.
- Used `gpresult /r /scope computer` to verify that the GPO appeared under Applied Group Policy Objects.

### Screenshots

**Password Policy Configuration**

![Password Policy](screenshots/gpo-password-policy.png)

**Account Lockout Policy Configuration**

![Account Lockout Policy](screenshots/gpo-account-lockout.png)

---

## GPO 2 – Workstation Security Baseline

### Objective

Created a workstation security baseline to centrally manage security configurations on domain-joined Windows workstations.

The policy establishes workstation inactivity protection, Windows Defender Firewall settings, Microsoft Defender Antivirus protection, and removable storage restrictions.

### Configuration

| Security Setting | Configured Value |
|---|---|
| Machine inactivity limit | 900 seconds (15 minutes) |
| Domain Firewall | Enabled |
| Private Firewall | Enabled |
| Public Firewall | Enabled |
| Turn off Microsoft Defender Antivirus | Disabled |
| Turn off real-time protection | Disabled |
| Removable Disks: Deny write access | Enabled |

### Implementation

- Created a new GPO named `GPO - Workstation Security Baseline`.
- Linked the GPO to the `Workstations` OU.
- Moved the domain-joined computer account `COMPUTER1` into the `Workstations` OU.
- Configured workstation inactivity protection through Security Options.
- Enabled Windows Defender Firewall across Domain, Private, and Public network profiles.
- Configured Microsoft Defender Antivirus and real-time protection policies.
- Enabled removable disk write restrictions to prevent users from writing data to USB storage devices.

### Verification

- Executed `gpupdate /force` on COMPUTER1.
- Used `gpresult /r /scope computer` to confirm that `GPO - Workstation Security Baseline` appeared under Applied Group Policy Objects.
- Verified Windows Defender Firewall was enabled across all three network profiles using PowerShell.
- Verified Microsoft Defender Antivirus and real-time protection status using PowerShell.

**PowerShell verification commands:**

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
```

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled
```

**Verification results:**
- All three firewall profiles returned `True`.
- Microsoft Defender Antivirus service returned `True`.
- Antivirus protection returned `True`.
- Real-time protection returned `True`.

The USB write restriction and inactivity lock were configured but have not yet been independently functionally tested.

### Screenshots

**Workstation Security Baseline Configuration**

![Workstation Security Baseline](screenshots/gpo-workstation-security-baseline.png)

**GPO Application Verification on COMPUTER1**

![GPO Verification](screenshots/gpo-workstation-verification.png)

---

*Additional Group Policy implementations and verification evidence will be documented as they are completed.*
