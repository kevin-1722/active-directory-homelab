# 01 - Lab Overview

## Project Purpose

The purpose of this homelab is to build a simulated business IT environment using Windows Server and Active Directory. The environment provides practical experience with centralized user management, domain administration, network services, and Windows client management.

The lab is built using Oracle VirtualBox to create and manage virtual machines without requiring additional physical computers.

## Lab Architecture

The environment consists of:

- DC01: Windows Server 2022 domain controller.
- CLIENT1: Windows client joined to the Active Directory domain.
- An internal virtual network for communication between the server and client.
- A NAT network adapter for internet connectivity.

## Domain Information

| Setting | Value |
|---|---|
| Domain Name | mydomain.local |
| NetBIOS Name | MYDOMAIN |
| Domain Controller | DC01 |
| Domain Controller IP | 192.168.10.10 |
| DNS Server | 192.168.10.10 |
| Domain Users | 1,000 |

## Key Concepts

### Active Directory Domain Services (AD DS)

AD DS is Microsoft's directory service for managing users, computers, groups, and other network resources centrally.

Instead of configuring every computer and user independently, an administrator can manage accounts and access through a centralized domain environment.

### Domain Controller

A domain controller hosts Active Directory and authenticates domain users and computers. It allows users to sign in using domain credentials and provides centralized administration.

### Domain

A domain is a logical environment containing users, computers, and other resources managed through Active Directory.

### Virtualization

Virtualization allows multiple operating systems to run as virtual machines on one physical computer. This makes it possible to build and test a simulated business network in an isolated environment.

## Project Source

The initial lab setup was based on Josh Madakor's YouTube tutorial:

"How to Setup a Basic Home Lab Running Active Directory (Oracle VirtualBox) | Add Users w/PowerShell"

Additional configurations, testing, and documentation are being completed independently as part of this project.

## Future Development

The lab will be expanded to include Organizational Units, security groups, Group Policy, shared folders, NTFS permissions, PowerShell administration, and troubleshooting exercises.
