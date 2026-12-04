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
- Used `gpresult /r /scope computer` to verify that the new GPO appeared under Applied Group Policy Objects.

### Screenshots

**Password Policy Configuration**

![Password Policy](screenshot/gpo-password-policy.png)

**Account Lockout Policy Configuration**

![Account Lockout Policy](screenshot/gpo-account-lockout.png)

