# 03 - Active Directory and DNS Setup

## Objective

Install Active Directory Domain Services, promote the Windows Server machine to a domain controller, create the domain, and configure DNS.

## AD DS Installation

I installed the Active Directory Domain Services role on DC01 through Server Manager, then promoted the server to a domain controller. AD DS provides the centralized management of identities, computers, groups, and authentication that the rest of the lab builds on.

## Domain Creation

I chose the **new forest** option to create a fresh Active Directory environment.

| Setting | Value |
|---|---|
| Domain Controller | DC01 |
| Domain Name | mydomain.local |
| NetBIOS Name | MYDOMAIN |

DC01 now provides authentication and directory services for every domain-joined machine.

## DNS Configuration

DNS was configured as part of the domain controller deployment. DNS translates names into IP addresses, and Active Directory uses DNS service (SRV) records to help computers locate domain controllers and services such as LDAP and Kerberos.

In DNS Manager I confirmed these zones were present:

- `mydomain.local`
- `_msdcs.mydomain.local`

The `_msdcs` zone holds the records used to locate domain controllers and other Active Directory services.

## Administrative Account

I created a separate administrative account and added it to the **Domain Admins** group instead of relying only on the built-in Administrator account. A named account makes administrative activity traceable to a specific identity, and it keeps the built-in account from being the only way in. I used this account to sign in to the domain environment.

## Verification

I confirmed the DNS service was running and that the domain zones were visible in DNS Manager.

Commands for verifying DNS and service discovery:

```powershell
Get-Service DNS
Get-DnsServerZone
nslookup mydomain.local
nslookup -type=SRV _ldap._tcp.dc._msdcs.mydomain.local
```

The last command asks DNS where the domain controller's LDAP service lives, which is exactly the lookup a client performs when it joins the domain.

[ADD: paste the output of the SRV lookup (it should list DC01), or delete this line.]

## What I Took Away

- AD DS provides centralized identity and resource management.
- Domain controllers authenticate domain users and computers.
- DNS is essential for Active Directory service discovery, and SRV records are how clients find domain services.
- A separate named admin account plus Domain Admins membership is a cleaner way to hold administrative privileges than leaning on the built-in Administrator.

## Screenshots

- [Active Directory Domain Services and Domain Controller](../screenshot/03-adds-dc.png) – AD DS installed and DC01 promoted to a domain controller.
- [DNS Configuration and Zones](../screenshot/05-dns-configuration.png) – DNS Manager showing the `mydomain.local` and `_msdcs` zones.
