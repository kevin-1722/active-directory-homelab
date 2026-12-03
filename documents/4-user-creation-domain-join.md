# 04 - User Creation and Domain Join

## Objective

Create a large number of Active Directory user accounts using PowerShell and connect a Windows client to the domain.

## Bulk User Creation

PowerShell was used to automate the creation of 1,000 domain user accounts.

The Active Directory PowerShell module provides cmdlets for managing directory objects without manually creating each account through the graphical interface.

Bulk user creation demonstrates how administrators can automate repetitive account provisioning tasks.

The script used during the initial setup should be maintained in the `powershell/` directory.

## Administrative Account

A separate administrative user account was created and added to the Domain Admins security group.

This account was used for domain administration instead of relying exclusively on the built-in Administrator account.

## Windows Client Domain Join

CLIENT1 was configured to communicate with DC01 through the internal virtual network.

The client was then joined to the `mydomain.local` domain.

A domain join establishes a trust relationship between the client computer and the Active Directory domain, allowing domain authentication and centralized management.

## Domain Authentication

After joining the domain, the client can authenticate users using their domain credentials.

This demonstrates centralized authentication instead of relying exclusively on local Windows accounts.

## Key Concepts Learned

### Domain Users

Domain user accounts are centrally managed through Active Directory and can be used to authenticate across domain-joined computers.

### PowerShell Automation

PowerShell allows administrators to automate repetitive tasks such as bulk account creation, account reporting, and user management.

### Domain Join

Joining a computer to a domain allows it to participate in the organization's centralized authentication and administration environment.

### Domain Admins

Domain Admins is a privileged security group whose members have extensive administrative permissions across the domain.

## Verification

Useful commands for validating the environment:

```powershell
Get-ADUser -Filter * | Measure-Object
Get-ADComputer -Filter *
whoami
systeminfo
```

On CLIENT1, additional verification:

```powershell
whoami /user
echo %USERDOMAIN%
nltest /dsgetdc:mydomain.local
```

These commands can help verify account information, domain membership, and domain controller discovery.

## Screenshots

See the `screenshots/` directory for evidence of bulk account creation, Active Directory users, the domain join process, and successful domain authentication.
