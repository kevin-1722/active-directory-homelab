# 03 - Active Directory and DNS Setup

## Objective

Install Active Directory Domain Services, promote the Windows Server machine to a domain controller, create an Active Directory domain, and configure DNS.

## AD DS Installation

The Active Directory Domain Services server role was installed on DC01 using Windows Server Manager.

AD DS provides centralized management of domain identities, computers, groups, and authentication.

After installing the role, the server was promoted to a domain controller.

## Domain Creation

The new forest option was used to establish a new Active Directory environment.

| Setting | Value |
|---|---|
| Domain Controller | DC01 |
| Domain Name | mydomain.local |
| NetBIOS Name | MYDOMAIN |

The domain controller provides centralized authentication and directory services for domain-joined machines.

## DNS Configuration

DNS was configured as part of the domain controller deployment.

DNS translates domain names into IP addresses and allows computers to locate network services.

Active Directory relies on DNS service records (SRV records) to locate domain controllers and services such as LDAP and Kerberos.

The following DNS zones were observed in DNS Manager:

- `mydomain.local`
- `_msdcs.mydomain.local`

The `_msdcs` zone contains records used to locate domain controllers and other Active Directory services.

## Administrative Account

A separate administrative account was created rather than relying exclusively on the built-in Administrator account.

The account was added to the Domain Admins security group to provide domain administration privileges.

This account was then used to sign in to the domain environment.

## Verification

The DNS service was confirmed to be running, and the domain DNS zones were visible in DNS Manager.

Useful verification commands:

```powershell
Get-Service DNS
Get-DnsServerZone
nslookup mydomain.local
nslookup -type=SRV _ldap._tcp.dc._msdcs.mydomain.local
```

The LDAP SRV lookup should be tested and its result documented as part of the validation process.

## Key Concepts Learned

- AD DS provides centralized identity and resource management.
- Domain controllers authenticate domain users and computers.
- DNS is essential for Active Directory service discovery.
- DNS SRV records help clients locate domain services.
- Administrative accounts and security groups control administrative privileges.

## Screenshots

- [Active Directory Domain Services and Domain Controller](../screenshot/03-adds-dc.png)
- [DNS Configuration and Zones](../screenshot/05-dns-configuration.png)

