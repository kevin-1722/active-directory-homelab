# 04 - Active Directory User Creation and Domain Join

## Objective

Automate the creation of Active Directory user accounts using PowerShell and configure a separate Windows client to join the domain.

## 1. Bulk User Account Creation

PowerShell was used to automate the creation of approximately 1,000 Active Directory user accounts.

The script uses a text file (`names.txt`) containing first and last names as its input. Instead of manually creating accounts through Active Directory Users and Computers (ADUC), PowerShell processes the list and creates accounts automatically.

### Script Workflow

The primary script, `1_CREATE_USERS.ps1`, performs the following operations:

1. Defines a default password for the accounts.
2. Reads names from `names.txt` using `Get-Content`.
3. Converts the password into a SecureString using `ConvertTo-SecureString`.
4. Creates an Organizational Unit named `_USERS`.
5. Uses a `foreach` loop to process each name in the input file.
6. Separates first and last names using the `Split()` method.
7. Generates usernames using the first initial of the first name followed by the last name.
8. Creates each account using `New-ADUser`.
9. Enables the accounts and places them inside the `_USERS` OU.

### Example

| Attribute | Value |
|---|---|
| First Name | Seed |
| Last Name | Beater |
| Generated Username | sbeater |
| Given Name | seed |
| Surname | beater |
| Organizational Unit | _USERS |

### Important PowerShell Commands

**Get-Content**

Reads names from an external text file.

```powershell
$USER_FIRST_LAST_LIST = Get-Content .\names.txt
```

**New-ADOrganizationalUnit**

Creates an Organizational Unit to organize user accounts.

```powershell
New-ADOrganizationalUnit -Name _USERS
```

**foreach**

Loops through each entry in the names file.

```powershell
foreach ($n in $USER_FIRST_LAST_LIST) {
    # Process each name
}
```

**New-ADUser**

Creates a new Active Directory user account with the specified attributes.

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

The original demonstration script assigns the same initial password to all generated accounts and configures `PasswordNeverExpires` as `$true`.

This demonstrates automated account provisioning, but it is not a recommended production security configuration.

In a real business environment, administrators should use secure, unique initial passwords, enforce appropriate password policies, and require users to change temporary passwords when appropriate.

**Security note:** The original tutorial script contains a hardcoded password. The published GitHub version should replace it with a safe demonstration value or a secure credential input method. Never publish actual account credentials.

## 3. Windows Client Domain Join

A separate Windows client virtual machine was configured to communicate with DC01 through the internal virtual network.

The client was joined to the `mydomain.local` Active Directory domain.

A domain join allows the client to participate in centralized authentication and administration.

Once joined, domain users can authenticate using their Active Directory credentials rather than relying exclusively on local Windows accounts.

## 4. Domain Authentication and Administration

The lab includes a separate administrative account that was added to the Domain Admins security group.

This account provides administrative access to manage domain users, computers, and other Active Directory resources.

The Windows client can be used to test domain authentication and centralized management.

## 5. Verification

The following commands can be used to validate account creation and domain functionality.

**Count Active Directory user accounts:**

```powershell
Get-ADUser -Filter * | Measure-Object
```

**View domain users:**

```powershell
Get-ADUser -Filter * | Select-Object Name, SamAccountName
```

**View Active Directory computers:**

```powershell
Get-ADComputer -Filter *
```

**Identify the currently logged-in user:**

```powershell
whoami
```

**Identify the domain controller:**

```powershell
nltest /dsgetdc:mydomain.local
```

These commands help verify account creation, computer objects, domain authentication, and domain controller discovery.

## 6. Key Concepts Learned

- PowerShell can automate repetitive administrative tasks.
- Active Directory user accounts represent individual identities within a domain.
- Organizational Units provide logical organization for directory objects.
- The `foreach` loop allows scripts to process large datasets.
- The Active Directory PowerShell module provides cmdlets for managing users and computers.
- Domain joining establishes centralized authentication and management.
- Administrative security groups control privileged access to domain resources.

## 7. Future Improvements

- Add error handling for duplicate usernames and failed account creation.
- Avoid hardcoded passwords.
- Implement secure initial password assignment.
- Generate account creation reports.
- Automate additional user administration tasks.

## Screenshots

Supporting evidence is maintained in the `screenshots/` directory.

Recommended evidence:
- Active Directory `_USERS` Organizational Unit.
- List of created domain accounts.
- PowerShell account creation process.
- Account count verification.
- Windows client domain membership.
- Successful domain authentication.
