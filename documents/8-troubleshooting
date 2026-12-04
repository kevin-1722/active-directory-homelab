# Troubleshooting

This document covers two troubleshooting scenarios encountered while configuring and testing the Active Directory homelab. Each scenario documents the problem, investigation, root cause, resolution, and verification.

## 1. Department Drive Mappings Not Appearing

**Problem**

Department network drives were not appearing on the Windows 11 domain-joined client, even though the Department Drive Mapping Group Policy Object (GPO) had been configured.

**Investigation**

- Ran `gpupdate /force` to refresh Group Policy.
- Signed out and signed back in to refresh the user session.
- Reviewed the Department Drive Mapping GPO in Group Policy Management Editor.
- Examined the drive mapping configurations and their Item-Level Targeting conditions.
- Investigated how the department security groups were selected in the targeting settings.

**Root Cause**

The Item-Level Targeting conditions had not properly resolved the intended Active Directory security groups.

**Resolution**

Used **Find Names** in the Item-Level Targeting settings to locate and select the correct department security groups for the corresponding drive mappings.

**Verification**

Refreshed Group Policy and signed back in. Confirmed that the appropriate department drives appeared on the client. Tested the mappings with users from different departments to verify that users received the correct drives.

## 2. Administrator Receiving Access Denied Due to UAC

**Problem**

While testing file-sharing permissions on the domain controller, an administrator account received an Access Denied message when attempting to open a test file.

**Investigation**

- Confirmed that the account being used was a domain administrator.
- Ran `whoami /groups` in a standard PowerShell session.
- Examined the security group membership information.
- Identified that administrator-related groups were marked as **Group used for deny only**.
- Compared the results with those from an elevated PowerShell session.

**Root Cause**

User Account Control (UAC) uses split access tokens for administrator accounts. In a standard, non-elevated session, administrative group memberships can be present in a deny-only state rather than enabled for granting access. This is expected UAC behavior and does not necessarily indicate incorrect Active Directory group membership or file permissions.

**Resolution**

Opened PowerShell using **Run as administrator** to start an elevated session with the administrative groups enabled.

**Verification**

Ran `whoami /groups` again in the elevated session and confirmed that the administrator groups were enabled rather than marked deny-only. Successfully opened the test file afterward.

---

## Key Takeaways

These troubleshooting scenarios reinforced several important Windows Server and Active Directory administration concepts:

- **Group Policy troubleshooting:** Investigating GPO configurations and Item-Level Targeting when user settings do not apply as expected.
- **Active Directory security groups:** Understanding how group membership controls access to departmental resources.
- **User Account Control:** Understanding the difference between standard and elevated administrator sessions.
- **Windows permissions:** Investigating access-denied errors by examining security group membership and the current logon token.

These scenarios demonstrate the importance of identifying the underlying cause of an issue, applying an appropriate resolution, and verifying the results.
