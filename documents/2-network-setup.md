# 02 - Virtual Machine and Network Setup

## Objective

Build a virtualized network that can support a Windows Server domain controller and a Windows client.

## Virtualization Environment

I used Oracle VirtualBox to create and manage the virtual machines:

- **DC01:** Windows Server 2022.
- **COMPUTER1:** Windows 11 client.

## Network Configuration

I configured two virtual network adapters on DC01:

| Adapter | Purpose |
|---|---|
| NAT-Internet | Provides internet connectivity through VirtualBox NAT. |
| LabNet-Internal | Provides communication between the virtual machines within the lab. |

I used an internal network for domain traffic so the lab stays isolated from my physical home network. The NAT adapter is there only so the server can reach the internet.

[ADD: DC01 shows "IP Routing Enabled: Yes" in the ipconfig screenshot. If you set up RRAS/NAT and/or DHCP on DC01 (as in the tutorial), describe it here in 2-3 sentences: what you installed, and what it does for COMPUTER1. If you didn't, delete this line.]

## Domain Controller Network Settings

DC01 uses a static IP address so its network identity never changes.

| Setting | Value |
|---|---|
| IPv4 Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Preferred DNS Server | 192.168.10.10 (shown as the loopback address `127.0.0.1` in `ipconfig /all`, since DC01 is its own DNS server) |
| Network | LabNet-Internal |

DC01 is its own DNS server because Active Directory depends on DNS to locate domain controllers and other domain services.

## Client Network Configuration

COMPUTER1 connects to DC01 over the internal virtual network. It has to use DC01 (`192.168.10.10`) as its DNS server, because that is where the domain's DNS records live. If the client used a different DNS server, it could not find the domain controller to join the domain.

## Key Concepts

### Static vs. Dynamic IP Addressing

A static IP address is assigned manually and stays the same. Servers such as domain controllers benefit from this because every other machine needs to find them reliably. Dynamic addressing uses DHCP to hand out settings automatically, which suits client devices.

### NAT Networking

Network Address Translation (NAT) lets a virtual machine reach external networks through the host's connection.

### Internal Networking

An internal virtual network lets VMs talk to each other without exposing that traffic to the physical network.

### DNS Dependency

Active Directory uses DNS to find domain controllers and services. Wrong DNS settings can break domain joining, authentication, and other domain operations, so DNS is the first thing I check when something domain-related fails.

## Verification

The `ipconfig /all` output on DC01 (screenshot below) confirms:

- Primary DNS suffix: `mydomain.local`
- `LabNet-Internal`: static address `192.168.10.10`, mask `255.255.255.0`, DHCP disabled
- `NAT-Internet`: DHCP-assigned `10.0.2.15` with gateway `10.0.2.2`

Commands used to inspect and test the setup:

```powershell
ipconfig /all
ping 192.168.10.10
nslookup mydomain.local
```

`ipconfig /all` shows the IP and DNS settings, `ping` tests connectivity to the domain controller, and `nslookup` confirms the domain name resolves.

[ADD: paste the output (or a screenshot) of `ping 192.168.10.10` and `nslookup mydomain.local` run from COMPUTER1, or delete this line.]

## Screenshots

- [Virtual Machine and Network Configuration](../screenshot/01-virtualbox-lab.png) – The VMs in VirtualBox.
- [DC01 Network Configuration](../screenshot/02-dc01-network-config.png) – `ipconfig /all` on DC01 showing both adapters and the static internal address.
