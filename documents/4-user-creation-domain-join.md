# 04 - Active Directory User Creation and Domain Join

## Objective

Automate the creation of Active Directory user accounts with PowerShell, then join a separate Windows client to the domain.

## 1. Bulk User Account Creation

I used PowerShell to create approximately 1,000 Active Directory user accounts instead of making them one at a time in Active Directory Users and Computers (ADUC).

The script (`1_CREATE_USERS.ps1`) comes from the tutorial credited in the README, so I explain how each part works here rather than republishing it. It reads first and last names from a text file (`names.txt`) and creates one account per line.

### Script Workflow

1. Defines a default password for the accounts.
2. Reads the names from `names.txt` with `Get-Content`.
3. Converts the password to a SecureString with `ConvertTo-SecureString`.
4. Creates an Organizational Unit named `_USERS`.
5. Uses a `foreach` loop to process each name.
6. Splits each entry into first and last name with `Split()`.
7. Builds the username from the first initial plus the last name.
8. Creates each account with `New-ADUser`.
9. Enables the account and places it in the `_USERS` OU.

### Example

| Attribute | Value |
|---|---|
| First Name | Seed |
| Last Name | Beater |
| Generated Username | sbeater |
| Organizational Unit | _USERS |

### Key PowerShell Commands

**Get-Content** reads the names from the external file:

```powershell
$USER_FIRST_LAST_LIST = Get-Content .\names.txt
```

**New-ADOrganizationalUnit** creates the OU that holds the new accounts:

```powershell
New-ADOrganizationalUnit -Name _USERS
```

**foreach** loops through every entry in the names file:

```powershell
foreach ($n in $USER_FIRST_LAST_LIST) {
    # Process each name
}
```

**New-ADUser** creates the account with the generated attributes:

```powershell
New-ADUser -AccountPassword $password `
           -GivenName $first `
           -Surname $last `
           -DisplayName $username `
           -Name $username `
           -EmployeeID $username `
           -PasswordNeverExpires $true `
           -Path "ou=_USERS,$(([ADSI]"").distinguishedName)" `
           -Enabled $true
```

## 2. Password and Security Considerations

The tutorial script gives every account the same initial password and sets `PasswordNeverExpires` to `$true`. That is fine for demonstrating automation in a lab, but it is not a production configuration. In a real environment I would use unique initial passwords, enforce a password policy (I do this with Group Policy in [doc 06](6-group-policy.md)), and require users to change a temporary password at first sign-in.

The shared password is intentionally left out of this repository.

## 3. Windows Client Domain Join

I configured a separate Windows 11 virtual machine, COMPUTER1, to reach DC01 over the internal network and joined it to the `mydomain.local` domain. Once joined, domain users can sign in with their Active Directory credentials instead of only local Windows accounts, and the machine can be managed centrally.

The screenshot below shows COMPUTER1 with the full device name `COMPUTER1.mydomain.local`, signed in with a domain account.

## 4. Verification

- Confirmed the generated accounts in ADUC (screenshot below).
- Confirmed COMPUTER1 shows the full domain name and accepts domain sign-ins.

The account total can also be checked from PowerShell (the count includes built-in accounts, so it will be slightly above 1,000):

```powershell
(Get-ADUser -Filter *).Count
```

## 5. What I Took Away

- PowerShell can turn hours of repetitive admin work into a short script.
- A `foreach` loop is what lets one script process a whole list of users.
- OUs give directory objects a logical structure, which matters later for Group Policy.
- The Active Directory PowerShell module provides the cmdlets for managing users and computers.
- Joining a domain is what brings a client under centralized authentication and management.
- A script that works is not automatically a script that is safe to use in production. The shared password and non-expiring accounts are a good example.

## Screenshots

- [Active Directory User Accounts](../screenshot/04-ad-users.png) – The provisioned accounts in ADUC.
- [Windows Client Domain Join](../screenshot/06-client-domain-join.png) – COMPUTER1 as `COMPUTER1.mydomain.local`, signed in as a domain user.
