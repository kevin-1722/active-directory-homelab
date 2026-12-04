# 08 - Troubleshooting

This document covers two problems I ran into while building and testing the lab. For each one I describe the problem, what I investigated, the root cause, the fix, and how I verified it. Each ends with a short version I could use to explain it in an interview.

## 1. Department Drive Mappings Not Appearing

**Problem**

The department network drives were not showing up on the Windows 11 client, even though the Department Drive Mapping GPO was configured and showed as applied.

**Investigation**

- Ran `gpupdate /force` and signed out and back in to refresh the user session.
- Confirmed the GPO was linked to the Departments OU and appeared in the user's applied GPOs.
- Confirmed the users were members of the correct department security groups.
- Confirmed the shares were reachable and their permissions worked, including a manual drive mapping.
- Reviewed the drive mappings in Group Policy Management Editor, focusing on the Item-Level Targeting conditions and how the security groups were selected.

**Root Cause**

The Item-Level Targeting condition had not properly resolved the intended security group. Because the GPO applied but the drive didn't map, the problem was inside the policy rather than in connectivity or permissions.

**Resolution**

Used **Find Names** in the Item-Level Targeting settings to locate and select the correct department security group for each mapping, starting with IT.

**Verification**

Refreshed Group Policy and signed back in, and the correct department drives appeared. I then tested with users from different departments to confirm each got only their own drives.

**How I'd explain it in an interview**

"Drives weren't mapping even though the GPO showed as applied. I ruled out the basics first: policy refresh, group membership, share access, and a manual mapping all worked. That told me the issue was inside the policy. The group in the Item-Level Targeting hadn't been resolved correctly, so I re-selected it with Find Names and the drives appeared."

## 2. Administrator Receiving Access Denied Due to UAC

**Problem**

While testing file permissions on the domain controller, a domain administrator account got Access Denied when opening a test file.

**Investigation**

- Confirmed the account I was using was a domain administrator.
- Ran `whoami /groups` in a standard PowerShell session.
- Saw that the administrator-related groups were marked **Group used for deny only**.
- Compared that with the output from an elevated PowerShell session.

**Root Cause**

User Account Control uses split access tokens for administrator accounts. In a normal, non-elevated session, administrative group memberships can be present in a deny-only state instead of being enabled to grant access. This is expected UAC behavior. It doesn't mean the group membership or the file permissions are wrong.

**Resolution**

Opened PowerShell with **Run as administrator** to get an elevated session with the administrative groups enabled.

**Verification**

Ran `whoami /groups` again in the elevated session and confirmed the administrator groups were enabled rather than deny-only. The test file then opened successfully.

**How I'd explain it in an interview**

"I was a domain admin but got Access Denied on a file. `whoami /groups` showed my admin groups as 'deny only,' which is UAC's split token in a non-elevated session. Running PowerShell as administrator enabled them and the file opened. The takeaway is to check the logon token before assuming permissions are wrong."

---

## Key Takeaways

- **Rule out the basics, then narrow down.** In both cases I eliminated simple causes (refresh, membership, connectivity) before digging into the specific setting.
- **Group Policy troubleshooting:** When a GPO applies but a setting doesn't take effect, the problem is often inside the policy itself, such as Item-Level Targeting.
- **Security groups:** Group membership controls access, but it has to be selected and resolved correctly wherever it is used.
- **UAC:** A standard and an elevated administrator session are not the same thing.
- **Verify the fix.** After each change I confirmed the result instead of assuming it worked.

Related: the drive mapping setup is in [doc 06](6-group-policy.md) and the permissions testing is in [doc 07](7-file-sharing-permissions.md).
