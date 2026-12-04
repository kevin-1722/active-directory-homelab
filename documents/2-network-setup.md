# 02 - Virtual Machine and Network Setup

## Objective

Build a virtualized network environment capable of supporting a Windows Server domain controller and a Windows client.

## Virtualization Environment

Oracle VirtualBox was used to create and manage the virtual machines.

The lab includes:

- DC01: Windows Server 2022.
- CLIENT1: Windows client operating system.

## Network Configuration

Two virtual network connections were configured:

| Adapter | Purpose |
|---|---|
| NAT-Internet | Provides internet connectivity through VirtualBox NAT. |
| LabNet-Internal | Provides communication between virtual machines within the lab. |

The internal network isolates the lab's domain communication from the physical home network.

## Domain Controller Network Settings

The domain controller uses a static IP address so that its network identity remains consistent.

| Setting | Value |
|---|---|
| IPv4 Address | 192.168.10.10 |
| DNS Server | 192.168.10.10 |
| Network | LabNet-Internal |

The server's internal IP address is also used as the DNS server because Active Directory relies on DNS to locate domain controllers and other domain services.

## Client Network Configuration

The Windows client is configured to communicate with the domain controller through the internal virtual network.

The client must use the domain controller's DNS server to locate and communicate with Active Directory.

## Key Concepts Learned

### Static vs. Dynamic IP Addressing

A static IP address is manually assigned and remains consistent. Servers such as domain controllers generally benefit from static addressing because other systems need to reliably locate them.

Dynamic IP addressing uses DHCP to automatically assign network configuration to devices.

### NAT Networking

Network Address Translation (NAT) allows a virtual machine to access external networks through the host's network connection.

### Internal Networking

An internal virtual network allows virtual machines to communicate with one another without directly exposing that network to the physical home network.

### DNS Dependency

Active Directory uses DNS to locate domain controllers and services. Incorrect DNS configuration can prevent domain joining, authentication, and other domain operations.

## Verification

Network connectivity was established as part of the lab setup.

Additional verification commands:

```powershell
ipconfig /all
ping 192.168.10.10
nslookup mydomain.local
```

These commands help inspect IP configuration, test connectivity, and verify DNS resolution.

## Screenshots

- [Virtual Machine and Network Configuration](../screenshot/01-virtualbox-lab.png)
- [DC01 Network Configuration](../screenshot/02-dc01-network-config.png)


