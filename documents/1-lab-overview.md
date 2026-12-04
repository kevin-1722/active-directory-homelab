# 01 - Lab Overview

## Project Purpose

I built this homelab to simulate a small business IT environment using Windows Server and Active Directory. The goal was practical experience with centralized user management, domain administration, network services, and Windows client management.

I used Oracle VirtualBox so I could run the whole environment on one physical computer without needing extra hardware.

## Lab Architecture

The environment consists of:

- **DC01:** Windows Server 2022 domain controller.
- **COMPUTER1:** Windows 11 client joined to the Active Directory domain.
- An internal virtual network for communication between the server and client.
- A NAT network adapter on the server for internet connectivity.
- **DHCP** on DC01, which hands COMPUTER1 its IP address automatically.
- **Routing and Remote Access (NAT)** on DC01, which routes the lab's traffic out through its NAT adapter.

## Domain Information

| Setting | Value |
|---|---|
| Domain Name | mydomain.local |
| NetBIOS Name | MYDOMAIN |
| Domain Controller | DC01 |
| Domain Controller IP | 192.168.10.10 |
| DNS Server | 192.168.10.10 |
| Domain Users | Approximately 1,000 |

## Concepts Behind the Lab

### Active Directory Domain Services (AD DS)

AD DS is Microsoft's directory service. It lets an administrator manage users, computers, groups, and resources from one place instead of configuring every computer and user separately.

### Domain Controller

The domain controller hosts Active Directory and authenticates domain users and computers. Every sign-in with domain credentials goes through it.

### Domain

A domain is the logical boundary containing the users, computers, and resources managed through Active Directory. This lab's domain is `mydomain.local`.

### Virtualization

Virtualization runs multiple operating systems as virtual machines on one physical computer. For this project it meant I could build, break, and rebuild a business-style network in an isolated environment without risk to my own devices.

## How the Rest of the Documentation Is Organized

The guides follow the order I built the lab: network setup, Active Directory and DNS, users and domain join, OUs and groups, Group Policy, file sharing, and finally troubleshooting. Each one covers what I configured, why, how I verified it, and what I took away.

## Project Source

The initial lab setup was based on Josh Madakor's YouTube tutorial:

"How to Setup a Basic Home Lab Running Active Directory (Oracle VirtualBox) | Add Users w/PowerShell"

The OU and group design, Group Policy configuration, file sharing and permissions, testing, troubleshooting, and all of this documentation were completed by me after that foundation was in place.

## Screenshots

- [VirtualBox Lab Environment](../screenshot/01-virtualbox-lab.png) – The lab's virtual machines running in VirtualBox.
