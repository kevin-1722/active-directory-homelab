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

I used an internal network for domain traffic so the lab stays isolated from my physical home network. The NAT adapter gives DC01 internet access, and DC01 shares that connection with the lab through NAT routing (see below).

## DHCP

I also installed the DHCP Server role on DC01 and created a scope for the internal lab network (`192.168.10.0`) that hands out addresses from `192.168.10.100` to `192.168.10.200`. COMPUTER1 receives its address automatically from this server instead of having one typed in by hand, and it received `192.168.10.100`, the first address in the pool. DC01's own static address (`192.168.10.10`) sits outside that range, so the two can't collide. The scope options hand out DC01 as the default gateway (option 003, `192.168.10.10`) and the domain name `mydomain.local` (option 015).

DC01 itself stays on a static address, so the server that hands out addresses never changes address. Clients get dynamic addresses and servers get static ones.

## Routing and Remote Access (NAT)

I installed Routing and Remote Access (RRAS) on DC01 and configured NAT, with the NAT-Internet adapter set as the public interface ("Connect to the Internet" enabled). This turns DC01 into the lab's router: it forwards traffic from the internal lab network out through its NAT adapter. COMPUTER1's default gateway is DC01 (`192.168.10.10`), which it receives from DHCP. I confirmed that both DC01 and COMPUTER1 can access the internet, which shows the NAT routing works.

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

COMPUTER1 connects to DC01 over the internal virtual network and gets its IP address and default gateway (`192.168.10.10`) from DC01's DHCP server. It has to use DC01 as its DNS server, because that is where the domain's DNS records live. If the client used a different DNS server, it could not find the domain controller to join the domain.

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

The DHCP console on DC01 (last screenshot below) shows the lab scope and its address pool, and COMPUTER1 holds the first address from that pool.

Commands used to inspect and test the setup:

```powershell
ipconfig /all
ping 192.168.10.10
nslookup mydomain.local
```

`ipconfig /all` shows the IP and DNS settings, `ping` tests connectivity to the domain controller, and `nslookup` confirms the domain name resolves.

Output from COMPUTER1:

```text
PS> ping 192.168.10.10

Pinging 192.168.10.10 with 32 bytes of data:
Reply from 192.168.10.10: bytes=32 time<1ms TTL=128
Reply from 192.168.10.10: bytes=32 time<1ms TTL=128
Reply from 192.168.10.10: bytes=32 time<1ms TTL=128
Reply from 192.168.10.10: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.10.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

PS> nslookup mydomain.local
Server:  UnKnown
Address:  192.168.10.10

Name:    mydomain.local
Address:  192.168.10.10
```

All four pings succeeded with no packet loss, so COMPUTER1 can reach DC01 over the internal network. `nslookup` resolved `mydomain.local` to `192.168.10.10` using DC01 as the DNS server. The server name shows as `UnKnown` only because nslookup could not map the DNS server's IP address back to a name (a reverse lookup); the forward lookup of the domain worked correctly.

## Screenshots

- [Virtual Machine and Network Configuration](../screenshot/01-virtualbox-lab.png) – The VMs in VirtualBox.
- [DC01 Network Configuration](../screenshot/02-dc01-network-config.png) – `ipconfig /all` on DC01 showing both adapters and the static internal address.
- [DHCP Scope and Address Pool](../screenshot/29-dhcp-address-leases.png) – The DHCP console on DC01 showing the lab scope and its address pool (`192.168.10.100` to `192.168.10.200`).
